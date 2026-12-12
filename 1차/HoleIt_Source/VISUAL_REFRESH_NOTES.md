<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="VISUAL_REFRESH_NOTES.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Hole-It-Game-Project&amp;view=doc&amp;file=1%EC%B0%A8%2FHoleIt_Source%2FVISUAL_REFRESH_NOTES.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

# Hole It Visual Refresh + Fixed Joystick

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## What changed

- Rebuilt the generated UI in `Assets/Editor/HoleItBuilder.UI.cs`: rounded title card, colorful decor, animated buttons, high-contrast level selector, top HUD badges, mission rows, size gauge, clear/fail/pause overlays.
- **Added a fixed virtual joystick at horizontal center and roughly 14.5% screen height from the bottom. Its base stays still; only the knob moves.**
- Updated `InputManager` so touch/mouse input starts on the fixed pad; UI taps remain independent; release/pause clears movement.
- **Updated procedural textures/material colours for a saturated violet checkerboard arena and cyan rim.**
- Improved placeholder prop silhouettes with toy-like details: donut icing and centre, box lid braces, layered tree canopy, car wheels/windows/lights, and building windows.
- Merged the LevelData recovery fix: generated levels now live under `Assets/HoleIt/Resources/Data/Levels`; runtime loads them if scene references are missing.

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## Apply to an existing copy

1.

Back up the Unity project first.
2. Extract the patch archive into the project root and overwrite matching files under `Assets/`.
3. Open Unity 6000.3.6f1 and wait for scripts to compile.
4. Import TMP Essential Resources if Unity asks for them (`Window > TextMeshPro > Import TMP Essential Resources`).
5. Run `HoleIt > 1. 프로젝트 전체 구성`. This rebuilds `Assets/Scenes/Main.unity` and generated assets under `Assets/HoleIt/`; back up manually edited scenes/assets first.
6. Open `Assets/Scenes/Main.unity`, inspect it in Play Mode, then run `HoleIt > 2. Android APK 빌드`.

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## Test status / limitations

- **This environment does not have the Unity Editor or Android build toolchain available, so no Play Mode or APK build was executed here.**
- The UI/prop art is procedurally generated and intended as a polished stylized prototype; it does not use or copy Hole it!'s proprietary sprites, models, logos, or textures.
- The actual Hole it! store page describes one-finger drag movement. This project keeps a fixed joystick because that is the requested control scheme.
