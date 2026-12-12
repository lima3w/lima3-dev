+++
draft = true
date = 2026-12-11T15:00:00-06:00
title = "The upgrade needed a rehearsal"
description = "An Immich database upgrade, a leftover extension, and why a successful test has to resemble the change I actually plan to make."
authors = ["Zack"]
categories = ["Homelab"]
tags = ["immich", "postgresql", "backups", "self-hosting"]
disableComments = true
+++

I wanted to upgrade Immich, but I did not want my photo library to be the test. I have two instances, a primary and a secondary, and the plan was to work through the secondary first before moving on to the primary. That gave me a way to approach the change in stages instead of finding out what I missed on both at once.

The application was only part of the upgrade. The database had its own history, and I needed to know what would happen to it along the way. So I started with copies, backups, and a rehearsal. That turned out to be the right instinct. It also turned into a process that was harder to follow than I expected.

## The copy caught something important

An early test got a copied database into the newer PostgreSQL version using a dump and restore. Immich started against it, which looked promising. But preparing that copy had involved removing an older database extension called `vectors`. The original still had it installed.

That difference mattered because the actual route I was considering used a dedicated database upgrade image. A successful dump and restore after changing the copy did not tell me what that image would do with the original set of extensions and indexes. I had proved that one route could work, not that the route I planned to take would work.

So I tried the direct upgrade on an isolated copy that still had the old extension. It failed because the new environment could not find the old `vectors` library. Worse, before stopping, the upgrade process had already removed another extension and its search indexes from the copy.

Well, that was worth knowing. I had been thinking of a failed upgrade as something that would stop and leave the starting point alone. This one did not. The copy caught a failure that could have affected the database behind a library I use. It did not make the upgrade safe by itself, but it kept this particular experiment away from the real data.

There was another trap in the retry. I could remove the old extension from the failed copy and try again, and a test like that did complete. But the first attempt had already changed that copy by removing its indexes. A successful retry could not tell me what would happen to a fresh database with those indexes still intact.

I went back to a fresh, consistent copy, checked that the old extension and search indexes were present, and tested removing the obsolete extension without silently removing dependent objects. Then I rehearsed the direct upgrade again. This time it completed, the search indexes were rebuilt, counts matched, and database queries and an authenticated metadata search returned results.

That was a much better answer to the question I had actually been asking. It still had limits. The isolated application did not have real media or the machine-learning service attached, so it did not prove that thumbnails or app-level semantic search worked in that rehearsal. I could say what the test covered. I could not honestly say it covered everything.

## The process started to sprawl

The awkward part is that the careful approach was both useful and increasingly hard to manage. Each result raised another reasonable question. Was the backup usable? Did the next test start from the right copy? Had an earlier attempt already changed something? Which checks were necessary before moving forward, and which ones were just interesting to have?

None of those questions was ridiculous. The problem was that I kept adding tests and stopping points without keeping a clear enough path through the whole job. The process became fragmented. I could see individual things being checked, but it got harder to tell where I was, what had actually passed, and what needed to happen before moving from one instance to the other.

That is a different kind of risk from the extension failure. More testing can give me more information, but a growing pile of optional tests is not automatically a better upgrade plan. If I lose track of the starting state or cannot tell a blocker from an extra check, I can end up repeating work or treating an answer to one question as an answer to another.

The failed copy was a blocker: I needed to understand it before using that upgrade route. A test of an unrelated feature I do not use is not necessarily in the same category. I should be able to write down why a check matters, what result would stop the upgrade, and which instance it applies to. Otherwise it is easy for a reasonable precaution to become another detour with no clear finish line.

## A clearer definition of done

For me, a better plan starts with a restorable backup and an honest description of what it includes. During this work, a quiesced database backup was restored in isolation, and managed library files were checked against the backup. That database restore and file check were useful evidence, but they were not a demonstrated restore of all media. The preserved checkpoint was not an independent copy of the backup, and the external library was not included in it. Those boundaries matter when deciding what recovery would actually look like.

Then I need to rehearse the risky parts against a representative copy. In this case that meant keeping the extensions and indexes that existed at the start, and testing the actual upgrade route rather than substituting a different one. If a failed attempt changes the copy, the next meaningful rehearsal needs a fresh starting point. A green result on an already-altered copy is still a result, just not necessarily the one I need.

After that, I want to validate the features I actually use. Following the database cutover, checks included authenticated metadata search, smart search, thumbnails, and valid search indexes. Those checks covered more than the isolated rehearsal did. They still do not turn the rehearsal into a media restore test or make every possible feature a release gate.

Finally, I need one visible path through both instances: secondary first, then primary, with the current state and remaining blockers written down at each step. A shared configuration also needed to allow the instances to select different database images, so working on one did not force the other to change at the same time. At the point of the recorded cutover, the other instance was still on its previous database version. I do not want to describe that as both upgrades being complete.

This work is a December 2026 snapshot, not a set of upgrade instructions. I am glad the rehearsal caught the extension problem before the real database became the experiment. I also learned that being careful needs some structure. A restorable backup, a representative rehearsal, checks for the things I use, and a clear status for each instance would have made the work easier to follow without pretending every possible question had to be answered first.
