# Revision 2 · Stacks, world-space drag, and bombs

[Project overview](../../README.md) · [한국어 · 2차](../../../docs/versions/2%EC%B0%A8.md) · [Revision index](../../../docs/VERSIONS.md)

Objects can be stacked, and dragging follows a target in the game world. Bombs can cause the run to fail.

| Read by level | Source evidence |
| --- | --- |
| [1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5) | [Detailed Korean record](../../../docs/versions/2%EC%B0%A8.md) |

<a id="reading-level-1"></a>

## LEVEL 1 · Beginner

Objects can be stacked, and dragging follows a target in the game world. Bombs can cause the run to fail.

[Same level in Korean](../../../docs/versions/2%EC%B0%A8.md#user-content-reading-level-1)

<a id="reading-level-2"></a>

## LEVEL 2 · Explorer

Stack height comes from EdibleData and the LevelData placement. HoleController follows DragTarget in world coordinates and clamps movement to the play area.

[Same level in Korean](../../../docs/versions/2%EC%B0%A8.md#user-content-reading-level-2)

<a id="reading-level-3"></a>

## LEVEL 3 · Practitioner

In the matching project, test a stacked item and a bomb separately. A bomb does not count as a mission collection; a pending bomb can defer the win.

[Same level in Korean](../../../docs/versions/2%EC%B0%A8.md#user-content-reading-level-3)

<a id="reading-level-4"></a>

## LEVEL 4 · Advanced

EnableStackPhysics enables physics for stacked objects. The similarly named text migration changes selected Korean strings to English.

[Same level in Korean](../../../docs/versions/2%EC%B0%A8.md#user-content-reading-level-4)

<a id="reading-level-5"></a>

## LEVEL 5 · Expert

Compare with revision 1 at three boundaries: stacked placement, drag clamping and win/fail ordering while a bomb is handled.

[Same level in Korean](../../../docs/versions/2%EC%B0%A8.md#user-content-reading-level-5)

### Verification scope

The source archive includes some scenes and assets but lacks the complete matching Unity project. Runtime or build checks require the missing original dependencies.

[← Revision 1](revision-1.md) · [Revision 3 →](revision-3.md)
