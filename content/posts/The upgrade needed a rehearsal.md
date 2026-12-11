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

I wanted to try the next version of Immich, and that led me to a question about its PostgreSQL database. The application and the database are related, but upgrading one does not automatically answer what happens to the other. I had an Immich release candidate to test and a database that had been through enough previous versions to have some history of its own.

I did not want to discover that history by breaking the library I actually use. So I started with copies. That sounds obvious now, but the useful part was learning that not all successful tests answer the same question.

## A test can pass without testing the upgrade

One early test got a copied database into PostgreSQL 19 using a dump and restore. Immich started against it, which was encouraging. There was a catch, though: preparing that copy involved removing an older PostgreSQL extension named `vectors`. The live database still had it.

The extension name is a little confusing. The numerical vectors used for things like photo and face search are data. `vectors` was also the name of an older database extension used to work with that kind of data. The database had moved on to VectorChord for its search indexes, but the older extension was still installed.

A successful restore after changing the copy did not tell me what would happen if I used the dedicated database upgrade image on the original arrangement. Those are different routes to the same destination, and I had only tried one of them.

So I tried the direct upgrade on an isolated copy with the old extension still in place. Well, it failed. The upgrade process could not find the old `vectors` library in the new environment. More importantly, before it failed, the upgrade image had already removed the existing VectorChord extension and its search indexes from that copy.

That changed how I thought about the failure. An upgrade that stops is not necessarily an upgrade that leaves the old database untouched. The copy had done its job: it let me see the failure without making the live library the experiment.

## The second rehearsal had to start clean

There was another tempting shortcut. After the failed attempt, I could remove the old extension from the already-altered copy and try again. That did produce a successful upgrade in a test, but the first failure had already removed its search indexes. It could not prove what would happen to a fresh database with those indexes intact.

For the next rehearsal, I started with a fresh, consistent copy and checked the starting point: the old extension was present, and the existing VectorChord indexes were valid. On the copy, the old extension and its schema could be removed with `RESTRICT`, without also removing those indexes. That mattered because I wanted the test to stop if there were dependencies I had not accounted for, not silently remove extra things.

This time the direct PostgreSQL 14 to 19 upgrade completed. Immich rebuilt the search indexes, the asset and search-row counts matched, and database-level nearest-neighbor queries returned results using both indexes. The test application came up, and an authenticated metadata search returned results too.

That still was not a test of everything. The isolated app did not have the machine-learning service or real media attached, so that rehearsal did not verify app-level semantic search or thumbnails. It also tested one database, not every Immich installation I have. A green result was useful because I knew what it covered, not because it made every remaining question disappear.

## Getting from the test to the real change

After the clean rehearsal, the actual cutover had another practical obstacle: the shared Compose file had the old PostgreSQL image hard-coded. A setting for one installation could not select a different database image while that was true. The Compose definition was changed to make the image configurable while retaining the old image as the default. That let the database being upgraded use the newer image without forcing the same change on the other installation.

Before the production change, a quiesced database backup was restored in isolation, and the managed library files were checked against the backup. The database upgrade then completed, and checks included authenticated metadata search, smart search, thumbnails, and valid search indexes. The other installation remained on its previous database version at the time of that cutover.

There are limits to the backup story too. The preserved checkpoint was on the same network filesystem as the backup, not a second independent copy, and it did not include the external library. And once the upgraded system accepts new writes, rolling back to a pre-upgrade database is not as simple as starting the old copy: those later changes need to be accounted for.

This is a snapshot of the December 2026 work, not a set of commands to run against someone else's database. Extension dependencies, images, backups, and the application version all matter. I am glad the rehearsals found the leftover extension before the production upgrade, but the bigger lesson for me was more basic: a test has to include the parts of the route that can go wrong. Getting to the destination once is not the same as proving the trip I actually plan to take.
