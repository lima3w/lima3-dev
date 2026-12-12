+++
draft = false
date = 2026-12-11T15:00:00-06:00
title = "The upgrade needed a rehearsal"
description = "Two Immich upgrades, a database rehearsal that caught a real problem, and the difference between having a backup and having a way back."
authors = ["Zack"]
categories = ["Homelab"]
tags = ["immich", "postgresql", "backups", "self-hosting"]
disableComments = true
+++

![An open notebook and pen beside a laptop on a desk.](/images/immich-rehearsal/planning.jpg)

*Illustrative photo: [Pexels](https://images.pexels.com/photos/5951359/pexels-photo-5951359.jpeg?auto=compress&cs=tinysrgb&w=1200).*

I wanted to upgrade Immich, but I did not want my photo library to be the test. I have two instances, a primary and a secondary, and I decided to work through the secondary first. If I missed something, I wanted to find it before making the same change to the primary. Once the secondary was working and I understood the database upgrade better, I could apply what I learned to the primary instead of changing both at once.

The application was only part of the upgrade. PostgreSQL had its own history, including old extensions and indexes, and I needed to know what would happen to them along the way. So I started with backups and copies. That turned out to be the right instinct, even if the process got a lot harder to follow than I expected.

![Upgrade flow: backups and isolated rehearsal precede the secondary upgrade and checks, then a fresh primary rehearsal and checkpoint precede the primary upgrade and checks.](/images/immich-rehearsal/upgrade-flow.svg)

## A successful test of the wrong thing

An early test got a copied database into the newer PostgreSQL version using a dump and restore. Immich started against it, which looked promising. But preparing that copy had involved removing an older database extension called `vectors`. The original still had it installed.

That difference mattered because the actual route I was considering used a dedicated database upgrade image. A successful dump and restore after changing the copy did not tell me what that image would do with the original set of extensions and indexes. I had proved that one route could work, not that the route I planned to take would work.

So I tried the direct upgrade on an isolated copy that still had the old extension. It failed because the new environment could not find the old `vectors` library. Worse, before stopping, the upgrade process had already removed another extension and its search indexes from the copy.

The failure, shortened from the reported rehearsal output:

```text
could not access file "vectors": No such file or directory
```

Well, that was worth knowing. I had been thinking of a failed upgrade as something that would stop and leave the starting point alone. This one did not. The copy caught a failure that could have affected the real database. It did not make the upgrade safe by itself, but it kept this particular experiment away from the real data.

There was another trap in the retry. I could remove the old extension from the failed copy and try again, and a test like that did complete. But the first attempt had already changed that copy by removing its indexes. A successful retry could not tell me what would happen to a fresh database with those indexes still intact.

I went back to a fresh, consistent copy, checked that the old extension and search indexes were present, and tested removing the obsolete extension without silently removing dependent objects. Then I rehearsed the direct upgrade again. This time it completed, the search indexes were rebuilt, counts matched, and database queries and an authenticated metadata search returned results.

That was a much better answer to the question I had actually been asking. It still had limits. The isolated application did not have real media or the machine-learning service attached, so it did not prove that thumbnails or app-level semantic search worked in that rehearsal. I could say what the test covered. I could not honestly say it covered everything.

## A backup is not a rollback button

![Several external drives next to a laptop on a desk.](/images/immich-rehearsal/backup-workspace.jpg)

*Illustrative photo: [Jakub Zerdzicki on Pexels](https://images.pexels.com/photos/28729682/pexels-photo-28729682.jpeg?auto=compress&cs=tinysrgb&w=1200).*

Before the cutovers, I made quiesced checkpoints that included the databases and managed library files. I also restored database backups in isolation and checked the managed files against the backup. Those were useful checks, but a database restore and file comparison are not the same thing as a demonstrated full media restore.

The checkpoints excluded the external libraries. The retained checkpoint copies were hard-linked on the same backup filesystem, not independent copies on another device. I did not have an off-device backup of those checkpoints. Keeping a copy from being pruned is useful, but it does not protect it from the loss of the underlying device, and it does not magically include the external media.

There is another distinction I had to keep straight. A pre-upgrade backup can preserve the old state, and retaining the old database gives me another recovery resource. Neither is an automatic rollback once the upgraded application has accepted writes. New uploads or metadata changes could exist only on the upgraded side. Going back to the old database as-is would lose those changes unless I first preserved and reconciled them. I had not demonstrated that reconciliation, so I could not call rollback tested just because I kept the old data.

## The shared configuration detour

The two instances were separate, but their Compose configuration was shared. The database image was fixed in that shared configuration, which made a staged upgrade awkward: I needed the secondary to select PostgreSQL 19 without forcing the primary off PostgreSQL 14 at the same time.

I changed the shared configuration to allow each instance to select its own database image while retaining the previous image as the default. That was not the database upgrade itself, but it made the order of operations possible. At the secondary cutover, the primary was still on its previous database version. That was a useful checkpoint in the story, not the final outcome.

![Shared Compose configuration lets the secondary select PostgreSQL 19 while the primary remains on the default PostgreSQL 14 during the staged upgrade.](/images/immich-rehearsal/shared-config.svg)

## Knowing which checks matter

The careful approach was useful and increasingly hard to manage. Each result raised another reasonable question. Was the backup usable? Did the next test start from the right copy? Had an earlier attempt already changed something? Which checks were necessary before moving forward, and which ones were just interesting to have?

None of those questions was ridiculous. The problem was that I kept adding tests and stopping points without keeping a clear enough path through the whole job. I could see individual things being checked, but it got harder to tell where I was, what had actually passed, and what needed to happen before moving from one instance to the other.

The failed copy was a blocker: I needed to understand it before using that upgrade route. A test of a feature I do not use, or an optional background job, is not automatically in the same category. For the things I actually use, I want explicit checks and a reason to stop if they fail. For other jobs, I can record what was not tested without letting every possible check become a requirement for finishing.

That is not permission to ignore failures. It is a way to keep a useful distinction between a required feature that is broken, a job that still needs attention, and something I never claimed to have tested. Even an empty queue is not proof that a particular job completed.

## What happened after the rehearsal

I upgraded the secondary first. At that point the primary was still on PostgreSQL 14, which was exactly why being able to select the database image independently mattered. The secondary cutover gave me a working stage to evaluate before moving on, not a reason to assume the primary would be identical.

I then rehearsed the primary's database upgrade on a clean copy and took a fresh pre-cutover checkpoint. For the real upgrade, I used a separate copy of the primary database, removed the obsolete extension from that copy without cascading through dependent objects, and ran the database upgrade. The original PostgreSQL 14 data was retained rather than being used as the upgrade target.

The primary came up on Immich `v4.0.0-rc.1` and PostgreSQL 19. Checks after that cutover included authenticated metadata search, a real thumbnail, smart search, and valid search indexes. Smart search initially timed out while the machine-learning model downloaded, then returned results. I also restored a post-upgrade database dump in isolation and checked its indexes. I did not independently rerun the managed-media checksum comparison for that post-upgrade checkpoint, test an external-library scan, or observe the normal scheduled backup run after the upgrade.

By the end of the recorded work, **both the secondary and the primary were running Immich `v4.0.0-rc.1` with PostgreSQL 19**. The earlier point where only the secondary had moved was an intermediate state, not where the work stopped. The successful live checks covered more than the isolated rehearsal did, but they still did not prove a complete media restore or a lossless rollback after new writes.

This is a December 2026 snapshot, not a set of upgrade instructions. I am glad the rehearsal caught the extension problem before the real database became the experiment. I also learned that being careful needs some structure: know what the backup actually contains, start the rehearsal from a representative state, test the route I intend to use, and keep the required checks separate from every interesting question I could ask. That would have made the work easier to follow without pretending every possible question had to be answered first.
