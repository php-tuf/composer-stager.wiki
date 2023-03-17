- [Active directory](#active-directory)
- [Begin](#begin)
- [Clean](#clean)
- [Codebase](#codebase)
- [Commit](#commit)
- [Staging directory](#staging-directory)
- [Stage](#stage)

## Active directory

The Composer root of the live [codebase](#codebase). cf. [staging directory](#staging-directory).

## Begin

To start the total staging process by copying the [active directory](#active-directory) to the [staging directory](#staging-directory). cf. [stage](#stage), [commit](#commit), and [clean](#clean).

## Clean

To completely remove the [staging directory](#staging-directory). cf. [begin](#begin), [stage](#stage), and [commit](#commit).

## Codebase

The files and directories that are the subject of the total staging process, as they are in the [active directory](#active-directory) or the [staging directory](#staging-directory), respectively: the active codebase or the staged codebase.

## Commit

To make staged changes live by syncing the [active directory](#active-directory) with the [staging directory](#staging-directory) (or syncing the staging directory _to_ the active directory, if you prefer). cf. [begin](#begin), [stage](#stage), and [clean](#clean).

## Staging directory

A non-live copy of the [active directory](#active-directory) where changes can be [staged](#staging) before being [committed](#committing) back.

## Stage

To perform one or more commands on the [staging directory](#staging-directory). cf. [begin](#begin), [commit](#commit), and [clean](#clean).
