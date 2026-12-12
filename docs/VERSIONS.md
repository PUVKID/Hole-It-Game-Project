<!-- ky-reader:start -->
<p align="center"><a href="../README.md"><img src="../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="VERSIONS.md">한국어</a> &nbsp; · &nbsp; <a href="../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Hole-It-Game-Project&amp;view=doc&amp;file=docs%2FVERSIONS.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a name="️-차수별로-살펴보기"></a>

# 차수별로 살펴보기

1~8차에 걸친 게임 구현과 변경 내용을 정리했습니다.

| 자료 | 목적·변경 내용 | 보관 상태 | 원본과 설명 |
| :---: | :--- | :--- | :--- |
| **1차** | 미션·풀·시간 제한을 갖춘 수집 프로토타입 | 이전 보관본 | [원본](../1%EC%B0%A8/) · [상세·파일 근거](versions/1%EC%B0%A8.md) |
| **2차** | 쌓인 물체·월드 드래그와 폭탄 실패 | 이전 보관본 | [원본](../2%EC%B0%A8/) · [상세·파일 근거](versions/2%EC%B0%A8.md) |
| **3차** | ReferenceCatalog·배치와 묶음 렌더링 | 이전 보관본 | [원본](../3%EC%B0%A8/) · [상세·파일 근거](versions/3%EC%B0%A8.md) |
| **4차** | 상시 조이스틱·명시적 입력 상태 | 이전 보관본 | [원본](../4%EC%B0%A8/) · [상세·파일 근거](versions/4%EC%B0%A8.md) |
| **5차** | 별도 PhysX 장면·강체 풀과 로컬 상점 | 이전 보관본 | [원본](../5%EC%B0%A8/) · [상세·파일 근거](versions/5%EC%B0%A8.md) |
| **6차** | TMP·챌린지·도감과 31일 출석 | 이전 보관본 | [원본](../6%EC%B0%A8/) · [상세·파일 근거](versions/6%EC%B0%A8.md) |
| **7차** | 성장 속도·카메라·첫 입력 타이머와 물리 복원 | 이전 보관본 | [원본](../7%EC%B0%A8/) · [상세·파일 근거](versions/7%EC%B0%A8.md) |
| **8차** | 실제 수집 트리거·지연 성장과 열린 원형 게이지 | 최신보관본 | [원본](../8%EC%B0%A8/) · [상세·파일 근거](versions/8%EC%B0%A8.md) |

구현 내용, 대응 소스·클래스, 입출력, 실행 조건과 파일 구성을 정리했습니다.

<a name="-차수별-파일-구성"></a>

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 차수별 파일 구성

**아래 표는 연구·개발 파일의 구성입니다.**

주요 기능과 변경 내용은 위 설명에 정리했습니다.

# 현재 공개 파일과 차수별 변화

| 차수·위치 | 현재 파일 | 추가 경로 | 내용 변경 | 이전에만 존재 |
| :---: | ---: | ---: | ---: | ---: |
| `1차` | 64 | 64 | 0 | 0 |
| `2차` | 66 | 66 | 0 | 64 |
| `3차` | 73 | 7 | 1 | 0 |
| `4차` | 75 | 2 | 3 | 0 |
| `5차` | 84 | 9 | 7 | 0 |
| `6차` | 98 | 14 | 13 | 0 |
| `7차` | 120 | 22 | 20 | 0 |
| `8차` | 116 | 4 | 5 | 8 |

- **현재 연구 파일 합계**: **696개**. 루트 `README.md`, `CHANGELOG.md`, `.gitignore`와 `docs/` 관리 문서는 집계에서 제외합니다.
- 자료 위치별 파일 구성과 변경 내역을 정리했습니다.
- 추가·변경·이전 경로 수는 파일 비교 결과입니다. 기능 변경은 [README의 구체적인 구현·차수 설명](../README.md)을 함께 확인하세요.
- 제외된 원데이터·모델·인증정보와 관리 문서는 이 표의 대상이 아닙니다.

<a name="-보관-범위-전체-감사"></a>

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 보관 범위 전체 감사

[첫 화면과 연결된 모든 차수·최종 자료 및 전체 차이](REVISION_AUDIT.md). 부분 보관·제품 버전이 아닌 설정·비교 대상 없음은 해당 페이지에 구분했습니다.
