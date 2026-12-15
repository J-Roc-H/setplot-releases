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
| 2023 · 2025 | 실무 사용 (여러 PC에서 설치·출력까지) |
| 2024 · 2026 | 지원 (2024는 2023과, 2026은 2025와 같은 빌드가 설치됩니다) |
| 2022 이하 | 설치하지 않습니다 |

| 모델 종류 | 상태 |
|---|---|
| 로컬 RVT | 실무 사용 |
| 워크셰어 중앙 모델 (여러 사람 동시 작업) | 공용 묶음 동시 사용은 아직 확인하지 못했습니다 |
| ACC / BIM 360 클라우드 모델 | 실무 사용 (클라우드 모델에서 출력) |

써 보신 환경과 문제를 [문의](#문의--contact)로 알려 주시면 지원 범위를 넓히는 데 큰 도움이 됩니다.

## 설치

1. [Releases](../../releases/latest)에서 `SetPlot_Setup_vX.Y.Z.exe`를 내려받아 실행합니다.
2. 설치 창에 이 PC의 Windows와 설치된 Revit 버전, 설치 종류(처음 설치·업데이트·재설치·이전 판으로 되돌리기)가 표시됩니다. **Y**를 누르면 설치하고 **C** 또는 **Esc**를 누르면 아무것도 바꾸지 않고 끝납니다. Enter만 누르면 다시 묻습니다.
3. 관리자 권한 없이 설치됩니다. Revit이 켜져 있어도 설치·업데이트할 수 있으며, 다음에 SetPlot 창을 열 때 새 판으로 바뀝니다.
4. Revit을 켤 때 **「보안 - 서명되지 않은 애드인」** 창이 뜨면 **[항상 로드]**를 누르세요. 업데이트하면 새 판이 새 폴더에 설치되므로 다음 Revit 시작 때 같은 창이 다시 뜹니다. 그때도 **[항상 로드]**를 누르면 됩니다.
5. SetPlot 창 오른쪽 아래에 표시되는 버전이 내려받은 버전과 같으면 완료입니다.

이전 판(v2.2.x 이하)에서 v2.3.0 이상으로 올릴 때는 Revit이 먼저 읽는 로더가 바뀌므로, 설치 후 Revit을 한 번 재시작해야 합니다. v2.3.0에서 v2.3.1로 올릴 때는 SetPlot 창만 닫았다 다시 열면 됩니다.

### 내려받은 파일 확인

PowerShell에서 아래 결과가 릴리스 설명의 SHA-256과 같은지 확인합니다.

```powershell
Get-FileHash .\SetPlot_Setup_vX.Y.Z.exe -Algorithm SHA256
```

### 서명 안내

- 설치 파일과 기능 파일은 게시자 **"Da Bimci"의 자체 서명 인증서**로 서명되어 있습니다. 외부 기관이 게시자를 검증한 인증서는 아닙니다.
- 설치 프로그램은 **Windows 인증서 저장소에 아무것도 등록하지 않습니다.**
- Revit이 먼저 읽는 작은 로더 파일은 서명하지 않았습니다. 그래서 Revit이 「보안 - 서명되지 않은 애드인」 창을 띄웁니다. 로더는 기능 파일의 서명이 설치 파일에 고정된 게시자 인증서와 정확히 일치할 때만 불러오고, 변조되거나 서명이 없는 파일은 거부합니다.
- 내려받은 파일의 SHA-256은 각 릴리스 설명에 적어 둡니다. 내려받은 파일과 비교할 수 있습니다.

## 제거

1. Revit을 모두 닫습니다(Revit이 켜져 있으면 제거하지 않고 닫아 달라고 안내합니다).
2. Windows **설정 → 앱 → 설치된 앱**(Windows 10은 **앱 및 기능**)에서 **SetPlot**을 찾아 **제거**를 누릅니다.
3. SetPlot 파일과 Revit 애드인 등록이 지워집니다. 출력한 PDF·DWG와 다른 애드인은 그대로 둡니다.

SetPlot이 추가한 단축키는 SetPlot이 직접 기록해 둔 것만 지웁니다. 어떤 Revit 버전의 단축키 파일이 없어서 지우지 못했다면 그 버전은 건너뛰고 제거는 끝까지 진행합니다. 남은 단축키는 SetPlot을 다시 설치한 뒤 제거하거나, Revit의 **키보드 단축키** 창에서 직접 지울 수 있습니다.

## 제품 개선 참여 (선택)

처음 설치할 때 **[1/2] ① 수집·이용**, **[2/2] ② 국외 이전**을 따로 묻습니다(**Y** 동의 · **N** 동의하지 않음 · **C** 설치 취소). **둘 다 동의한 경우에만 보내며, 하나라도 동의하지 않으면 수집 없이 설치되고 모든 기능을 그대로 쓸 수 있습니다.** 업데이트·재설치는 이전 선택을 유지하고(동의 문안이 바뀐 판이면 다시 묻습니다), 무인 설치(`-q`)는 묻지 않고 꺼 둡니다.

| 구분 | 내용 |
|---|---|
| 보내는 것 | 무작위 설치 ID, 설치·업데이트 결과, 실행 환경(Revit·Windows·.NET 버전, 언어, CAD 엔진 종류), 출력 형식·수·결과·소요 시간, 정제된 오류 정보(오류 코드·발생 위치) |
| 보내지 않는 것 | 프로젝트명·도면명·파일 경로·도면 내용, 사용자·컴퓨터 이름, 오류 메시지 원문 |
| 보유 기간 | 원본 30일, 오류 정보 90일, 설치 ID 등록 정보는 마지막 수신 후 90일. 그 뒤에는 설치 ID 없는 날짜별 합계만 보관 |
| 국외 이전 | Cloudflare, Inc.(미국)에 통계 수신·저장 위탁 — 미국(본사), 통계 데이터베이스가 있는 Cloudflare 아시아·태평양 지역 데이터센터 소재 국가, 전송 중 거치는 Cloudflare 데이터센터 소재 국가. 저장 위치는 Cloudflare가 정하며 특정 국가를 보장하지 않음(확인된 위치는 개인정보 처리방침 06절) |
| 바꾸기·삭제 | SetPlot 창 오른쪽 아래 버전 표시를 오른쪽 클릭 → **제품 개선 참여…** (참여·중단, 보낼 내용 보기, 보낸 기록 삭제 요청, 설치 ID 복사) |
| 기관에서 끄기 | 레지스트리 `HKLM\SOFTWARE\Policies\Da Bimci\SetPlot` (또는 HKCU)의 `DisableProductImprovement` = DWORD 1 |

자세한 내용: [개인정보 처리방침 — SetPlot 제품 개선 참여](https://dev.dabimci.com/privacy/#setplot-improvement)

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
- SetPlot에는 외부 구성요소 PDFsharp 6.2.4(MIT)와 Microsoft .NET 구성요소가 들어 있습니다. 라이선스 고지 전문은 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)와 설치 폴더 설명서(README.txt) 끝에 있습니다.

---

## English

SetPlot is a free Revit add-in for batch exporting sheets to PDF / DWG, with saved export bundles,
multi-RVT export into delivery folders, combined PDF, team-shared bundles stored inside the RVT,
and optional DWG post-processing (requires an external CAD).

- **Download:** [latest release](../../releases/latest)
- **In practical use:** Revit 2023 and 2025 on several PCs, including ACC cloud models. Revit 2024 / 2026 are
  supported with the same builds (2024 = 2023 build, 2026 = 2025 build); Revit 2022 is not installed.
  Several people using one shared bundle on the same central model at once is not yet confirmed.
- **Signing:** self-signed by "Da Bimci". The installer does not add anything to Windows certificate stores
  and needs no admin rights. The small loader that Revit reads first is unsigned, so Revit shows
  "Security - Unsigned Add-In" — choose "Always Load". Each update installs into a new folder, so Revit asks again
  once after an update. The loader only loads feature files whose signature matches its pinned publisher certificate.
  Upgrading from v2.2.x or earlier to v2.3.0 or later needs one Revit restart (the loader changed);
  from v2.3.0 to v2.3.1, just close and reopen the SetPlot window.
  SHA-256 of each download is listed in the release notes.
- **Install / remove:** the installer shows your Windows and Revit versions and the install kind; press Y to install,
  C or Esc to leave everything unchanged. Updating while Revit runs is fine. Remove it from Windows Settings → Apps
  with Revit closed; exported files and other add-ins are kept.
- **Product improvement (optional):** on first install the installer asks separately for consent to collection/use
  and to transfer abroad; usage statistics and sanitized error information are sent only when both are accepted.
  Every feature works without it, and it can be stopped (with a deletion request) from the version label's
  right-click menu. Details: [privacy policy](https://dev.dabimci.com/privacy/#setplot-improvement).
- **Contact:** [Issues](../../issues/new/choose) · [Discussions](../../discussions) · [private feedback](https://dev.dabimci.com/feedback/).
  Please remove project or drawing names from logs and screenshots before posting.
- Free to use. Source code is not published.
- Third-party components: PDFsharp 6.2.4 (MIT) and Microsoft .NET packages — full notices in
  [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) and at the end of the bundled README.txt.
