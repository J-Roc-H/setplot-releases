# SetPlot

Revit 시트를 PDF / DWG로 한 번에 내보내는 무료 Revit 애드인입니다.
A free Revit add-in for batch PDF / DWG export of sheets. (English below)

**[⬇ 최신 버전 내려받기 (Releases)](../../releases/latest)** · [문의하기](#문의--contact) · [Da Bimci 홈페이지](https://dev.dabimci.com/)

---

## 무엇을 하나요

- 시트 세트별 PDF + DWG 동시 배치 출력, 파일명 자동 지정(시트번호 시트이름)
- "내보내기 묶음"을 용도별로 저장해 두고 체크한 묶음을 한 번에 출력
- 여러 RVT를 한 번에 출력하고 납품 폴더 구조(공종별)로 정리
- PDF 합본(시트별 진행 표시와 취소)
- **공용 묶음**: 팀이 같은 출력 묶음을 RVT 안에 저장해 함께 사용
- DWG 후처리(외부 CAD 필요): Model Space 변환 · 뷰포트 경계선 숨기기 · 줌 익스텐트

## 지원 범위

| Revit | 상태 |
|---|---|
| 2025 | 실제 사용 확인 |
| 2023 · 2024 · 2026 | 실험적 지원 (설치는 되지만 아직 확인하지 못했습니다) |
| 2022 이하 | 설치하지 않습니다 |

| 모델 종류 | 상태 |
|---|---|
| 로컬 RVT | 확인 |
| 워크셰어 중앙 모델 (여러 사람 동시 작업) | 공용 묶음 동시 사용은 아직 확인하지 못했습니다 |
| ACC / BIM 360 클라우드 모델 | 아직 확인하지 못했습니다 |

확인하지 못한 환경에서 문제가 생기면 [문의](#문의--contact)로 알려 주세요. 지원 범위를 넓히는 데 가장 큰 도움이 됩니다.

## 설치

1. [Releases](../../releases/latest)에서 `SetPlot_Setup_vX.Y.Z.exe`를 내려받아 실행합니다.
2. 관리자 권한 없이 설치됩니다. Revit이 켜져 있어도 설치할 수 있습니다.
3. Revit을 처음 켤 때 SetPlot에 대한 애드인 보안 확인 창이 뜨면 **[항상 로드]**를 누르세요. 그 Revit 버전에서는 다시 묻지 않습니다.
4. SetPlot 창 오른쪽 아래에 표시되는 버전이 내려받은 버전과 같으면 완료입니다.

v1.x에서 올리는 경우 설치 후 Revit을 한 번 재시작해야 합니다.

### 서명 안내

- SetPlot은 게시자 **"Da Bimci"의 자체 서명 인증서**로 서명되어 있습니다. 외부 기관이 게시자를 검증한 인증서는 아닙니다.
- 설치 프로그램은 **Windows 인증서 저장소에 아무것도 등록하지 않습니다.**
- SetPlot은 설치 파일에 들어 있는 게시자 인증서와 서명이 정확히 일치하는 파일만 불러오고, 변조된 파일은 거부합니다.
- 내려받은 파일의 SHA-256은 각 릴리스 설명에 적어 둡니다. 내려받은 파일과 비교할 수 있습니다.

## 문의 · Contact

문의를 적극적으로 받습니다. 편한 방법을 고르세요.

- **버그 신고 / 기능 제안 / 사용 문의** → [Issues](../../issues/new/choose)
- **사용법 이야기, 활용 사례 공유** → [Discussions](../../discussions)
- **공개하기 어려운 내용** → [홈페이지 문의](https://dev.dabimci.com/feedback/)

로그(`%APPDATA%\SetPlot\export_log.txt`)나 화면을 첨부하기 전에 **프로젝트명·도면명 같은 회사 정보가 들어 있지 않은지** 꼭 확인해 주세요.
Issues와 Discussions는 누구나 볼 수 있습니다.

## 사용 조건

- 무료로 사용할 수 있습니다.
- 소스 코드는 공개하지 않습니다. 이 저장소에는 설치 파일과 안내만 있습니다.
- 사용한 외부 구성요소의 라이선스 고지는 설치 폴더의 설명서에 있습니다.

---

## English

SetPlot is a free Revit add-in for batch exporting sheets to PDF / DWG, with saved export bundles,
multi-RVT export into delivery folders, combined PDF, team-shared bundles stored inside the RVT,
and optional DWG post-processing (requires an external CAD).

- **Download:** [latest release](../../releases/latest)
- **Verified:** Revit 2025. Revit 2023 / 2024 / 2026 are experimental; Revit 2022 is not installed.
  ACC cloud models and multi-user shared bundles are not yet verified.
- **Signing:** self-signed by "Da Bimci". The installer does not add anything to Windows certificate stores
  and needs no admin rights; SetPlot only loads files whose signature matches its pinned publisher certificate.
  Revit asks once per version — choose "Always Load". SHA-256 of each download is listed in the release notes.
- **Contact:** [Issues](../../issues/new/choose) · [Discussions](../../discussions) · [private feedback](https://dev.dabimci.com/feedback/).
  Please remove project or drawing names from logs and screenshots before posting.
- Free to use. Source code is not published.
