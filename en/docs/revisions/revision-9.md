# Revision 9 · Eight archived product scripts

[Project overview](../../README.md) · [한국어 · 9차](../../../docs/versions/9%EC%B0%A8.md) · [Revision index](../../../docs/VERSIONS.md)

This partial archive documents eight C# scripts for state, scoring, missions, rewards, family mode and previews.

| Read by level | Source evidence |
| --- | --- |
| [1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5) | [Detailed Korean record](../../../docs/versions/9%EC%B0%A8.md) |

<a id="reading-level-1"></a>

## LEVEL 1 · Beginner

This partial archive documents eight C# scripts for state, scoring, missions, rewards, family mode and previews.

[Same level in Korean](../../../docs/versions/9%EC%B0%A8.md#user-content-reading-level-1) · [Archive at this level](source-materials.md#user-content-reading-level-1)

<a id="reading-level-2"></a>

## LEVEL 2 · Explorer

GameManager coordinates state, score, timing and mission completion. It reports invalid required scene references, pool or growth data and disables itself.

[Same level in Korean](../../../docs/versions/9%EC%B0%A8.md#user-content-reading-level-2) · [Archive at this level](source-materials.md#user-content-reading-level-2)

<a id="reading-level-3"></a>

## LEVEL 3 · Practitioner

Read the scripts as source and identify the external references before attempting integration. This folder lacks an assembled Unity project and runnable scene.

[Same level in Korean](../../../docs/versions/9%EC%B0%A8.md#user-content-reading-level-3) · [Archive at this level](source-materials.md#user-content-reading-level-3)

<a id="reading-level-4"></a>

## LEVEL 4 · Advanced

SessionId and TryClaimReward guard against repeat rewards from pooled objects belonging to an earlier session. At the start of a revision 9 level, a zero time limit or the Relaxed setting in Family mode makes that round untimed, with no remaining-time bonus. A timed round counts down only after Ready changes to Playing. The pickup handler updates score and growth first. If a wrong-target penalty exhausts the remaining time in a timed round, it ends the round and skips mission registration for that pickup.

[Same level in Korean](../../../docs/versions/9%EC%B0%A8.md#user-content-reading-level-4) · [Archive at this level](source-materials.md#user-content-reading-level-4)

<a id="reading-level-5"></a>

## LEVEL 5 · Expert

In the revision 9 product scripts, application pause or focus loss pauses an active round, sets the time scale to 0, and disables input. Neither returning to the app nor regaining focus resumes that round automatically. Resume restores the time scale to 1 and re-enables input. Revision 8 is the separate Reference implementation; revision 9 provides a partial code record.

[Same level in Korean](../../../docs/versions/9%EC%B0%A8.md#user-content-reading-level-5) · [Archive at this level](source-materials.md#user-content-reading-level-5)

### Verification scope

The archive records a source review of the eight scripts. The Korean version contains the detailed file and comparison records.

[← Revision 8](revision-8.md)
