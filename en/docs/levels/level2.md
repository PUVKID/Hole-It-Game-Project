<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Hole-It-Game-Project&view=level&level=2)

**Reading levels** · [1 Beginner](level1.md) · **2 Explorer** · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Hole It · Level 2 — Explorer

## Follow input, collection and growth

| Stage | What happens |
| --- | --- |
| Input | The movement control drives the hole. The first-input timer is specific to the documented revision 7 Reference behavior. |
| Collection | Eligible objects enter the collection area. Revision 8 reports trigger entry and exit, while revision 7 uses a bounds-overlap latch. |
| Growth | Collection contributes to growth. Revision 8 separates progress from applied growth and shows the difference in an open ring. |
| End of play | In the product implementation, completing the goal advances to the clear state. A timed run can fail when time runs out. |

The early product scripts use GameManager and separate managers for mission and level state. The later Reference implementation splits gameplay responsibilities across ReferenceGame partial classes. Revision 9 preserves product scripts as a separate record.

[Full project guide](../../README.md) · [Korean level 2](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)

## Revisions at this reading level

| Revision | Topic |
| --- | --- |
| [Revision 1](../revisions/revision-1.md#user-content-reading-level-2) | Missions, pooling, and a timer |
| [Revision 2](../revisions/revision-2.md#user-content-reading-level-2) | Stacks, world-space drag, and bombs |
| [Revision 3](../revisions/revision-3.md#user-content-reading-level-2) | Catalog-driven levels and instanced rendering |
| [Revision 4](../revisions/revision-4.md#user-content-reading-level-2) | Persistent joystick and input state |
| [Revision 5](../revisions/revision-5.md#user-content-reading-level-2) | A local physics scene and shop |
| [Revision 6](../revisions/revision-6.md#user-content-reading-level-2) | Typography, challenges, and daily rewards |
| [Revision 7](../revisions/revision-7.md#user-content-reading-level-2) | Growth, camera, and the first-input timer |
| [Revision 8](../revisions/revision-8.md#user-content-reading-level-2) | Collection triggers and delayed growth |
| [Revision 9](../revisions/revision-9.md#user-content-reading-level-2) | Eight archived product scripts |
