<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Hole-It-Game-Project&view=level&level=4)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · **4 Advanced** · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Hole It · Level 4 — Advanced

## Separate the two implementations

| Area | Where to look |
| --- | --- |
| Product state and mission flow | GameManager, MissionManager and LevelManager in the applicable product revision. |
| Reference collection | Compare the revision 7 bounds-overlap latch with ReferencePhysicsTrigger in revision 8. |
| Reference growth and presentation | ReferenceGrowthProgress tracks the target and applied values, and ReferenceGrowthRing draws the open indicator. |
| Product reward ownership | In revision 9, SessionId and TryClaimReward help prevent duplicate rewards from pooled objects belonging to an earlier session. |

Trace input, physics, mission progress and presentation separately. Revision 8 schedules up to 25 activations per frame and delays growth by 0.3 seconds. The activation setting describes staged work, and the delay describes when growth is applied.

[Full project guide](../../README.md) · [Korean level 4](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)

## Revisions at this reading level

| Revision | Topic |
| --- | --- |
| [Revision 1](../revisions/revision-1.md#user-content-reading-level-4) | Missions, pooling, and a timer |
| [Revision 2](../revisions/revision-2.md#user-content-reading-level-4) | Stacks, world-space drag, and bombs |
| [Revision 3](../revisions/revision-3.md#user-content-reading-level-4) | Catalog-driven levels and instanced rendering |
| [Revision 4](../revisions/revision-4.md#user-content-reading-level-4) | Persistent joystick and input state |
| [Revision 5](../revisions/revision-5.md#user-content-reading-level-4) | A local physics scene and shop |
| [Revision 6](../revisions/revision-6.md#user-content-reading-level-4) | Typography, challenges, and daily rewards |
| [Revision 7](../revisions/revision-7.md#user-content-reading-level-4) | Growth, camera, and the first-input timer |
| [Revision 8](../revisions/revision-8.md#user-content-reading-level-4) | Collection triggers and delayed growth |
| [Revision 9](../revisions/revision-9.md#user-content-reading-level-4) | Eight archived product scripts |
