<!-- ky-reader:start -->
<a name="hole-it-project"></a>
<p><a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Hole-It-Game-Project"><img alt="PUVKID" src="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/logo.svg" width="38" /></a></p>
<h1 id="project-title">Hole It</h1>

<!-- portfolio-doc-nav:start -->

[한국어](README.md) · [English](en/README.md) · [포트폴리오에서 보기 ↗](https://puvkid.github.io/PUVKID/?lang=ko#project=Hole-It-Game-Project&view=rounds)

**읽기 수준** · [1 입문](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md) · [2 초급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md) · [3 중급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md) · [4 고급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md) · [5 전문가](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

<!-- portfolio-doc-nav:end -->
<p>물체를 흡수할수록 커지는 게임의 조작과 성장 과정을 담았습니다.</p>
<p><a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Hole-It-Game-Project">포트폴리오에서 보기 ↗</a> &nbsp;·&nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Hole-It-Game-Project&amp;view=rounds">전체 차수</a> &nbsp;·&nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Hole-It-Game-Project&amp;view=docs">문서</a> &nbsp;·&nbsp; <a href="README.md">한국어</a> &nbsp;·&nbsp; <a href="en/README.md">English</a></p>
<p><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/Hole-It-Game-Project-dark.svg" /><img alt="구멍 이동 → 물체 흡수 → 크기와 점수 증가 → 다음 물체·목표 선택" src="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/Hole-It-Game-Project-light.svg" width="540" /></picture></p>
<p>구멍 이동 → 물체 흡수 → 크기와 점수 증가 → 다음 물체·목표 선택</p>
<p><strong>읽기 수준</strong> &nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md">1 입문</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md">2 초급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md">3 중급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md">4 고급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md">5 전문가</a></p>
<!-- ky-reader:end -->

<a name="️-hole-it-project"></a>

물체를 흡수하며 성장하는 Unity 게임입니다.

<!-- project-levels:start -->

## 읽는 수준 선택

| 수준 | 이 안내에서 읽을 내용 |
| :--- | :--- |
| **[레벨 1 · 입문](docs/읽기안내/레벨1.md)** | 플레이 가능한 빌드와 9차에 보존한 C# 스크립트의 역할을 구분합니다. |
| **[레벨 2 · 초급](docs/읽기안내/레벨2.md)** | 초기 관리자 구조와 이후 ReferenceGame의 역할 분담을 비교합니다. |
| **[레벨 3 · 중급](docs/읽기안내/레벨3.md)** | 9차를 검토할 때 실제 실행에 필요한 Unity 프로젝트와 의존성을 확인합니다. |
| **[레벨 4 · 고급](docs/읽기안내/레벨4.md)** | 8차의 활성화 분산과 성장 지연을 입력·물리·미션 상태와 함께 살펴봅니다. |
| **[레벨 5 · 전문가](docs/읽기안내/레벨5.md)** | 충돌 영역이 겹치거나 아이템을 연속으로 획득할 때 점수와 성장, 미션 진행을 점검합니다. |
<!-- project-levels:end -->

**기술 분류:** 게임 프로그래밍 › Unity 게임플레이 › 물리·흡수·성장·상태

`Unity`
`C#`
`Android`

[빠른 시작](#quick-start) · [저장소 구성](#repository-structure) · [게임 설정](#data-settings)

[핵심 구성](#input-processing-output)

<a name="implementation-details"></a>

<a name="-두-구현-계열과-게임-상태"></a>

## 두 구현 계열과 게임 상태

초기 제품 계열에서는 `GameManager`가 입력·미션·레벨·홀·UI 참조를 연결합니다.

후속 Reference 계열은 `ReferenceGame`의 부분 클래스로 게임·물리·레벨·화면을 나눕니다.

서로 다른 계열의 스크립트와 씬을 같은 시점 프로젝트처럼 섞지 않습니다.

보존된 8차 Reference 구현과 9차 제품 스크립트 8개는 자료 범위가 다릅니다.

제품 GameManager 코드의 상태 흐름은 다음과 같습니다.

- **시작**: 필수 참조와 성장 표 검사 후 Loading →Title →Ready →Playing으로 전환합니다.
- **수집과 종료**: 소비한 물체의 점수·성장·미션을 반영합니다. 목표 완료는 Clearing → LevelClear로 이어집니다. 제한 시간이 있는 레벨에서 시간이 소진되면 Failed로 전환됩니다. 9차에서는 레벨 시작 시 제한 시간이 0이거나 가족 모드의 여유 설정이 켜져 있으면 해당 라운드의 시간 제한과 남은 시간 보너스가 사라집니다. 시간 제한이 있는 라운드는 Ready가 끝나 Playing이 된 뒤부터 시간이 줄어듭니다.
- **보상**: SessionId와 보상 소유권 검사로 이전 세션의 풀링 객체가 중복 지급하는 경로를 막습니다.
- **일시 정지**: 9차 제품 코드에서 앱이 일시 정지되거나 포커스를 잃으면 플레이 중인 라운드의 시간 배율을 0으로 바꾸고 입력을 끕니다. 앱 복귀나 포커스 회복만으로는 재개되지 않습니다. Resume가 호출되면 시간 배율을 1로 되돌려 이어서 플레이합니다.

Reference 8차에서는 진입·이탈 트리거, 지연 성장, 열린 원형 게이지를 변경했습니다. 프레임당 25개 활성화와 성장 지연 0.3초는 처리 설정이며 실제 FPS나 전체 강체 수 제한을 뜻하지 않습니다.

프로필·재화·하트·출석은 로컬 게임 상태이며 서버 결제나 계정 동기화와 다릅니다.

실행에는 같은 차수의 Unity 씬·Packages·ProjectSettings·모델/텍스처·직렬화 참조가 필요합니다.

공개된 C# 스크립트 보관본은 코드 흐름과 비교를 읽는 자료입니다.

Builder와 복구/캐시 도구는 자산을 바꿀 수 있으므로 일반 플레이 명령처럼 일괄 실행하지 않습니다.

각 차수의 카탈로그·물리·저장 클래스와 실제 전체 차이는 아래 독립 안 내에서 이어집니다.

[각 차수의 코드·조건·관측·전체 비교](docs/REVISION_INDEX.md)

<a name="overview"></a>

<a name="latest-changes"></a>
<a name="-최신차수에서-달라진-점"></a>

<a id="최신차수에서-달라진-점"></a>

## 8차 구현과 9차 보관 자료

**8차 · 보존된 Reference 구현** — 실제 수집 트리거·지연 성장과 열린 원형 게이지

별도 [9차 자료](docs/versions/9차.md)는 제품 스크립트 8개를 담은 부분 보관본입니다.

- 모든 배치 물체의 강체·충돌체를 유지하고 ReferencePhysicsTrigger의 진입·이탈 이벤트를 전달합니다. 활성화 작업은 프레임당 25개씩 진행하며, 전체 강체 수는 이 값으로 제한하지 않습니다.
- ReferenceGrowthProgress는 목표·적용 성장 단계를 구분하고 0.3초 뒤 성장시키며 ReferenceGrowthRing은 열린 원형 게이지를 그립니다. 수집 뒤 강체 렌더 유지·승리 후 물리 갱신·전체 bounds 시야 검사가 7차와 다릅니다.

[8차 Reference 구현 자세히 보기](docs/versions/8%EC%B0%A8.md) · [전체 차수 의미 비교](docs/VERSIONS.md)

<a name="-차수-바로가기"></a>

### 차수 바로가기

[1차](docs/versions/1%EC%B0%A8.md) · [2차](docs/versions/2%EC%B0%A8.md) · [3차](docs/versions/3%EC%B0%A8.md) · [4차](docs/versions/4%EC%B0%A8.md) · [5차](docs/versions/5%EC%B0%A8.md) · [6차](docs/versions/6%EC%B0%A8.md) · [7차](docs/versions/7%EC%B0%A8.md) · [8차](docs/versions/8%EC%B0%A8.md)

1~8차에 걸친 게임 구현과 변경 내용을 정리했습니다.

| 관심 있는 내용 | 바로가기 |
| :--- | :---: |
| **코드를 먼저 보고 싶어요** | [8차 Reference 원본 폴더](8%EC%B0%A8/) |
| **이전과 무엇이 다른가요?** | [차수별 해설과 근거](docs/VERSIONS.md) |
| **어떻게 실행하나요?** | [준비 조건과 실행 제약](#quick-start) |

<a name="preview"></a>

<div id="input-processing-output"></div>

<a name="-입력처리출력"></a>

## 입력·처리·출력

| 단계 | 이 프로젝트에서 다루는 내용 |
| :---: | :--- |
| **입력** | 터치 입력·레벨 배치·물체 |
| **처리** | Unity 이동·충돌·흡수, 성장·레벨·로컬 보상 |
| **출력** | 게임 화면·진행 상태·로컬 저장 |

---

<a name="introduction"></a>

<a name="-프로젝트-소개"></a>

## 프로젝트 소개

구멍을 움직여 물체를 흡수하고 성장하는 게임의 개발 과정을 담았습니다.

초기 `GameManager`·미션 구조부터 후속 `ReferenceGame` 기반 구현까지 여러 차수의 게임 코드를 담았습니다. 8차 Reference 구현은 게임 상태, 레벨, 물리, 화면 표현을 부분 클래스로 나누고 프로필·출석 데이터를 별도 클래스로 관리합니다.

| 기능 | 구현 내용 |
| :---: | :--- |
| **흡수·성장** | 홀의 이동과 물체 처리, 성장 표시 |
| **레벨 진행** | 캠페인과 레벨 구성·상태 관리 |
| **화면 구성** | 홈·플레이·프로필·출석·상태 표시 |
| **물리 처리** | 물체와 바닥·홀의 상호작용 |
| **재화·하트** | 코인·부스터·하트 보유와 갱신 |
| **일일 출석** | 로컬 날짜별 1회 수령과 누적 주기 |

![흐름도 · 터치 입력 → 게임 상태 → 이동과 물리 처리 → 흡수와 성장 → 레벨 진행 → 프로필과 재화 → 로컬 날짜](docs/images/portfolio-flow/8bbe0cec1fb91ab2.png)

<details>
<summary>Mermaid 원문</summary>

```mermaid
flowchart LR
    A[터치 입력] --> B[게임 상태]
    B --> C[이동과 물리 처리]
    C --> D[흡수와 성장]
    D --> E[레벨 진행]
    E --> F[프로필과 재화]
    G[로컬 날짜] --> H[출석 보상]
    H --> F
    B --> I[화면과 상태 표시]
```

</details>

<div id="repository-structure"></div>

<a name="-저장소-구성"></a>

## 저장소 구성

주요 코드 경로는 다음과 같습니다.

```text
.
├── 1차/HoleIt_Source/
├── 2차/ … 7차/
├── 8차/Source/
│   ├── Assets/Scripts/
│   │   ├── ReferenceGame.cs
│   │   ├── ReferenceGame.Levels.cs
│   │   ├── ReferenceGame.Physics.cs
│   │   ├── ReferenceGame.Presentation.cs
│   │   ├── ReferenceProfile.cs
│   │   └── ReferenceAttendance.cs
│   ├── Assets/Tests/
│   ├── Tools/
│   ├── Build-Android.ps1
│   └── README.txt
└── docs/VERSIONS.md
```

- [8차 소스](8차/Source/), [게임 중심 코드](8차/Source/Assets/Scripts/ReferenceGame.cs).
- [프로필](8차/Source/Assets/Scripts/ReferenceProfile.cs), [출석](8차/Source/Assets/Scripts/ReferenceAttendance.cs).
- [원래 실행 안내](8차/Source/README.txt), [버전 기록](docs/VERSIONS.md).

<a name="implementation"></a>

<a name="-주요-기술과-차수-구분"></a>

## 주요 기술과 차수 구분

게임은 Unity C# 컴포넌트로 구성하고, Editor 도구로 빌드를 준비합니다. 8차 안내는 Unity `6000.3.6f1`과 Android Build Support를 전제로 합니다.

이전 `HoleItBuilder`와 후속 `ReferenceBuilder` 계열은 생성하는 게임 구성이 다르므로 서로 섞어 실행하지 않아야 합니다.

게임 코드와 개발 도구를 수록했습니다. 실행에는 해당 차수의 모델·텍스처·씬·Packages·ProjectSettings를 함께 준비해야 합니다.

<a name="️-1차부터-8차까지-달라진-점"></a>

### 1차부터 8차까지 달라진 점

**차수:** 1차

**구현 변화:** 미션 최대 3개, 객체 풀, 레벨 기록과 타이머를 갖춘 수집 프로토타입. Transform 기반 끌기·낙하와 반지름 보 간

**차수:** 2차

**구현 변화:** 쌓인 물체의 중력·깨우기와 월드 좌표 드래그, 폭탄 소비 실패, 폭탄 처리 중 승리 유예

**차수:** 3~4차

**구현 변화:** ReferenceCatalog 기반 모델·배치·목표, 최대 1,023개 단위 묶음 렌더링과 30 레벨 상한. 3차 터치 중 조이스틱에서 4차 상시 표시로 변경

**차수:** 5차

**구현 변화:** 별도 LocalPhysics3D 장면과 강체 풀 384개, 비동기 로딩, 로컬 코인·하트·부스터 상점

**차수:** 6차

**구현 변화:** TMP 글꼴, 챌린지·3D 도감·31일 출석, 배치 장애물과 랜덤 폭탄

**차수:** 7차

**구현 변화:** 성장 단계별 속도·카메라 전환, 첫 입력부터 시작하는 타이머, 가까운 목표 최대 5개를 0.1초마다 탐색

**차수:** 8차

**구현 변화:** 모든 배치 물체의 강체·충돌체 유지, 실제 트리거 수집 이벤트, 지연 성장과 열린 원형 게이지, 전체 경계 상자를 이용한 시야 검사

8차의 프레임당 활성화 25개는 전체 강체 수 제한이 아닙니다. 7차까지 남아 있던 강체 풀 384개 제한과 일부 원격 물체의 대체 낙하를 8차의 동작으로 설명하지 않습니다.

초기 직교 카메라와 후기 원근 카메라, 1차 이동 속도 8과 7차 이후 기본 속도 2.6도 서로 다른 구현입니다.

<a name="-성장카메라물리-구성"></a>

### 성장·카메라·물리 구성

8차 `ReferenceGrowthProgress`는 수집 점수를 누적하고 0.3초 뒤 다음 성장 단계를 적용합니다. 진행 링은 128 분할 메시로 그리며, `ReferencePhysicsTrigger`는 진입·이탈 이벤트를 게임 소유자에게 전달합니다.

| 설정 | 후속 Reference 코드 값 |
| :---: | :--- |
| **물리 성장 단계 상한** | 10 |
| **이동 속도** | 시작 2.6, 단계당 0.442 증가, 부스트 계수 1.3 |
| **카메라 시야 각** | 25 → 44, 전환 0.3초 |
| **중력·물리 간격** | 35, 0.02초 |
| **성장 표현** | 0.3초 확대 후 0.15초 복원 |

일부 구현 주석은 참조한 원본 데이터와 RVA를 기록합니다. Android 빌드 스크립트의 500MB 조건은 전체 에셋을 포함한 패키지의 크기 검사입니다.

<div id="quick-start"></div>

<a name="-빠른-시작"></a>

## 빠른 시작

1. `8차/Source/README.txt`와 사용할 차수의 구현을 먼저 확인합니다.
2. Unity 프로젝트에서 해당 차수의 씬·리소스·Packages·ProjectSettings를 함께 준비합니다.
3. Unity Editor에서 임포트·컴파일 오류를 확인한 뒤 프로젝트의 테스트와 플레이 검증을 수행합니다.
4. Android 빌드에는 해당 Editor의 Android 모듈·SDK·NDK·JDK가 필요합니다.

완전한 8차 프로젝트를 준비한 환경에서 제공된 빌드 진입점은 다음과 같습니다.

```powershell
cd "8차/Source"
.\Build-Android.ps1 -UnityPath "C:\Program Files\Unity\Hub\Editor\6000.3.6f1\Editor\Unity.exe"
```

빌드에는 소스 외에 해당 차수의 씬·에셋·프로젝트 설정이 필요합니다. 스크립트는 전체 에셋을 포함한 원본 패키지의 APK 크기 조건도 검사합니다.

<div id="data-settings"></div>

<a name="-게임-데이터와-설정"></a>

## 게임 데이터와 설정

| 항목 | 8차 코드의 값·처리 |
| :---: | :--- |
| **출석 주기** | 31회 누적 |
| **출석 보상** | 1,000 게임 코인 |
| **중복 수령** | 같은 로컬 날짜 재수령 거부 |
| **하트 상한** | 5 |
| **하트 회복 간격** | 1,800초 |
| **승리 보상 상수** | 20 |
| **부스터 가격 상수** | 1,800 |
| **하트 충전 가격 상수** | 900 |

코인·하트·잠금 해제·부스터·출석 상태는 로컬 PlayerPrefs에 저장합니다. 실제 결제나 서버 재화 연동은 구현 범위에 포함되지 않습니다. 무료 플레이·챌린지·일반 캠페인은 비용 처리 방식이 다릅니다.

미션 목표 수와 수집 성장 포인트도 별도로 관리합니다.

출석 조회는 보상을 소비하지 않고, 수령 함수가 날짜·주기와 재화를 갱신합니다. 이는 기기 로컬 날짜를 사용하는 구현이며 서버 검증형 보상 시스템은 아닙니다. 초기 차수의 성장 표·미션·레벨 수를 후속 차수에 그대로 적용하지 않습니다.

<a name="-실행시험-범위"></a>

### 실행·시험 범위

Unity 컴파일과 플레이 검증, Android 빌드와 실제 기기 성능 평가는 각 실행 환경에서 수행합니다.

후기 실행에는 ReferenceCatalog와 모델·충돌 메시·배치/장애물 메타데이터, 스타일·음원·글꼴·TMP 텍스트 프리셋이 필요합니다.

화면의 `465레벨`·`1,010물체` 문구는 공개 사본의 실제 자산 수를 보증하지 않습니다.

일부 코드가 원본 데이터·배치를 참조하므로 모든 모델과 그림을 직접 제작한 것으로 설명하지 않습니다.

Windows 캡처·시험 도구에는 버튼 호출, 폭탄 배치, QA 저장 상태 초기화와 시험용 이동이 포함됩니다.

사용하는 차수의 도구를 확인하고 별도 시험 상태에서 실행해야 합니다.

정지 장면 180 프레임 기록과 순간 이동·시간 가속을 사용한 기능 시험을 제공합니다.

Android 성능과 일반 조이스틱 플레이는 별도로 평가합니다.

<a name="️-편집기시험복구-도구를-사용할-때"></a>

### 편집기·시험·복구 도구를 사용할 때

**도구 묶음:** Editor 제작 도구

**실제 동작과 준비 조건:** 메시·텍스처·프리팹·레벨·씬·프로젝트 설정을 생성하거나 덮어씁니다. 선택한 차수의 에셋과 함께 사용해야 합니다.

**도구 묶음:** 오프라인 정적 검사

**실제 동작과 준비 조건:** 설정·참조·메시·UI 계산 등을 확인하지만 C# 컴파일·PhysX·실제 기기 플레이까지 실행하는 검사는 아닙니다.

**도구 묶음:** 캠페인 시험

**실제 동작과 준비 조건:** 순간 이동·반복 탐색·시간 배속·reflection을 사용하는 경로가 있어 정상 조이스틱 조작 완주와 구분해야 합니다.

**도구 묶음:** 이전 캐시 정리

**실제 동작과 준비 조건:** `cleanup_editor_cache.ps1`은 별도 적용 스위치 없이 조건 확인 뒤 `Library`의 `Bee` 외 직계 항목을 삭제합니다. 일반적인 확인 명령으로 실행하면 안 됩니다.

**도구 묶음:** 후속 캐시 정리

**실제 동작과 준비 조건:** `cleanup_editor_cache-fresh2abi.ps1`은 기본 계획 출력, `-Apply`에서 명시한 캐시만 삭제하며 연결 경로와 후손을 검사합니다. 특정 원래 빌드 증거에 의존합니다.

**도구 묶음:** Gradle 복구·시험 집계

**실제 동작과 준비 조건:** 원래 경로·로그·빌드 증거에 결합된 도구입니다. 집계된 과거 PASS는 현재 소스의 새 전체 시험 성공을 뜻하지 않습니다.

[7차 검증 도구](7차/Verification/)는 원래 사건의 복구용 자료를 포함합니다. `fresh2abi` 도구 역시 임의 환경에 바로 적용하는 범용 복구 프로그램이 아닙니다. 이 저장소를 정리하는 동안 캐시 삭제·Gradle 복구·Unity 시험을 실행하지 않았습니다.

<a name="troubleshooting"></a>

<a name="️-문제-해결"></a>

## 문제 해결

| 증상 | 확인할 내용 |
| :--- | :--- |
| **Unity 프로젝트로 열리지 않음** | 누락된 Packages·ProjectSettings·씬·리소스 준비 여부 |
| **이전 게임 구성이 생성됨** | 실행한 Builder가 선택한 차수와 일치하는지 확인 |
| **Android 빌드 실패** | Unity 버전과 Android Build Support 구성 |
| **출석 보상을 다시 받지 못함** | 같은 로컬 날짜의 수령 여부 |
| **화면·에셋 참조 오류** | 해당 차수의 리소스와 스크립트 조합 |
| **테스트와 기기 동작이 다름** | 소스 테스트·Editor 플레이·실기기 검증을 구분 |

---

<div align="center">

움직이고, 흡수하고, 성장하는 플레이를 만듭니다.

</div>

<!-- apps-revision-audit -->
<a name="-모든-차수보관본과-전체-차이"></a>

## 모든 차수·보관본과 전체 차이

**각 차수의 소스·설정·리소스·사용법·설계를 함께 보관합니다.**

부분 자료와 실제 제품 버전을 각 설명에서 구분합니다.

| 차수·자료 | 자료 폴더·원본 | 상세 설명 · 직전 비교·범위 |
| :---: | :---: | :--- |
| **1차** | [자료 폴더](1%EC%B0%A8) | [상세 설명](docs/versions/1%EC%B0%A8.md)<br>[전체 비교·범위](docs/revision-audit/1%EC%B0%A8.md) |
| **2차** | [자료 폴더](2%EC%B0%A8) | [상세 설명](docs/versions/2%EC%B0%A8.md)<br>[전체 비교·범위](docs/revision-audit/2%EC%B0%A8.md) |
| **3차** | [자료 폴더](3%EC%B0%A8) | [상세 설명](docs/versions/3%EC%B0%A8.md)<br>[전체 비교·범위](docs/revision-audit/3%EC%B0%A8.md) |
| **4차** | [자료 폴더](4%EC%B0%A8) | [상세 설명](docs/versions/4%EC%B0%A8.md)<br>[전체 비교·범위](docs/revision-audit/4%EC%B0%A8.md) |
| **5차** | [자료 폴더](5%EC%B0%A8) | [상세 설명](docs/versions/5%EC%B0%A8.md)<br>[전체 비교·범위](docs/revision-audit/5%EC%B0%A8.md) |
| **6차** | [자료 폴더](6%EC%B0%A8) | [상세 설명](docs/versions/6%EC%B0%A8.md)<br>[전체 비교·범위](docs/revision-audit/6%EC%B0%A8.md) |
| **7차** | [자료 폴더](7%EC%B0%A8) | [상세 설명](docs/versions/7%EC%B0%A8.md)<br>[전체 비교·범위](docs/revision-audit/7%EC%B0%A8.md) |
| **8차** | [자료 폴더](8%EC%B0%A8) | [상세 설명](docs/versions/8%EC%B0%A8.md)<br>[전체 비교·범위](docs/revision-audit/8%EC%B0%A8.md) |
| **9차** | [자료 폴더](9%EC%B0%A8) | [상세 설명](docs/versions/9%EC%B0%A8.md)<br>[전체 비교·범위](docs/revision-audit/9%EC%B0%A8.md) |
| **고유 작업 코드·문서** | [자료 폴더](%EB%B3%B4%EC%A1%B4%EC%9E%90%EB%A3%8C/%EC%9E%91%EC%97%85%EC%86%8C%EC%8A%A4) | [상세 설명](docs/SOURCE_MATERIALS.md)<br>[전체 비교·범위](docs/SOURCE_MATERIALS.md) |

<a name="️-차수별-화면과-검증-이미지"></a>

### 차수별 화면과 검증 이미지

[원문 이미지·차수별 출처·파일 해시](docs/IMAGE_MATERIALS.md)에서 화면과 합성 테스트 입력을 확인할 수 있습니다.

[전체 차수와 자료](docs/REVISION_INDEX.md) · [English revision index](en/docs/REVISION_INDEX.md)
