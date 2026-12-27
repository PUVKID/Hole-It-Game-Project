# Revision 8 · Collection triggers and delayed growth

The [README bundled with the source](../../../8%EC%B0%A8/Source/README.txt) still carries the “Edition 7” heading from the prior revision. The changes and checks below apply to revision 8.

[Project overview](../../README.md) · [한국어 · 8차](../../../docs/versions/8%EC%B0%A8.md) · [Revision index](../../../docs/VERSIONS.md)

Objects report entry to and exit from the hole’s collection trigger. Growth follows after a short delay, with its progress shown in an open ring.

| Read by level | Source evidence |
| --- | --- |
| [1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5) | [Detailed Korean record](../../../docs/versions/8%EC%B0%A8.md) |

<a id="reading-level-1"></a>

## LEVEL 1 · Beginner

Objects report entry to and exit from the hole’s collection trigger. Growth follows after a short delay, with its progress shown in an open ring.

[Same level in Korean](../../../docs/versions/8%EC%B0%A8.md#user-content-reading-level-1)

<a id="reading-level-2"></a>

## LEVEL 2 · Explorer

ReferencePhysicsTrigger emits entry and exit events. Placed rigidbodies and colliders are retained, and activation work is staged at 25 items per frame.

[Same level in Korean](../../../docs/versions/8%EC%B0%A8.md#user-content-reading-level-2)

<a id="reading-level-3"></a>

## LEVEL 3 · Practitioner

With the matching Reference scene, check trigger entry, collection and the growth display in sequence. Also check visibility of collected bodies and physics after victory.

[Same level in Korean](../../../docs/versions/8%EC%B0%A8.md#user-content-reading-level-3)

<a id="reading-level-4"></a>

## LEVEL 4 · Advanced

ReferenceGrowthProgress separates target progress from applied growth and uses a 0.3-second delay. ReferenceGrowthRing draws the open indicator.

[Same level in Korean](../../../docs/versions/8%EC%B0%A8.md#user-content-reading-level-4)

<a id="reading-level-5"></a>

## LEVEL 5 · Expert

Compare revision 7’s bounds latch with the revision 8 trigger path. The 25-item figure limits activation work per frame and leaves total rigidbody count unconstrained by that setting.

[Same level in Korean](../../../docs/versions/8%EC%B0%A8.md#user-content-reading-level-5)

### Verification scope

The source archive includes some scenes and assets but lacks the complete matching Unity project. Runtime or build checks require the missing original dependencies.

[← Revision 7](revision-7.md) · [Revision 9 →](revision-9.md)
