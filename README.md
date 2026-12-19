<p align="center">
<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/poster-dark.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/poster-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-dark.webp" type="image/webp">
  <source srcset="assets/cover-light.webp" type="image/webp">
  <img src="assets/poster-light.png" width="100%" alt="HYSYS Companion. 왼쪽에 앱 로고와 이름, 오른쪽 창에서 분리기, 압축기, 냉각기로 된 흐름도에 흐름이 지나가고 확인 빛이 장치를 차례로 지나며 초록 체크를 붙인다.">
</picture>
</p>

<p align="center">
  <b>Aspen HYSYS를 말로 다루는<br>Windows 데스크톱 앱</b><br>
  A Windows desktop app that works beside Aspen HYSYS
</p>

<p align="center">
  <a href="https://github.com/wjgoarxiv/hysys-companion-releases/releases/latest"><img src="https://img.shields.io/github/v/release/wjgoarxiv/hysys-companion-releases?label=latest&amp;labelColor=16161e&amp;color=7aa2f7" alt="최신 릴리스 / Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-7aa2f7?labelColor=16161e" alt="Windows 10, 11">
</p>

<p align="center">
  <a href="#ko">한국어</a> · <a href="#en">English</a> · <a href="https://github.com/wjgoarxiv/hysys-companion-releases/releases/latest"><b>다운로드 / Download</b></a> · <a href="https://wjgoarxiv.github.io/hysys-companion-releases/"><b>소개와 튜토리얼 / Intro and tutorial</b></a>
</p>

<br>

<a id="ko"></a>

# 한국어

[다운로드](#다운로드) · [소개와 튜토리얼](#소개와-튜토리얼) · [기능](#기능) · [운용 사례](#운용-사례) · [설치와 업데이트](#설치와-업데이트) · [요구 사항](#요구-사항) · [자주 묻는 질문](#자주-묻는-질문)

HYSYS Companion은 Aspen HYSYS 옆에서 쓰는 Windows 데스크톱 앱이에요. 새 케이스를 말이나 PFD 그림으로 만들고, 열려 있는 케이스에 묻고, 말로 바꿔요. 바뀔 내용을 먼저 보여주고, 승인한 뒤에만 HYSYS에 적용해요.

이 저장소에는 설치 파일, 소개와 튜토리얼 사이트, 예시 데이터로 도는 화면 데모가 있어요. 앱의 엔진 코드는 들어 있지 않아요.

## 다운로드

**[최신 설치 파일 받기](https://github.com/wjgoarxiv/hysys-companion-releases/releases/latest)**

릴리스 페이지의 `HYSYSCompanion_Native_Setup_<버전>.exe` 가 설치 파일이에요. 앱 안에서도 새 버전을 확인하고 받을 수 있어요. [설치와 업데이트](#설치와-업데이트)를 보세요.

## 소개와 튜토리얼

설치하기 전에 브라우저에서 한 페이지로 볼 수 있어요. 앞부분 "소개"는 앱으로 무엇을 할 수 있는지 17장으로 보여 줘요(한국어·영어). 이어지는 "따라 하기"는 연습 화면 위에서 안내 말풍선이 다음에 누를 곳을 짚어 줘요. 15단계를 직접 누르거나 "그냥 보기"로 지켜볼 수 있어요. 왼쪽 목차에서 원하는 곳으로 바로 갈 수 있어요.

<p align="center">
  <a href="https://wjgoarxiv.github.io/hysys-companion-releases/#tutorial">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/tutorial/poster-dark.png">
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/tutorial/poster-light.png">
      <source media="(prefers-color-scheme: dark)" srcset="assets/tutorial/tutorial-dark.webp" type="image/webp">
      <source srcset="assets/tutorial/tutorial-light.webp" type="image/webp">
      <img src="assets/tutorial/poster-light.png" width="800" alt="튜토리얼 5단계 미리보기. 안내 말풍선이 메뉴의 새 케이스를 짚고, 말로 설명하기를 고른 뒤 요청 입력칸으로 옮겨 가며 예시 요청이 들어간다.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://wjgoarxiv.github.io/hysys-companion-releases/#intro"><img src="https://img.shields.io/badge/%EC%86%8C%EA%B0%9C-7dcfff?style=for-the-badge&labelColor=16161e" alt="소개부터 보기"></a>
  <a href="https://wjgoarxiv.github.io/hysys-companion-releases/#tutorial"><img src="https://img.shields.io/badge/%ED%8A%9C%ED%86%A0%EB%A6%AC%EC%96%BC%20%EC%97%B4%EA%B8%B0-7aa2f7?style=for-the-badge&labelColor=16161e" alt="튜토리얼 열기"></a>
  <a href="https://wjgoarxiv.github.io/hysys-companion-releases/ui-shell/"><img src="https://img.shields.io/badge/%ED%99%94%EB%A9%B4%20%EB%8D%B0%EB%AA%A8-9ece6a?style=for-the-badge&labelColor=16161e" alt="화면 데모"></a>
</p>

- **소개와 튜토리얼**: [https://wjgoarxiv.github.io/hysys-companion-releases/](https://wjgoarxiv.github.io/hysys-companion-releases/). 처음이면 [소개](https://wjgoarxiv.github.io/hysys-companion-releases/#intro)부터 읽고, 이어서 [따라 하기](https://wjgoarxiv.github.io/hysys-companion-releases/#tutorial)로 넘어가세요. 따라 하기는 한국어로만 있어요.
- **HTML 파일로 내려받기**: 페이지 위쪽의 '내려받기' 버튼을 누르면 소개와 따라 하기가 모두 든 파일 하나를 받아요. 인터넷 없이 더블클릭으로 열려요. [바로 받기](https://wjgoarxiv.github.io/hysys-companion-releases/download/HYSYS-Companion-guide.html). 받은 파일의 따라 하기 진행 상황은 웹페이지와 따로 저장돼요.
- **화면 데모**: 앱의 실제 화면 코드를 예시 데이터로 돌려요. 빈 화면에서 말로 새 케이스를 시작해 질문, 초안, 승인 카드까지 눌러 볼 수 있어요. HYSYS나 AI에는 연결하지 않아서 케이스를 만들거나 열지는 못해요. 코드는 [`ui-shell/`](ui-shell/)에 있어요.

## 기능

### 새 케이스: 말이나 그림에서 시작해요

말로 설명하거나, PFD 그림(PNG, JPEG, PDF)을 올리면 앱이 초안 그림을 먼저 보여줘요. 초안을 말로 고치거나 직접 고친 뒤, 복사본에서 HYSYS 확인 계산을 돌려요. 계산이 끝나고 승인하면 케이스가 열려요.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/workflow-dark.png">
    <img src="assets/workflow-light.png" width="900" alt="흐름도. A 새 케이스: 말, PFD 그림, PDF 도면에서 시작해 초안 그림, 사람이 고치기, 복사본 확인, 승인하고 열기 순서로 이어지고, 계산이 수렴하지 않으면 막힌 장치를 알려주며 고치기로 돌아간다. B 열린 케이스 에이전트: 말로 요청, 바뀔 값 미리보기, 승인, 적용 순서이고 다음 요청으로 돌아간다.">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screens/newcase-approval-dark.png">
    <img src="assets/screens/newcase-approval-light.png" width="700" alt="새 케이스 화면. 위에는 템플릿 준비부터 케이스 열기까지 6단계 진행 카드가 승인 단계에 멈춰 있고, 아래에는 이렇게 만들려고 해요 초안 흐름도와 초안 고치기 버튼, 초안과 도면 탭이 있다.">
  </picture>
  <br>
  <sub>가스 압축 템플릿으로 만든 새 케이스가 승인을 기다리는 화면</sub>
</p>

- "이렇게 만들려고 해요" 카드에서 성분·스트림·조건·장치 값·이름·물성 패키지를 바로 고치고 되돌릴 수 있어요. 성분을 빼면 모든 스트림 조성이 100%로 다시 맞춰지고, 스트림에 적은 압력·온도는 HYSYS에 그대로 들어가요.
- 계산이 수렴하지 않은 케이스도 "수렴하지 않은 채로 열기"로 열 수 있어요. 열린 뒤에는 수렴하지 않은 재순환과 값이 정해지지 않은 스트림을 카드에 보여줘요. 열기에 실패해도 초안이 남아 있어요.
- 빠진 값은 추천값과 함께 물어보고, 앱이 채운 값은 결과에 모두 보여줘요. 채운 값에는 "자동 보정", "기본값", "AI 추정" 표시가 붙어요.
- 말로 만들 때는 공정을 웹에서 먼저 찾아 참고해요. 참고한 페이지는 초안 카드에 보여요. 설정 > 웹 자료 찾기에서 끌 수 있어요.
- 중간에 오류가 나거나 연결이 끊겨도 "멈춘 곳부터 다시"로 이어가요. 앞에서 만든 초안과 답변은 그대로 써요.
- 진행 카드가 지금 하는 일, 보통 걸리는 시간, 쉬운 단계 이름을 보여줘요. 카드 안의 취소 버튼으로 실제로 멈출 수 있어요.
- 새 케이스를 돌려 두고 다른 창에서 일하면, 승인 대기·답변 필요·멈춤·완료 때 Windows 알림과 작업표시줄 깜빡임으로 알려줘요. 돌아오면 "자리 비운 사이" 카드가 그동안 있었던 일을 보여줘요.
- 만든 케이스 사본은 `문서\HYSYS Companion\cases`에 저장돼요.
- 여러 쪽짜리 PDF는 쪽 미리보기에서 읽을 쪽을 골라요.
- 데모 PFD 다섯 장(LNG 기화, 가스 압축, 2단 플래시, 프로판 냉동, 혼합·감압)으로 바로 시작해 볼 수 있어요.

### 열린 케이스: 묻고, 고치고, 되돌려요

- **케이스 홈**: HYSYS에서 연 케이스의 흐름도와 "먼저 볼 문제"가 바로 보여요. 다른 케이스로 바꾸면 따라와요.
- **문제**: 수렴하지 않는 장치의 원인과 고칠 값을 보여줘요. 승인하면 적용해요.
- **에이전트**: "Feed 온도를 40 °C로 바꿔줘"처럼 말로 바꿔요. 바뀔 값을 전후로 미리 보여주고, 승인한 뒤에만 적용하고, 되돌릴 수 있어요. 구조를 바꾸면 원본은 두고 `_vN.hsc` 새 파일을 만들어요.
- **질문**: "이 탑의 환류비는?"처럼 물으면 열린 케이스의 실제 값으로 답해요. 파일에서 못 찾은 값은 못 찾았다고 말해요.
- **버전**: 스냅샷을 저장하고, 두 버전을 값과 단위까지 비교하고, 이전 버전을 새 파일로 열어요.
- **스터디**: 설계 케이스 표, 값 바꿔 보기(스윕), Dynamics 실행을 복사본에서 하나씩 차례로 돌리고, 끝나면 알려줘요. Dynamics(케이스 홈 준비 카드, 새 케이스 옵션, 스터디의 동적 모사)는 아직 실험 기능이에요. 동적 사본은 지금은 밸브와 분리기로 된 공정에서 자동으로 만들어요. 압축기나 냉각기가 있으면 어떤 장치 때문인지 알려줘요.
- **PFD**: 장치나 스트림을 누르면 들어오고 나가는 흐름과 값을 보여줘요. "보기 방식"에서 **도면 보기**를 고르면 장치 기호가 들어간 PFD 도면으로 보고, 확대·축소·맞춤을 할 수 있어요.
- **흐름도 아이콘 정리**: 케이스 홈의 "흐름도 아이콘 정리"를 누르면 공급은 왼쪽, 제품은 오른쪽으로 아이콘 위치만 정리해요. 장치·연결·값은 그대로예요. 결과는 새 버전 파일(`_vN.hsc`)로 저장하고 원본은 바꾸지 않아요. 외부 AI도 같은 작업을 요청할 수 있고, 앱에서 승인해야 실행돼요.
- **도면 저장**: 케이스 홈과 새 케이스 초안의 흐름도를 표제란과 스트림 표가 있는 도면으로 SVG, PNG, PDF로 저장해요.
- **Agent Link**: 외부 AI 도구(Claude Code, Claude Desktop, Codex CLI, Gemini CLI, Cursor, VS Code, Grok Build, OpenCode)를 버튼 한 번으로 연결해요. 앱에 AI 계정이 없어도 연결한 도구가 새 케이스를 만들고 열린 케이스를 고칠 수 있어요. 연결 전에 **동작 미리보기**로 요청 → 도구 호출 → 승인 → HYSYS 적용 과정을 실제 케이스로 먼저 볼 수 있어요. 연결되면 승인 대기열, 도구 기록, 케이스 지표를 한 화면에서 지켜봐요. 쓰고 있는 에이전트 안에서 직접 등록하고 싶으면 도구 옆 **미리보기**를 누르세요. 이 PC의 실제 경로로 만든 등록 명령(CLI)이나 설정 내용(앱)과 확인 방법을 보여 주고, **명령 복사**로 바로 붙여 넣을 수 있어요.
- **튜토리얼**: 실제 화면 위에서 16단계로 따라 해요. 단계마다 앱에서 녹화한 짧은 영상이 나오고, 누르면 크게 볼 수 있어요. 멈춘 곳부터 이어 할 수 있어요. 브라우저용 연습판은 [소개와 튜토리얼](#소개와-튜토리얼)에 있어요.

### 화면 둘러보기

<table>
<tr>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/case-home-dark.png">
  <img src="assets/screens/case-home-light.png" width="420" alt="케이스 홈. 압축기, 쿨러, 분리기로 된 흐름도와 SVG, PNG, PDF 저장 버튼, 먼저 볼 문제 칸.">
</picture>
<br><sub>케이스 홈</sub>
</td>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/agent-approval-dark.png">
  <img src="assets/screens/agent-approval-light.png" width="420" alt="에이전트 패널. Feed Gas 온도를 25 °C에서 40 °C로 바꾸는 요청이 미리보기를 마치고 승인하고 적용, 버리기 버튼을 보여준다.">
</picture>
<br><sub>에이전트 승인 대기</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/newcase-revise-dark.png">
  <img src="assets/screens/newcase-revise-light.png" width="420" alt="초안 고치기 패널. 말로 고치기 입력칸과 장치 추가, 스트림 추가, 연결, 연결 끊기, 지우기 탭.">
</picture>
<br><sub>초안 고치기</sub>
</td>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/pdf-picker-dark.png">
  <img src="assets/screens/pdf-picker-light.png" width="420" alt="새 케이스 그림 입력. 세 쪽짜리 PDF의 쪽 미리보기와 데모 PFD 다섯 장.">
</picture>
<br><sub>PDF 쪽 고르기</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/versions-dark.png">
  <img src="assets/screens/versions-light.png" width="420" alt="버전 화면. 스냅샷 두 개를 구조, 사양, 값으로 비교했고, 바뀐 것이 없다고 보여준다.">
</picture>
<br><sub>버전</sub>
</td>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/studies-dark.png">
  <img src="assets/screens/studies-light.png" width="420" alt="스터디 화면. Feed Gas 온도를 10 °C에서 50 °C까지 바꾼 스윕 6회가 모두 수렴하고 E-100 열량을 표로 보여준다.">
</picture>
<br><sub>스터디</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/away-card-dark.png">
  <img src="assets/screens/away-card-light.png" width="420" alt="자리 비운 사이 카드. 새 케이스가 15시 15분에 열렸다고 알려준다.">
</picture>
<br><sub>자리 비운 사이</sub>
</td>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/settings-ai-dark.png">
  <img src="assets/screens/settings-ai-light.png" width="420" alt="설정의 AI 계정과 AI 모델. 연결된 계정, 모델, 추론 강도, 응답 속도.">
</picture>
<br><sub>AI 계정과 모델</sub>
</td>
</tr>
</table>

<sub>설치한 앱에서 찍은 화면이에요. 파일 경로와 프로세스 번호는 가렸어요.</sub>

### 이런 공정을 만들어요

<p align="center">
  <img src="assets/pfd-gas-compression.png" width="900" alt="가스 압축 열차 PFD. 공급 가스가 입구 분리기 V-101, 압축기 K-101, 후단 냉각기 E-101, 제품 분리기 V-102를 지나 제품 가스가 되고, 압축기 토출에서 흡입으로 되돌리는 재순환 라인과 스트림 표가 있다.">
  <br>
  <sub>가스 압축 열차 예시. 온도와 압력은 예시 값이에요.</sub>
</p>

### 안전하게 쓰는 방법

- 케이스는 승인하기 전에 바뀌지 않아요. 새 케이스, 구조 변경, 스터디는 복사본에서 먼저 계산하고, 값 변경은 미리보기로 보여준 뒤 실패하면 되돌려요.
- 앱이 띄운 HYSYS만 앱이 관리해요. 직접 켠 HYSYS는 건드리지 않고 알려만 줘요.
- HYSYS에 확인 창이 떠 있으면 앱은 창을 누르지 않고 기다려요. 창 내용은 진행 카드에 보여줘요. 예외는 하나예요. 앱이 만든 확인용 복사본을 활성화할지 묻는 창에는 앱이 "아니요"로 답해요.
- 진단 정보는 설정에서 저장할 수 있어요. 키는 지우고 저장하지만 파일 경로는 남아요.

## 운용 사례

아래 9개는 테스트용으로 만든 데모 케이스예요. 숫자는 플랜트 데이터가 아니라 HYSYS가 푼 결과예요. 각 사례에서 AI 에이전트(Claude Code)가 HYSYS Companion [플러그인](https://github.com/wjgoarxiv/hysys-companion-plugin) 도구만으로 열린 케이스를 읽고, 변경안을 사본에서 시험하고, 스터디를 사본에서 돌린 뒤, 회의용 메모를 썼어요. 사람은 처음 질문만 줬어요. 아홉 건 모두 열린 케이스는 바뀌지 않았고 적용 요청도 없었어요. 그림은 각 케이스를 Aspen HYSYS V11에서 열어 PFD 화면을 그대로 캡처한 것이에요. 누르면 원본 크기로 열려요. 메모가 짚은 한계와 계산하지 못한 조건도 그대로 적었어요. 1~7번은 v0.10.52 이전 엔진으로 돌려서 `change_request_trial`이 값 미리보기만 했어요. 지금은 변경안을 사본에서 풀어요(8·9번). 10·11번은 새 케이스를 말로 만든 사례예요. 11번에서는 사람이 앱에서 새 케이스 열기와 흐름도 정리를 승인했어요.

| # | 케이스 | 운전 질문 | 스터디 / 실행 | 핵심 결과 |
|---|---|---|---|---|
| 1 | `lng_bunkering_demo.hsc` | 수급선 탱크압이 오르면 BOG 압축기 동력과 쿨러 열부하는 어떻게 바뀌나? | 2건 / 7회 (7회 수렴) | BOG 압력 101.3 → 200.0 kPa에서 K-100 동력 188.1 → 109.3 kW, E-100 열부하 338.8 → 258.9 kW. 다만 BOG 유량이 입력 고정값이라 "현 사양으로 충분하다"는 근거로는 부족 |
| 2 | `lng_terminal_pts_bunkering.hsc` | 벙커링 속도를 1,500 → 2,000 m³/h로 올려도 BOG 압축기 K-101이 버티나? | 결과 낸 스터디 2건 / 19회 (16회 수렴, 3회 실패) | 부두 배관 입열이 평소(95 kW)일 때 2,000 m³/h는 K-101 흡입 7,200 kg/h(정격 8,000 kg/h의 90 %). 입열이 10배(950 kW)면 8,543 kg/h로 정격 초과 |
| 3 | `megi_fgss.hsc` | ME-GI 연료가스 온도를 45 → 55 °C로 올려도 HP 기화기와 HP 펌프가 부하별로 정격 안에 드나? | 2건 / 11회 (6회 수렴, 5회 실패) | 45 °C, 100% MCR에서 E-201 열부하 1,437.39 kW(정격 1,600 kW의 89.8 %). 55 °C는 계산하지 못해 판단 보류 |
| 4 | `fpso_teg_dehydration.hsc` | 입구 가스가 뜨겁고 TEG 순환량을 줄이면 건조 가스 수분 84 ppmv 기준을 지키나? | 2건 / 23회 (23회 수렴) | 입구 30 °C에서는 전 순환량이 기준 이내(65.1~65.6 ppmv), 35 °C부터는 전부 초과(86.1~86.4 ppmv). 순환량 25 % 감소는 65.6 → 65.2 ppmv |
| 5 | `fpso_gas_compression.hsc` | 수반가스량이 늘면 압축기 구동기(각 4,500 kW)와 냉각기(각 9,000 kW) 한계 안에서 돌 수 있나? | 2건 / 9회 (8회 수렴, 1회 실패) | 냉각기 출구 35 °C에서 설계의 105 %까지는 한계 안, 110 %에서 K-100 4,569 kW와 E-101 9,144 kW가 한계 초과. 40 °C 이상은 계산하지 못함 |
| 6 | `fpso_dewpoint_control.hsc` | 하절기 칠러 가용 열부하 1,400 kW 안에서 칠러 출구 온도를 어디까지 올려야 하나? | 2건 / 38회 (38회 수렴) | 현재 -15 °C는 설계 유량에서 1,569.8 kW로 한계 초과. -10 °C로 올리면 1,169.8 kW. 단, 교환기 열수지가 287.4 kW 어긋나 보정하면 결론이 달라짐 |
| 7 | `fpso_fuel_gas_conditioning.hsc` | 예열기 E-400을 우회해 예열 없이 가스터빈 연료가스를 공급할 수 있나? | 3건 / 30회 (30회 수렴) | 예열 없이는 KO 드럼 액이 688 kg/h(한계 300 kg/h). 검토한 16개 조합 모두 한계 초과(563~2,330 kg/h) |
| 8 | `ccs_co2_compression.hsc` | 겨울에 E-503 출구가 20 °C까지 내려가도 액체 CO2 없이 압축기 한계 안에서 운전되나? | 2건 + 변경 시험 사본 1회 / 29회 (29회 수렴) | E-503 출구 20 °C에서 V-503 액량 0, 이슬점 여유 10.52 °C(요구 10 °C). 만족 범위는 E-503 출구 20~35 °C, CO2 100~130 t/h. 권고 설정값 25 °C |
| 9 | `fsru_regas_recondenser.hsc` | 야간 저송출(100 t/h)과 STS 중 BOG 12 t/h에서 재응축기 벤트 없이 운전되나? 압력을 1,000 kPa로 올리면 나아지나? | 2건 + 변경 시험 사본 1회 / 65회 (65회 수렴) | 64회 모두 벤트 0. 실제 제약은 BOG 12 t/h에서 K-601 742.9 kW(정격 700 kW). 1,000 kPa에서는 10 t/h부터 정격 초과라 800 kPa 유지 권고 |
| 10 | `saf_hp_lp_flash_stabilization_dyn.hsc` | SAF(HEFA/FT C8–C14) 2단 플래시 공정을 말로 생성해 Dynamics 사본으로 변환하고 밸브·액위 스텝 과도응답까지 끝까지 돌릴 수 있나? | 신규 케이스 + Dynamics 준비 + 300초 동적 모사 (전 단계 PASS) | 정상상태 SAF 액상 회수율 97.0 wt%(77,317.7 kg/h). 300초 Dynamics에서 VLV-100 개도 스텝(30초, 60 %)은 즉시 안정, LIC-V-100 설정값 스텝(150초, 50→55 %)은 오버슈트 없이 V-100 액위 54.0 %까지 매끄럽게 상승 |
| 11 | `guyana_deepwater_fpso_production.hsc` | 공개 자료(Liza Unity급: 원유 220,000 bopd, 가스 400 MMscfd, 수심 약 1,700 m, 12인치 생산 라인 6개)로 심해 FPSO 전체 공정을 말로 만들고, 아이콘 129개짜리 PFD를 정리할 수 있나? | 신규 케이스 1건(사본 수렴) + 흐름도 정리 1회 | 유닛 42개, 물질 스트림 59개, 에너지 스트림 28개로 수렴. 안정화 원유 733.0 t/h(45 °C, 4 bar), 생산수 70.1 t/h. 흐름도 정리가 아이콘 129개를 27열로 옮겨 `_v2.hsc`로 저장했고 HYSYS PID는 그대로. 단, 라이저 고도(+1,700 m)와 TEE-100 분배(4/96)는 풀이에 반영되지 않았음 |

### 케이스별 HYSYS PFD

| # | HYSYS PFD와 플로시트 설명 |
|---|---|
| 1 | <a href="assets/cases/lng_bunkering_demo.png"><img src="assets/cases/lng_bunkering_demo.png" width="460" alt="Aspen HYSYS V11 PFD of lng_bunkering_demo.hsc"></a><br>**LNG 벙커링선: 탱크압과 BOG 계통** (`lng_bunkering_demo.hsc`)<br>유닛은 5개예요: P-100 펌프, VLV-100 밸브, V-100 플래시 드럼, K-100 압축기, E-100 쿨러. BOG 기준값은 101.325 kPa, 25 °C, 100 kgmole/h(2,955.6 kg/h)예요. K-100 토출은 600 kPa, 152.4 °C이고, E-100 출구는 580 kPa, -40 °C예요. 기준 동력은 K-100 188.1 kW, E-100 열부하 338.8 kW예요. |
| 2 | <a href="assets/cases/lng_terminal_pts_bunkering.png"><img src="assets/cases/lng_terminal_pts_bunkering.png" width="860" alt="Aspen HYSYS V11 PFD of lng_terminal_pts_bunkering.hsc"></a><br>**LNG 터미널 PTS 벙커링 2,000 m³/h** (`lng_terminal_pts_bunkering.hsc`)<br>저장탱크 → 인탱크 펌프 P-101 → 부두 배관 입열 E-101 → 선측 매니폴드 → 연료탱크 충전(VLV-101, V-101) → 증기 회수(MIX-101, E-102) → 저장탱크 BOG와 합류(MIX-102) → BOG 압축기 K-101 → 재액화기 구성이에요. 기준(1,500 m³/h)에서 벙커링은 675,000 kg/h(선측 1,506 m³/h), 선측 탱크 121 kPa, 매니폴드 LNG -161.4 °C예요. K-101 흡입은 6,400 kg/h(저장탱크 BOG 4,000 + 선측 증기 2,400), -135.3 °C, 108 kPa → 900 kPa, 452 kW예요. 설비 자료: K-101 정격 8,000 kg/h(흡입 108 kPa 기준), 모터 600 kW. 부두 배관 입열은 평소 약 95 kW인데 처음 30분은 몇 배 클 수 있어요. |
| 3 | <a href="assets/cases/megi_fgss.png"><img src="assets/cases/megi_fgss.png" width="860" alt="Aspen HYSYS V11 PFD of megi_fgss.hsc"></a><br>**ME-GI 연료가스 공급(FGSS)** (`megi_fgss.hsc`)<br>연료탱크 LNG → LP 펌프 P-201 → HP 펌프 P-202(300 bar) → HP 기화기 E-201(글리콜수 가열) → ME-GI, 그리고 연료탱크 BOG → LP BOG 압축기 K-201 → BOG 가열기 E-202 → 발전기관/GCU 구성이에요. 100% MCR 기준 연료는 8,400 kg/h이고 FG to ME-GI는 45.0 °C, 29,700 kPa예요. 설비 사양: P-202 2기(1기 예비) 대당 모터 300 kW, 최소 안정 유량 2,000 kg/h, E-201 정격 1,600 kW, K-201 정격 700 kg/h. |
| 4 | <a href="assets/cases/fpso_teg_dehydration.png"><img src="assets/cases/fpso_teg_dehydration.png" width="300" alt="Aspen HYSYS V11 PFD of fpso_teg_dehydration.hsc"></a><br>**TEG 탈수 흡수탑** (`fpso_teg_dehydration.hsc`)<br>습가스(Gas, 5,000 kPa)가 탑 하부로, 린 TEG(LeanOil)가 상부로 들어가고, 건조 가스(OffGas)와 리치 TEG(RichOil)가 나와요. 설계 케이스에서 처리량은 5,000 kgmole/h(약 100.2 MMSCFD), 입구 가스 30.0 °C, 습가스 수분 1,000 ppmv예요. 린 TEG는 40.0 kgmole/h, 40.0 °C(TEG 0.9223, H2O 0.0777 몰분율)이고, 설계 건조 가스 수분은 65.6 ppmv예요. |
| 5 | <a href="assets/cases/fpso_gas_compression.png"><img src="assets/cases/fpso_gas_compression.png" width="860" alt="Aspen HYSYS V11 PFD of fpso_gas_compression.hsc"></a><br>**FPSO 수반가스 압축** (`fpso_gas_compression.hsc`)<br>1단 분리기 수반가스(900 kPa) → 흡입 스크러버 V-100 → 1단 압축기 K-100 → 중간냉각기 E-100 → V-101 → 2단 압축기 K-101 → 후냉각기 E-101 → V-102 → 수출가스 구성이고, V-101·V-102 응축액은 합쳐서(MIX-101) 감압(VLV-100) 후 흡입 측으로 돌아가는 재순환(RCY-1)이 있어요. 설계 조건은 냉각기 출구 35 °C, 수반가스 3,000 kgmole/h예요. 설비 자료: K-100, K-101 구동기 각 4,500 kW, E-100, E-101 정격 각 9,000 kW. |
| 6 | <a href="assets/cases/fpso_dewpoint_control.png"><img src="assets/cases/fpso_dewpoint_control.png" width="860" alt="Aspen HYSYS V11 PFD of fpso_dewpoint_control.hsc"></a><br>**FPSO 탄화수소 이슬점 제어** (`fpso_dewpoint_control.hsc`)<br>압축된 수반가스(7,000 kPa, 35 °C) → 가스-가스 교환기 냉측(E-300) → 프로판 칠러(E-301, 출구 -15 °C) → 저온 분리기(LTS, V-300). LTS 가스는 온측 교환기(E-302)에서 28 °C로 데워져 판매가스로 나가고, LTS 응축액(NGL)은 VLV-300으로 2,000 kPa까지 감압해 V-301에서 플래시해요. 설계 유량 2,800 kgmole/h에서 E-301 열부하는 1,569.8 kW, 판매가스는 2,176.8 kgmole/h(43.62 MMSCFD), NGL 제품은 14,310 kg/h(25.69 m³/h)예요. 설비 자료: E-301 정격 1,800 kW(하절기 가용 1,400 kW), 냉동 사이클 COP는 -15 °C에서 2.4, -5 °C에서 3.1로 가정, NGL 펌프 설계 20 m³/h. |
| 7 | <a href="assets/cases/fpso_fuel_gas_conditioning.png"><img src="assets/cases/fpso_fuel_gas_conditioning.png" width="860" alt="Aspen HYSYS V11 PFD of fpso_fuel_gas_conditioning.hsc"></a><br>**예열기 우회 시 연료가스 조절** (`fpso_fuel_gas_conditioning.hsc`)<br>노점 조절 전 고압 가스(7,000 kPa, 35 °C, 1,100 kgmole/h)를 온수 예열기 E-400(출구 70 °C) → 압력조절밸브 PCV-400(2,800 kPa) → 연료가스 KO 드럼 V-400 → 전기 과열기 E-401(출구 60 °C) → 가스터빈 3기로 보내요. 현재 PCV-400 출구는 47.8 °C(기상분율 1.0), V-400 액량 0 kg/h, E-401 열부하 196.0 kW예요. 설비 자료: E-401 정격 450 kW(출구 최대 90 °C), V-400 액 처리 용량 300 kg/h, 터빈 연료 요구량 합계 약 1,100 kgmole/h(900~1,200). |
| 8 | <a href="assets/cases/ccs_co2_compression.png"><img src="assets/cases/ccs_co2_compression.png" width="860" alt="Aspen HYSYS V11 PFD of ccs_co2_compression.hsc"></a><br>**겨울철 CCS CO2 압축** (`ccs_co2_compression.hsc`)<br>포집 CO2(150 kPa, 40 °C, 125 t/h, CO2 95.5 %에 N2·메탄·에탄 불순물)를 K-501~K-504로 4단 압축하고, 단마다 해수 냉각기(E-501~E-504)와 KO 드럼(V-501~V-503)을 거쳐 15,000 kPa 밀도상(dense phase)으로 보내요. 설계 조건은 E-503 출구 30 °C이고, 4단 흡입은 4,720 kPa, 30.0 °C예요. 설비 조건: 각 단 흡입 가스는 이슬점보다 10 °C 이상 과열, V-503은 액체 CO2 처리 설계 없음, K-504 전동기 3,000 kW, 4단 합계 전력 한계 14,000 kW. |
| 9 | <a href="assets/cases/fsru_regas_recondenser.png"><img src="assets/cases/fsru_regas_recondenser.png" width="860" alt="Aspen HYSYS V11 PFD of fsru_regas_recondenser.hsc"></a><br>**FSRU 재기화: 야간 저송출과 STS** (`fsru_regas_recondenser.hsc`)<br>화물창 LNG 400 t/h(120 kPa, -161.2 °C) → 부스터 펌프 P-601 → 800 kPa. 화물창 BOG 9 t/h(120 kPa, -130 °C, N₂ 14 mol%) → 압축기 K-601 → 800 kPa. 둘을 재응축기(MIX-601 + V-601)에서 섞은 뒤 고압 펌프 P-602로 9,500 kPa, 해수 기화기 E-601에서 5 °C로 송출해요. 기준값: 송출 409 t/h, 벤트 0 kg/h, P-601 238.4 kW, P-602 2,956.1 kW, K-601 557.2 kW, E-601 75,946.5 kW. 설비 정격: P-601 400 kW, P-602 3,500 kW, K-601 700 kW, E-601 90 MW. |
| 10 | <a href="assets/cases/saf_hp_lp_flash_dynamics.png"><img src="assets/cases/saf_hp_lp_flash_dynamics.png" width="860" alt="saf_hp_lp_flash_stabilization_dyn.hsc 300초 Aspen HYSYS Dynamics 과도응답 플롯"></a><br>**SAF 2단 플래시 안정화 (정상상태 + 300초 Dynamics)** (`saf_hp_lp_flash_stabilization_dyn.hsc`)<br>v0.10.54에서 자연어로 생성한 Peng-Robinson 기반 SAF 수소처리 유출물(`SAF_Feed`, 50 °C, 4,500 kPa, 1,000 kgmol/h, 79,724.8 kg/h; H2/C1/C3/C6 + C8–C14 파라핀) 공정이에요. 입구 밸브 `VLV-100`(4,000 kPa) → 고압 분리기 `V-100`(`H2_Recycle_Gas` 1,918.2 kg/h + `HP_SAF_Liquid` 77,806.6 kg/h) → 감압 밸브 `VLV-101`(450 kPa) → 저압 안정화 드럼 `V-101`(`LP_Fuel_Gas` 489.0 kg/h + `LP_SAF_Liquid`) → 제품 밸브 `VLV-102`(200 kPa, `SAF_Product` 77,317.7 kg/h, 질량 회수율 97.0 wt%)로 구성돼요. `dynamics_ready=true`와 `dynamics_prepare`로 상부 가스 밸브 2기(`V-100-H2_Recycle_Gas-V`, `V-101-LP_Fuel_Gas-V`)와 자동 액위 제어기 2기(`LIC-V-100`, `LIC-V-101`)를 구성한 뒤 Aspen HYSYS Dynamics에서 300초 과도응답 시뮬레이션을 실행했어요. |
| 11 | <a href="assets/cases/guyana_fpso_production.png"><img src="assets/cases/guyana_fpso_production.png" width="860" alt="Aspen HYSYS V11 PFD of guyana_deepwater_fpso_production_v2.hsc after the flowsheet tidy: six subsea lines on the left, separation, gas compression and injection to the right"></a><br>**심해 FPSO 생산 설비, 흐름도 정리 후** (`guyana_deepwater_fpso_production.hsc`)<br>왼쪽부터 생산 라인 6개(해저 플로우라인 FL-* → 라이저 RS-*, 각 2,600 kmol/h, 160 bar, 85 °C) → 생산 헤더 MIX-100 → 입구 초크 VLV-100(21 bar) → 3상 분리기 V-100/V-101/V-102(21, 6, 1.8 bar, 사이에 가열기 E-100 80 °C, E-101 90 °C) → 원유 냉각기 E-102(45 °C) → 수출 펌프 P-100이에요. 가스는 K-100(6.2 bar) → K-101(21 bar) → K-102(70 bar, 9,917 kW)로 압축하고 단마다 40 °C 냉각과 스크러버를 거쳐, TEE-100에서 연료가스와 가스 주입(K-103 180 bar → K-104 350 bar)으로 나눠요. 아래 줄은 해수 주입 펌프 P-101/P-102(310 bar)예요. 그림은 '흐름도 아이콘 정리'로 아이콘 129개를 27열에 다시 놓은 `_v2.hsc`를 HYSYS V11에서 캡처했어요. 유닛, 연결, 값은 바뀌지 않았어요. 다만 라이저 고도 +1,700 m가 풀이에 들어가지 않아 RS-N1 압력강하가 1.1 bar뿐이고, TEE-100은 50/50으로 나뉘었고, 해수 유량은 100 kmol/h로 들어갔어요. 자세한 내용은 아래 11번 상세에 있어요. TEG 탈수(X-100)는 수렴을 위해 뺐어요. |

### 사례 상세

<details>
<summary><b>1. LNG 벙커링선: 탱크압과 BOG 계통</b> · 수급선 탱크압이 오르면 BOG 압축기 동력과 쿨러 열부하는 어떻게 바뀌나?</summary>

`lng_bunkering_demo.hsc`

**상황.** 7,500 m³급 LNG 벙커링선 기본설계 중인 엔지니어가 오후 선주 기술회의를 앞두고 있어요. 선주는 "수급선 탱크 운전압이 가정보다 높아질 수 있으니, BOG 압축기 동력과 후단 쿨러 열부하가 얼마나 늘고 현 사양으로 버티는지 근거를 달라"고 할 예정이에요. 변경안 시험, 압력 스윕, 스트림 표, 한 장짜리 메모를 요청했고, 적용 요청은 내지 말라고 했어요.

**에이전트가 한 일.** HYSYS Companion 도구를 44번 호출했어요(거절된 호출 포함): 상태·구성 읽기(`status`, `case_overview`, `problems`, `case_item` 3회, `studies_catalog`), 변경안 작성·시험(`change_request_create`, `change_request_trial` 각 1회), 스터디(`study_from_words` 2회, `study_create_and_start` 3회, `study_get` 27회), 내보내기(`export_streams` 2회, `export_study` 1회). `change_request_trial`은 값만 바꾼 미리보기라 사본을 풀지 않아서, 숫자는 사본 스터디에서 얻었어요.
- 스터디 1: BOG 압력 101.325~401.325 kPa를 5단계로 스윕, 기준 런 포함 6회, 6회 모두 수렴.
- 스터디 2: BOG 200 kPa 변경안 검증(매트릭스), 1회, 수렴. 200 kPa는 선주가 준 값이 아니라 에이전트가 정한 시험값이에요.
- 내보낸 파일: 스트림 표(xlsx), 스터디 결과(xlsx).
- 열린 케이스는 바뀌지 않았고 적용 요청도 없었어요.

**결과.** 가정: 압축기 흡입압 = 수급선 탱크 증기 귀환압, 배관 손실 무시, BOG 유량·온도와 토출압 600 kPa 고정.

| BOG 압력 (kPa) | K-100 동력 (kW) | E-100 열부하 (kW) | K-100 토출온도 (°C) | BOG 유량 (kg/h) |
|---|---|---|---|---|
| 101.3 (기준) | 188.1 | 338.8 | 152.4 | 2,955.6 |
| 176.3 | 123.3 (-34.5 %) | 273.2 (-19.4 %) | 112.0 | 2,955.6 |
| 200.0 (변경안) | 109.3 (-41.9 %) | 258.9 (-23.6 %) | 102.8 | 2,955.6 |
| 251.3 | 84.7 (-55.0 %) | 233.8 (-31.0 %) | 86.4 | 2,955.6 |
| 326.3 | 57.8 (-69.3 %) | 206.0 (-39.2 %) | 67.8 | 2,955.6 |
| 401.3 | 37.4 (-80.1 %) | 184.7 (-45.5 %) | 53.2 | 2,955.6 |

**해석.** 이 모델에서는 흡입압이 오르면 압축비가 줄어서 동력과 쿨러 열부하가 함께 줄어요. 200 kPa에서 동력은 78.8 kW, 열부하는 79.9 kW 줄어서, 줄어든 압축열이 그대로 쿨러 부하에서 빠지는 구조예요. BOG 유량이 같다면 탱크압 상승은 K-100과 E-100의 설계 지배 조건이 되지 않아요. 하지만 BOG 유량이 입력 고정값이고, 공급 조성이 임시값(C1/C2/C3/N2 각 25 mol%)이며, Terminal_LNG가 액체가 아니라 기체로 들어가 있어서(펌프 동력 809.9 kW, 출구 458 °C) 이 결과만으로 "현 사양으로 충분하다"고 말하기는 어려워요. 선주의 탱크압 범위와 귀환 유량, 실제 조성, K-100 정격과 효율을 받아서 다시 계산해야 해요.

</details>

<details>
<summary><b>2. LNG 터미널 PTS 벙커링 2,000 m³/h</b> · 벙커링 속도를 1,500에서 2,000 m³/h로 올려도 BOG 압축기 K-101이 버티나?</summary>

`lng_terminal_pts_bunkering.hsc`

**상황.** LNG 인수기지 공정기술팀 엔지니어가 다음 달 첫 파이프-투-쉽(PTS) 벙커링을 준비하고 있어요. 대상은 15,000 TEU급 LNG 추진 컨테이너선(연료탱크 12,000 m³)이에요. 선사는 체류 시간을 줄이려고 속도를 1,500 → 2,000 m³/h로 올리고 싶고, 연료탱크 압력이 50 kPag(약 151 kPa)에 닿으면 벙커링을 멈춰요. 엔지니어는 K-101 부하와 선측 증기 발생을 숫자로 보고, 속도·탱크 압력·부두 배관 입열 중 중요한 변수를 스터디로 골라 달라고 했어요.

**에이전트가 한 일.** 도구를 29번 호출했어요(거절된 호출 포함): 읽기(`status` 2회, `case_overview`, `problems`, `case_item` 3회, `studies_catalog`), 변경안(`change_request_create`, `change_request_trial` 각 1회), 스터디(`study_from_words` 2회, `study_create_and_start` 4회, `study_get` 8회, `study_cancel` 1회), 내보내기(`export_streams` 2회, `export_study` 2회). 변경안은 벙커링 유량과 선측 밀림 증기를 4/3배로 함께 키웠고, `change_request_trial`은 미리보기만 돌려줘서 숫자는 스터디에서 얻었어요.
- 스터디 4건을 시작했어요. 첫 건(감시 항목을 읽지 못해 2회 실패)과 둘째 건(취소 후 다시 만듦)은 버렸어요.
- 결과 스터디 A: 벙커링 속도 × 부두 배관 입열 × 선측 탱크 압력 매트릭스, 기준 포함 14회 중 11회 수렴. 탱크 압력(141, 151 kPa)을 바꾼 3회는 쓰기 오류로 실패했어요.
- 결과 스터디 B: 플래시 시작점 확인(속도 × 입열), 5회 모두 수렴.
- 내보낸 파일: 기준 스트림 표(xlsx), 스터디 결과 2건(xlsx).
- 열린 케이스는 바뀌지 않았고 적용 요청도 없었어요.

**결과.** 선측 밀림 증기는 벙커링 속도에 비례하도록 반영했어요.

| 경우 | 부두 배관 입열 | 선측 플래시 (kg/h) | K-101 흡입 (kg/h) | K-101 동력 (kW) | 정격 대비 (유량 / 동력) |
|---|---|---|---|---|---|
| 1,500 m³/h (기준) | 95 kW | 0 | 6,400 | 452 | 80 % / 75 % |
| 1,750 m³/h | 95 kW | 0 | 6,800 | 482 | 85 % / 80 % |
| 2,000 m³/h (요청안) | 95 kW | 0 | 7,200 | 511 | 90 % / 85 % |
| 2,000 m³/h | 285~665 kW (3~7배) | 0 | 7,200 | 511 | 90 % / 85 % |
| 2,000 m³/h | 950 kW (10배) | 1,343 | 8,543 | 586 | 107 % / 98 % |
| 1,500 m³/h | 665 kW (7배) | 704 | 7,104 | 491 | 89 % / 82 % |
| 1,500 m³/h | 950 kW (10배) | 2,525 | 8,925 | 592 | 112 % / 99 % |
| 1,000 m³/h | 475 kW (5배) | 671 | 6,271 | 430 | 78 % / 72 % |

**해석.** 정상 냉각 상태(입열 95 kW)에서는 2,000 m³/h도 K-101 정격 안이에요(유량 90 %, 동력 85 %, 여유 800 kg/h). 입열이 평소의 약 7배(665 kW)여도 2,000 m³/h는 플래시 0이었지만, 10배(950 kW)에서는 1,500·2,000 m³/h 모두 정격 유량 8,000 kg/h를 넘었어요. 같은 입열이면 저속일수록 kg당 가열이 커져 플래시가 먼저 생기므로, 첫 30분의 실제 입열이 판단의 핵심이에요. 메모는 매니폴드 LNG -160.7 °C 이하, K-101 흡입 7,600 kg/h 이하를 조건으로 한 2,000 m³/h 조건부 수용과 1,000 → 1,500 m³/h 단계 램프업을 제안했어요. 한계도 있어요. 탱크 압력을 121 kPa로 고정해서 압력 상승 속도는 계산 범위 밖이고, K-101 효율값이 읽히지 않아 511 kW를 모터 600 kW와 비교하려면 기계·모터 손실을 더해야 해요.

</details>

<details>
<summary><b>3. ME-GI 연료가스 공급(FGSS)</b> · ME-GI 연료가스 온도를 45 °C에서 55 °C로 올려도 HP 기화기와 HP 펌프가 부하별로 정격 안에 드나?</summary>

`megi_fgss.hsc`

**상황.** ME-GI 주기관을 단 15,000 TEU급 LNG 추진 컨테이너선의 FGSS를 맡은 엔지니어예요. 엔진메이커는 ME-GI 입구 연료가스 온도를 45 → 55 °C로 올려 달라고 하고, 선주는 저부하(25~50% MCR) 장시간 운전에서도 HP 펌프와 기화기가 정격 안에서 도는지 근거를 요구해요. 55 °C 변경안 시험, 부하 25·50·75·100% MCR 스터디, 버전 기록 확인, 스트림 표와 HTML 보고서를 요청했어요.

**에이전트가 한 일.** 도구를 28번 호출했어요(거절된 호출 포함): 읽기(`status`, `case_overview`, `problems`, `versions_list` 2회, `case_item` 3회, `studies_catalog`), 변경안(`change_request_create`, `change_request_trial` 각 1회), 스터디(`study_from_words` 2회, `study_create_and_start` 4회, `study_get` 6회), 내보내기(`export_streams` 2회, `export_report` 2회, `export_study` 1회).
- 스터디 1: 연료 유량을 MCR에 비례해 25·50·75·100%로 바꾼 스윕(45 °C), 기준 포함 5회, 5회 모두 수렴.
- 스터디 2: 55 °C를 찾으려고 E-201 열부하를 바꿔 본 탐색, 6회 중 1회 수렴, 5회는 쓰기 오류로 실패.
- 55 °C 변경안은 `change_request_trial`이 미리보기만 돌려줬고, 스터디에서는 ME-GI 입구 온도를 바꿀 수 없다는 이유로 거절됐어요. 그래서 55 °C 열부하는 계산하지 못했어요.
- 내보낸 파일: 스트림 표(xlsx), 케이스 보고서(html), 부하 스터디 결과(xlsx). 도구 문제 9건은 메모에 그대로 적었어요.
- 열린 케이스는 바뀌지 않았고 적용 요청도 없었어요.

**결과.** 45 °C 기준, 연료 유량을 MCR에 비례해 바꾼 사본 스터디예요.

| 부하 | 연료 유량 (kg/h) | P-202 동력 (kW) (모터 300 kW 대비) | E-201 열부하 (kW) (정격 1,600 kW 대비) | 최소 유량 2,000 kg/h 대비 |
|---|---|---|---|---|
| 25% MCR | 2,100 | 55.14 (18.4 %) | 359.35 (22.5 %) | +100 kg/h (5 %) |
| 50% MCR | 4,200 | 110.29 (36.8 %) | 718.70 (44.9 %) | 2.1배 |
| 75% MCR | 6,300 | 165.43 (55.1 %) | 1,078.05 (67.4 %) | 3.15배 |
| 100% MCR | 8,400 | 220.58 (73.5 %) | 1,437.39 (89.8 %) | 4.2배 |
| 100% MCR, 55 °C | 8,400 | 계산 못함 | 계산 못함 (판단 보류) | - |

**해석.** 45 °C에서는 전 부하에서 P-202가 모터 300 kW 안에 있고, 동력과 열부하는 유량에 정비례해요. 문제는 E-201이에요. 100% MCR에서 이미 정격의 89.8 %를 쓰고 있어서, 55 °C로 올렸을 때 남은 162.6 kW(10.2 %) 안에 들어오는지가 핵심인데 이번에는 계산하지 못했어요. 25% MCR의 연료 유량 2,100 kg/h는 P-202 최소 안정 유량보다 100 kg/h(5 %)만 많아서, 그 아래로 내려가는 구간(비례 기준 약 23.8% MCR 이하)에는 최소 유량 재순환이나 운전 방안이 필요해요. 55 °C를 HYSYS에서 직접 풀어 확인하고, 100% MCR에서 1,600 kW를 넘으면 기화기 정격이나 글리콜수 조건을 검토하라는 것이 메모의 다음 단계예요. P-202 효율을 70 %로 고정했고 K-201 효율값이 읽히지 않았다는 한계도 있어요.

</details>

<details>
<summary><b>4. TEG 탈수 흡수탑</b> · 입구 가스가 뜨겁고 TEG 순환량을 줄이면 건조 가스 수분 84 ppmv 기준을 지키나?</summary>

`fpso_teg_dehydration.hsc`

**상황.** FPSO 상부 공정설계 엔지니어가 TEG 탈수 접촉탑(T-100)을 검토해요. 해수 냉각기 오염으로 입구 가스가 30 °C에서 38~40 °C까지 오르는 날이 있고, 운영팀은 재생기 연료가스를 줄이려고 TEG 순환량을 20~30 % 줄이자고 해요. 설계 기준은 건조 가스 수분 84 ppmv(약 4 lb/MMSCF) 이하이고, 이번에는 접촉탑만 봐요(재생기는 범위 밖).

**에이전트가 한 일.** 도구를 23번 호출했어요(거절된 호출 포함): 읽기(`status`, `case_overview`, `case_item` 2회, `problems`, `studies_catalog`), 동적 해석 준비 상태 확인(`dynamics_readiness` 1회, 확인만 하고 실행은 하지 않음), 변경안(`change_request_create` 2회, `change_request_trial` 1회), 스터디(`study_from_words` 2회, `study_create_and_start` 2회, `study_get` 5회), 내보내기(`export_streams` 2회, `export_study` 2회). `change_request_trial`은 미리보기만 돌려줘서 25 % 감소안의 수분 값은 스터디로 구했어요.
- 시험 스터디: 감시 항목 확인용 2회, 2회 모두 수렴.
- 본 스터디: 입구 가스 온도 30·35·38·40 °C × 린 TEG 28·30·32·36·40 kgmole/h(설계의 70~100 %) 매트릭스, 기준 포함 21회, 21회 모두 수렴.
- 동적 해석 준비 상태: 도구 판정은 "준비 불가"예요(탑 설비를 아직 지원하지 않음).
- 내보낸 파일: 스트림 표(xlsx), 스터디 결과(xlsx, csv).
- 열린 케이스는 바뀌지 않았고 적용 요청도 없었어요.

**결과.** 건조 가스(OffGas) 수분, ppmv(= H2O 몰분율 x 10^6). 별표(*)는 기준 84 ppmv를 넘은 값이에요.

| 입구 가스 온도 | 28 kgmole/h (70 %) | 30 (75 %) | 32 (80 %) | 36 (90 %) | 40 (100 %, 설계) |
|---|---|---|---|---|---|
| 30 °C | 65.1 | 65.2 | 65.2 | 65.4 | 65.6 |
| 35 °C | 86.1* | 86.2* | 86.2* | 86.3* | 86.4* |
| 38 °C | 101.4* | 101.4* | 101.4* | 101.4* | 101.5* |
| 40 °C | 112.8* | 112.8* | 112.8* | 112.8* | 112.7* |

TEG 25 % 감소안(40 → 30 kgmole/h, 입구 30 °C): 건조 가스 수분 65.6 → 65.2 ppmv, 리치 TEG 유량 46.06 → 35.72 kgmole/h.

**해석.** 수분 기준을 좌우하는 변수는 TEG 순환량이 아니라 입구 가스 온도예요. 30 °C에서는 모든 순환량이 기준 이내이고, 35 °C부터는 모든 순환량이 기준을 넘어요. 경계는 30~35 °C 사이에 있어요. 같은 온도에서 순환량 70~100 % 사이의 차이는 0.5 ppmv 이내라서, 25 % 감소는 입구 30 °C에서만 모델상 기준을 지키고, 38~40 °C인 날에는 순환량을 되돌려도 해결되지 않아요. 메모는 입구 온도를 30 °C 부근으로 유지하는 일을 우선하고, 순환량 감소는 입구 30 °C에서만 단계적으로 시험하라고 권고했어요. 한계도 분명해요. 모든 계산이 습가스 수분을 1,000 ppmv로 고정했고(실제로는 온도가 오르면 포화 수분이 늘어요), 도구가 T-100의 단수와 사양을 읽지 못했어요.

</details>

<details>
<summary><b>5. FPSO 수반가스 압축</b> · 수반가스량이 늘면 압축기 구동기와 냉각기 한계 안에서 돌 수 있나?</summary>

`fpso_gas_compression.hsc`

**상황.** FPSO 상부 공정 엔지니어가 수반가스 압축 계통을 검토해요. 우기에 해수 온도가 올라 냉각기 출구가 설계 35 °C를 못 지키고 40~45 °C까지 올라가고, 가스가 무거워져 압축기 부하가 커졌다는 의심도 있어요. 냉각기 출구 40 °C 변경안과, 냉각기 출구 30~45 °C × 수반가스 유량 80~110 % 스터디를 요청했어요.

**에이전트가 한 일.** 도구를 23번 호출했어요(거절된 호출 포함): 읽기(`status`, `case_overview`, `problems`, `studies_catalog`), 변경안(`change_request_create`, `change_request_trial` 각 1회), 스터디(`study_from_words` 3회, `study_create_and_start` 3회, `study_get` 6회), 내보내기(`export_streams` 2회, `export_report` 2회, `export_study` 1회).
- 스터디 1: 수반가스 유량 2,400~3,300 kgmole/h(설계의 80~110 %), 냉각기 출구 35 °C 고정, 기준 포함 8회, 8회 모두 수렴.
- 스터디 2: 냉각기 열부하를 직접 넣어 보는 탐색, 1회, 쓰기 오류로 실패.
- 냉각기 출구 온도는 변경안 도구는 받아들였지만 스터디에서는 바꿀 수 없다고 거절돼서, 40 °C 변경안과 30~45 °C 축은 계산하지 못했어요. `change_request_trial`도 미리보기만 돌려줬어요.
- 내보낸 파일: 스트림 표(xlsx), 유량 스터디 결과(xlsx), 케이스 보고서(html). 도구 문제 8건은 메모에 적었어요.
- 열린 케이스는 바뀌지 않았고 적용 요청도 없었어요.

**결과.** 냉각기 출구 35 °C 고정, 사본 스터디예요. 괄호는 구동기 4,500 kW, 냉각기 정격 9,000 kW 대비 비율이에요. 굵게 표시한 값이 한계를 넘은 값이에요.

| 수반가스 (kgmole/h, 설계 대비) | K-100 (kW) | K-101 (kW) | E-101 (kW) | 수출가스 (kg/h) | 재순환 (kg/h) |
|---|---|---|---|---|---|
| 2,400 (80 %) | 3,322 (73.8 %) | 2,950 (65.6 %) | 6,646 (73.8 %) | 57,709 | 32,749 |
| 2,550 (85 %) | 3,530 (78.4 %) | 3,135 (69.7 %) | 7,062 (78.5 %) | 61,322 | 34,786 |
| 2,700 (90 %) | 3,737 (83.0 %) | 3,319 (73.7 %) | 7,476 (83.1 %) | 64,917 | 36,853 |
| 2,850 (95 %) | 3,944 (87.6 %) | 3,502 (77.8 %) | 7,889 (87.7 %) | 68,509 | 38,923 |
| 3,000 (100 %) | 4,153 (92.3 %) | 3,689 (82.0 %) | 8,311 (92.3 %) | 72,159 | 40,904 |
| 3,150 (105 %) | 4,362 (96.9 %) | 3,875 (86.1 %) | 8,731 (97.0 %) | 75,802 | 42,890 |
| 3,300 (110 %) | **4,569 (101.5 %)** | 4,059 (90.2 %) | **9,144 (101.6 %)** | 79,392 | 44,961 |

**해석.** 냉각 조건이 설계(35 °C)일 때는 설계의 105 %까지 두 구동기와 두 냉각기가 모두 한계 안이고, 110 %에서는 K-100과 E-101이 함께 한계를 넘어요. 보간하면 두 한계 모두 설계의 약 108 %(약 3,250 kgmole/h) 근처에서 걸려요(참고용 보간값). 설계 조건에서도 K-100과 E-101의 여유가 약 8 %뿐이라, 우기에 냉각기 출구가 40~45 °C로 오르면 설계 유량에서도 한계에 닿을 수 있어요. 메모는 고온기 처리량을 당분간 설계의 105 % 이하로 운영하고, 재순환이 K-100 부하의 약 3분의 1을 차지하므로 V-102 고압 응축액을 1단 흡입으로 돌리지 않고 별도 처리하는 방안을 사본에서 검토하라고 권고했어요. 가장 큰 한계는 냉각기 출구 온도를 바꾸는 계산을 못 해서 우기 조건의 운전 가능 범위를 정할 수 없다는 점이고, 압축기 효율과 최근 가스 분석값도 필요해요.

</details>

<details>
<summary><b>6. FPSO 탄화수소 이슬점 제어</b> · 하절기 칠러 가용 열부하 1,400 kW 안에서 칠러 출구 온도를 어디까지 올려야 하나?</summary>

`fpso_dewpoint_control.hsc`

**상황.** FPSO 가스 처리 엔지니어가 수출가스 탄화수소 노점 조절(HCDP) 계통을 검토해요. 판매가스 계약은 수송 압력에서 탄화수소 노점 0 °C 이하예요. 칠러 출구 온도가 낮을수록 노점은 안전하지만 프로판 냉동 압축기 동력이 늘어요. 하절기에는 칠러 가용 열부하가 1,400 kW로 제한되고, 수반가스 유량이 설계(2,800 kgmole/h)보다 10 % 늘 수 있다는 예측이 있어요. 칠러 출구를 -10 °C로 올리는 변경안과, 칠러 출구 -20~-5 °C × 유량 90~110 % 스터디를 요청했어요.

**에이전트가 한 일.** 도구를 29번 호출했어요(거절된 호출 포함): 읽기(`status` 2회, `case_overview`, `problems`, `case_item`, `studies_catalog`), 변경안(`change_request_create`, `change_request_trial` 각 1회), 스터디(`study_from_words` 2회, `study_create_and_start` 2회, `study_get` 10회), 내보내기(`export_streams` 3회, `export_report` 2회, `export_study` 2회). `change_request_trial`은 미리보기만 돌려줘서(`solved: false`) 도구 안내대로 변경안을 스터디로 돌렸어요.
- 스터디 1: -10 °C 변경안 시험, 기준 포함 2회, 2회 모두 수렴.
- 스터디 2: 칠러 출구 -20, -17.5, -15, -12.5, -10, -7.5, -5 °C × 수반가스 2,520~3,080 kgmole/h(설계의 90~110 %) 매트릭스, 기준 포함 36회, 36회 모두 수렴.
- 내보낸 파일: 스트림 표(xlsx), 두 스터디 결과(xlsx), 케이스 보고서(html).
- 열린 케이스는 바뀌지 않았고 적용 요청도 없었어요.

**결과.** 설계 유량에서 칠러 출구 -15 → -10 °C 변경안이에요. -10 °C의 COP는 자료에 없어서 2.4와 3.1을 양끝으로 둔 범위로 적었어요.

| 항목 | -15 °C (현재) | -10 °C (변경안) | 변화 |
|---|---|---|---|
| E-301 칠러 열부하 | 1,569.8 kW | 1,169.8 kW | -400.0 kW (-25.5 %) |
| 압축기 동력 (COP 환산) | 654 kW (COP 2.4) | 377~487 kW (COP 3.1~2.4) | 감소 |
| E-302 온측 열부하 | 1,545.8 kW | 1,450.9 kW | -94.9 kW |
| 판매가스 유량 | 2,176.8 kgmole/h (43.62 MMSCFD) | 2,286.5 kgmole/h (45.82 MMSCFD) | +109.7 kgmole/h (+5.0 %) |
| 판매가스 nC4 몰분율 | 0.0095 | 0.0114 | 무거워짐 |
| LTS 응축액 | 623.2 kgmole/h | 513.5 kgmole/h | -109.7 kgmole/h |
| NGL 제품 | 14,310 kg/h (25.69 m³/h) | 12,240 kg/h (22.04 m³/h) | -2,070 kg/h (-14.5 %) |
| NGL 제품 온도 | -40.9 °C | -34.9 °C | +6.0 °C |

스터디(모델 E-301 기준)에서 하절기 1,400 kW를 지키는 가장 낮은 칠러 출구 온도는 설계 유량(100 %)에서 약 -12.9 °C(격자점 사이 선형 보간)예요.

**해석.** 케이스 값 그대로 보면 -15 °C 설정은 하절기에 설계 유량을 처리할 수 없고(유량 90 %에서도 1,413 kW), -10 °C는 110 % 유량(1,287 kW)까지 한계 안이에요. 그런데 가스-가스 교환기 열수지가 맞지 않아요. 냉측 E-300은 1,833.2 kW를 빼는데 온측 E-302는 1,545.8 kW만 받아서 287.4 kW가 어긋나요. 메모는 E-300 + E-301 - E-302로 보정하면 설계 유량에서 -10 °C도 1,552 kW로 하절기 한계를 넘고, 하절기 한계를 지키려면 약 -7 °C까지 올려야 한다고 계산했어요. 두 판단의 차이가 커서, 교환기를 한 장치로 묶어 다시 푸는 것이 먼저예요. 노점은 이 케이스로 직접 확인할 수 없어요. 노점·상평형도 결과가 없고, 원료 조성이 부탄에서 끝나며(C5+ 없음), 계약 수송 압력 값도 주어지지 않았어요. 칠러 온도를 올리면 판매가스가 무거워지고 노점 여유가 줄어요. 노점 확인에는 확장 GC 분석, 수송 압력, 크리콘덴썸 계산, HCDP 분석기 실측값이 필요해요.

</details>

<details>
<summary><b>7. 예열기 우회 시 연료가스 조절</b> · 예열기 E-400을 우회해 예열 없이 가스터빈 연료가스를 공급할 수 있나?</summary>

`fpso_fuel_gas_conditioning.hsc`

**상황.** FPSO 유틸리티·발전 계통 엔지니어가 온수 계통 정비 때문에 연료가스 예열기(E-400)를 며칠 우회해야 해요. 가스터빈 제작사는 연료가스가 탄화수소 노점보다 28 °C 이상 과열돼야 하고 연료 노즐 앞에 액체가 생기면 안 된다고 요구해요. 정비 기간에는 겨울 해수 때문에 원료가스 온도가 25 °C까지 내려갈 수 있어요. 예열 없음 변경안, 원료가스 온도 25~35 °C × 연료 900~1,200 kgmole/h 스터디, 필요한 과열기 출구 온도를 요청했어요.

**에이전트가 한 일.** 도구를 50번 호출했어요(거절된 호출 포함): 읽기(`status`, `case_overview`, `problems`, `studies_catalog`, `case_item`), 변경안(`change_request_create`, `change_request_trial` 각 1회), 스터디(`study_create_and_start` 3회, `study_get` 33회), 내보내기(`export_streams` 2회, `export_report` 2회, `export_study` 3회). `change_request_trial`은 미리보기만 돌려줘서(`solved: false`) 수치는 스터디로 구했어요.
- 스터디 1: 예열 없음 변경 확인(E-400 출구 35 °C), 기준 포함 2회, 2회 모두 수렴.
- 스터디 2: 예열 없음, E-401 출구 60 °C에서 원료가스 25·28·31·35 °C × 연료 900·1,000·1,100·1,200 kgmole/h, 16회, 16회 모두 수렴.
- 스터디 3: E-401 출구를 노점(KO 드럼 가스 온도)에 28 °C를 더해 올림한 값으로 두고 다시 계산, 12회, 12회 모두 수렴.
- 내보낸 파일: 스트림 표(xlsx), 스터디 결과 3건(xlsx), 케이스 보고서(html).
- 열린 케이스는 바뀌지 않았고 적용 요청도 없었어요. 변경 요청(cr-bf2700aa)은 시험만 한 상태로 남아 있어요.

**결과.** 예열 없음 시험(E-400 출구 = 35 °C, 1,100 kgmole/h, E-401 출구 60 °C 유지)이에요.

| 항목 | 현재 (예열 70 °C) | 예열 없음 (35 °C) | 한계 |
|---|---|---|---|
| PCV-400 출구 온도 | 47.8 °C | 8.5 °C (기상분율 0.986) | - |
| V-400 액량 | 0 kg/h | 688 kg/h (15.2 kgmole/h) | 300 kg/h |
| 가스터빈행 가스량 | 1,100 kgmole/h | 1,084.8 kgmole/h | - |
| E-401 열부하 | 196.0 kW | 791.8 kW | 450 kW |
| E-400 열부하 | 679.4 kW | 5.9 kW | - |

운전 범위 스터디(16개 조합)에서 KO 드럼 액량은 최소 563 kg/h(원료가스 35 °C, 900 kgmole/h)에서 최대 2,330 kg/h(25 °C, 1,200 kgmole/h)였고, 60 °C 출구 기준 E-401 열부하는 648~905 kW로 모든 조합이 정격 450 kW를 넘었어요. 출구를 노점 + 28 °C(31~37 °C)로 낮추면 E-401 열부하는 1,100 kgmole/h 이하에서 최대 438.3 kW로 정격 안에 들어요.

**해석.** KO 드럼이 결정 요인이에요. 검토한 원료가스 온도 25~35 °C와 연료 900~1,200 kgmole/h의 모든 조합에서 액량이 처리 용량 300 kg/h를 넘어 고액위 트립 위험이 있어서, 예열 없이 운전할 수 있는 범위를 이 스터디 안에서 찾지 못했어요. 과열기는 설정을 노점 + 28 °C로 낮추면 1,100 kgmole/h 이하에서 정격 안이지만, 그래도 KO 드럼 액 처리 대책이 따로 있어야 해요. 그래서 메모는 E-400 단순 우회는 권하지 않고, 정비 기간에 쓸 대체 열원(임시 가열 등)을 먼저 검토하라고 했어요. 한계도 있어요. 도구가 노점 물성을 주지 않아 KO 가스 온도로 노점을 대신했고, 모델 조성에 C5+와 물이 없으며, 우회를 E-400 출구 35 °C로 모델링해서 50 kPa 압력강하가 남아요.

</details>

<details>
<summary><b>8. 겨울철 CCS CO2 압축</b> · 겨울에 E-503 출구가 20 °C까지 내려가도 액체 CO2 없이 압축기 한계 안에서 운전되나?</summary>

`ccs_co2_compression.hsc`

**상황.** CCS 프로젝트 공정 엔지니어가 포집 CO2를 해저 저장소 파이프라인으로 보내는 4단 압축 계통의 겨울 운전을 검토해요. 겨울 해수가 8 °C까지 내려가면 온도 제어 밸브가 놓칠 때 E-503 출구가 15~20 °C까지 떨어질 수 있어요. 4단 흡입(약 4,700 kPa)은 CO2 임계점 근처라 너무 차가우면 V-503에 액체 CO2가 생겨 K-504 흡입에 액이 들어갈 수 있어요. E-503 출구를 20 °C로 낮춘 변경안과, E-503 출구 15~35 °C × CO2 100~140 t/h 스터디를 요청했어요.

**에이전트가 한 일.** 도구를 59번 호출했어요(거절된 호출 포함): 읽기(`status`, `case_overview`, `problems`, `studies_catalog`), 변경안(`change_request_create`, `change_request_trial` 각 1회), 스터디(`study_from_words` 1회, `study_create_and_start` 2회, `study_get` 44회), 내보내기(`export_streams` 2회, `export_report` 2회, `export_study` 2회).
- 변경 시험: `change_request_trial` 안에서 사본 계산 1회가 수렴했어요(온도·열부하·동력만 보여 줘서 같은 조건을 스터디로 다시 확인).
- 스터디 1: E-503 출구 20 °C 확인(125 t/h), 기준 포함 2회, 2회 모두 수렴.
- 스터디 2: E-503 출구 15·20·25·30·35 °C × CO2 100·110·120·130·140 t/h, 기준 포함 26회, 26회 모두 수렴(run당 약 80초, 전체 약 38분).
- 내보낸 파일: 스트림 표(xlsx), 스터디 결과 2건(xlsx), 케이스 보고서(html).
- 열린 케이스는 바뀌지 않았고 적용 요청도 없었어요.

**결과.** E-503 출구 20 °C 변경 시험(125 t/h, 사본)이에요.

| 항목 | 30 °C (현재) | 20 °C (겨울) | 변화 |
|---|---|---|---|
| V-503 액량 | 0 kg/h | 0 kg/h | 없음 |
| 4단 흡입 온도 / 밀도 | 30 °C / 110.97 kg/m³ | 20 °C / 122.41 kg/m³ | 밀도 +10.3 % |
| 4단 흡입 이슬점 여유 | 20.52 °C | 10.52 °C | 요구 10 °C보다 0.52 °C 높음 |
| K-504 동력 | 2,582.6 kW | 2,362.7 kW | -219.9 kW |
| 4단 합계 동력 | 12,922.7 kW | 12,702.9 kW | -219.9 kW |
| E-503 / E-504 열부하 | 4,797.5 / 8,010.1 kW | 5,317.5 / 7,270.3 kW | E-503 +520 kW |
| 4단 토출 온도 | 140.2 °C | 126.3 °C | -13.9 °C |

스터디 결과, 이슬점 여유 10 °C 이상, K-504 3,000 kW 이하, 합계 14,000 kW 이하, V-503 액량 0을 모두 만족하는 범위는 E-503 출구 20~35 °C, CO2 유량 100~130 t/h였어요(격자 5 °C, 10 t/h 기준). 4단 흡입 이슬점은 9.48 °C로 유량·온도와 관계없이 같았고, V-503 액량은 26회 모두 0 kg/h였어요.

**해석.** 모델상 액체 CO2는 4단 흡입 이슬점 9.48 °C 이하에서 생기지만, 실제 하한은 제작사의 "이슬점보다 10 °C 이상 과열" 요구가 정해요. 그래서 계산 하한은 19.48 °C이고, 20 °C 운전은 여유가 0.52 °C뿐이에요. 해수 8 °C에서 TCV가 놓쳐 15~20 °C로 떨어지는 상황은 요구치를 어기는 운전이에요. 동력은 출구 온도를 낮출수록 줄지만(125 t/h에서 10 °C당 약 220 kW), 겨울철 동력 제약을 정하는 것은 온도가 아니라 유량이에요. 140 t/h에서는 모든 온도에서 합계 한계를 넘어요. 메모는 동절기 설정값 25 °C(이슬점 여유 15.5 °C), 저온 경보·인터록 20 °C 이상, CO2 유량 130 t/h 이하를 권고했어요. 한계도 있어요. 조성에 물이 없어서 V-501~V-503의 물 분리와 수화물은 이 모델로 판단할 수 없고, 물성 패키지가 보고되지 않았으며, 압축기는 단열효율 78 % 고정이고 성능곡선이 없어서 서지 여유는 반영되지 않았어요.

</details>

<details>
<summary><b>9. FSRU 재기화: 야간 저송출과 STS</b> · 송출을 줄이고 BOG가 늘어도 재응축기 벤트 없이 운전되나?</summary>

`fsru_regas_recondenser.hsc`

**상황.** FSRU 운전 엔지니어가 야간에 송출량을 100 t/h까지 낮춰야 하고, 화물 이송(STS) 중에는 BOG가 12 t/h까지 늘어요. 송출이 적고 BOG가 많으면 재응축기에서 BOG가 다 녹지 않고 V-601 벤트로 플레어에 갈 수 있는데, 상시 플레어링은 허용되지 않아요. 대책 후보는 재응축기 압력을 800 → 1,000 kPa로 올리는 것이에요. 변경안 시험, 송출량 × BOG 스터디, 압력 비교, 메모를 요청했고 적용 요청은 내지 말라고 했어요.

**에이전트가 한 일.** 상태·구성 읽기(`status`, `case_overview`, `problems`, `case_item` 2회, `studies_catalog`), 변경안 작성과 사본 풀이(`change_request_create`, `change_request_trial` 1회, 벤트·펌프 동력을 `watch`로 지정), 스터디 2건(`study_create_and_start`), 내보내기(스트림 표, 스터디 결과 2건, HTML 보고서). 스터디는 에이전트가 같은 세션에서 `study_get`으로 끝까지 기다렸어요.
- 변경안: 화물창 LNG 400 → 150 t/h, 사본에서 풀어 수렴.
- 스터디 1: 재응축기 800 kPa, LNG 100~450 t/h(50 t/h 간격) × BOG 6~12 t/h, 32회 모두 수렴.
- 스터디 2: 재응축기 1,000 kPa, 같은 격자, 32회 모두 수렴.
- 열린 케이스는 바뀌지 않았고 적용 요청도 없었어요.

**결과.**

| BOG (t/h) | 벤트 0인 최소 송출량 (800 / 1,000 kPa) | K-601 동력 (kW, 800 / 1,000 kPa) | 100 t/h에서 재응축기 입구 온도 (°C, 800 / 1,000) |
|---|---|---|---|
| 6 | 106 / 106 t/h | 371.5 / 428.0 | -148.3 / -147.6 |
| 8 | 108 / 108 t/h | 495.3 / 570.6 | -144.6 / -143.7 |
| 10 | 110 / 110 t/h | 619.1 / 713.3 | -141.0 / -140.0 |
| 12 | 112 / 112 t/h | 742.9 / 855.9 | -137.6 / -136.5 |

야간 변경안(LNG 150 t/h): 벤트 0, 송출 159 t/h, P-601 89.4 kW, P-602 1,178.7 kW, E-601 28,324.2 kW.

**해석.** 모델에서는 64회 모두 벤트가 0이라 최소 송출량이 스터디 하한(LNG 100 t/h)에 걸렸어요. 그래서 1,000 kPa의 효과는 이 범위에서 판별되지 않았어요. 오히려 실제 제약은 압축기예요. BOG 12 t/h에서 K-601이 742.9 kW로 정격 700 kW를 넘고, 1,000 kPa에서는 10 t/h부터 넘어요(713.3 kW). 메모는 재응축기를 800 kPa로 유지하고, 현장 벤트 사례로 모델을 보정한 뒤 다시 평가하라고 권했어요. 한계: V-601이 단열 평형 플래시라 접촉 효율과 열유입이 빠져 있고, 펌프·압축기 효율이 유량과 무관하게 고정이에요.

</details>

<details>
<summary><b>10. SAF 2단 플래시 안정화 (정상상태 + 300초 Dynamics)</b> · 자연어 공정 생성부터 Dynamics 사본 변환과 밸브·액위 스텝 과도응답까지</summary>

`saf_hp_lp_flash_stabilization_dyn.hsc`

**상황.** 공정 엔지니어가 Aspen HYSYS V11에서 지속가능항공유(SAF, HEFA/FT C8–C14) 2단 플래시 안정화 공정을 말로 새로 만들고, 정상상태 물질수지 확인 → Dynamics 사본 자동 변환 → 300초 제어 루프 외란 시뮬레이션까지 한 흐름으로 검증하고자 했어요.

**에이전트가 한 일.** v0.10.54 환경에서 HYSYS를 변경하는 단계마다 사용자 승인을 받아 순서대로 실행했어요.
- `new_case_from_words(dynamics_ready=True)` → 사본 풀이 48초 수렴 → `request_open_new_case`(사용자 승인) → `case_overview`로 질량수지 오차 0.00 kg/h 확인.
- `dynamics_readiness`로 9개 전 장치(`VLV-100`, `VLV-101`, `VLV-102`, 상부 가스 밸브 2기, `V-100`, `V-101`, `LIC-V-100`, `LIC-V-101`) `ready` 판정 확인.
- `dynamics_prepare`(사용자 승인)로 `saf_hp_lp_flash_stabilization_dyn.hsc` 생성(`PASS`, 압력/유량 사양 및 `LIC-V-100`/`LIC-V-101` 자동 PID 튜닝 적용·검증) → `request_open_dynamics_case`(사용자 승인).
- `request_dynamics_run`(사용자 승인)으로 300초 동적 모사 실행: `t = 30 s`에 `VLV-100` 개도 60 % 스텝, `t = 150 s`에 `LIC-V-100` 액위 설정값 50 % → 55 % 스텝을 걸고 8개 변수를 기록한 뒤 `dynamics_run_figure`로 8패널 과도응답 그래프를 생성했어요.

**결과.**

| 변수 | 초기값 (`t = 0 s`) | 최종값 (`t = 300 s`) | 동적 거동 |
|---|---:|---:|---|
| `VLV-100 Opening` | 50.0 % | 60.0 % | `t = 30 s` 스텝 직후 `V-100` 압력에 짧은 펄스만 생기고 40.00 bar로 즉시 안정 |
| `LIC-V-100 Output` | 50.0 % | ~32.0 % | `t = 150 s`에 비례 동작으로 40 %까지 급감 후 적분 동작으로 ~31.7 %(`t ≈ 270 s`) 최저점 도달 뒤 회복 시작 |
| `V-100 Level` | 50.0 % | ~54.0 % | 오버슈트 없이 목표 55 %를 향해 매끄럽게 상승 |
| `V-100 Pressure` | 40.00 bar | ~40.17 bar | 액위 상승으로 기상 공간이 압축되며 +0.17 bar 완만히 상승 |
| `V-101 Level` / `Pressure` | 50.0 % / 4.50 bar | ~47.5 % / ~4.27 bar | 고압 드럼 홀드업 축적 동안 하류 저압 드럼 액위와 압력이 완만히 하락 |
| `LIC-V-101 Output` | 50.0 % | ~38.2 % | `V-101` 액위 유지를 위해 제품 밸브를 서서히 교축 |
| `SAF_Product Mass Flow` | 77,318 kg/h | ~56,500 kg/h | 고압 드럼 액위 축적 구간 동안 일시적으로 약 27 % 감소 후 정상상태로 복귀 |

**해석.** 자연어 공정 생성부터 정상상태 물질수지(SAF 액상 회수율 97.0 wt%), 자동 Dynamics 변환, 300초 폐루프 PID 과도응답까지 한 번에 안정적으로 동작함을 확인했어요. 적용 범위 안내: 자동 `dynamics_prepare`는 현재 밸브·분리기 공정에 적용되며, 열교환기·압축기·증류탑이 포함된 공정은 수동 Dynamics 설정이 필요해요.

</details>

<details>
<summary><b>11. 심해 FPSO 생산 설비: 말로 만들고 흐름도 정리하기</b> · 공개 자료로 심해 FPSO 전체를 말로 만들고 PFD까지 정리할 수 있나?</summary>

`guyana_deepwater_fpso_production.hsc` (정리 후 `guyana_deepwater_fpso_production_v2.hsc`)

**상황.** 공개된 심해 FPSO 자료(Liza Unity급: 원유 220,000 bopd, 가스 400 MMscfd, 수주입 250,000 bwpd, 수심 약 1,700 m, 12인치 생산 라인 6개와 강재 lazy-wave 라이저)를 바탕으로 해저부터 상부 설비까지 한 케이스로 만들어 달라는 요청이었어요. 해저 배관은 실제 치수에 가깝게 넣고, 다 만든 뒤 PFD를 정리하는 데까지가 범위였어요.

**입력한 설계 조건.**
- 유체: Peng-Robinson, 성분 16개(N2, CO2, C1~C10, n-C15, n-C20, H2O). 31.9 API 원유에 생산수 약 26 mol%.
- 해저: 드릴 센터 3곳에 생산 라인 6개, 라인마다 2,600 kmol/h, 160 bar, 85 °C. 플로우라인 3,600~6,600 m(고도 +50~+150 m)와 라이저 2,700 m(고도 +1,700 m). 배관은 모두 내경 0.273 m, 외경 0.3238 m, 조도 0.000046 m, 10구간이에요.
- 상부: 입구 초크 21 bar → 3상 분리기 3단(21, 6, 1.8 bar), 원유 45 °C 냉각과 수출 펌프 4 bar, 가스 압축 3단(6.2, 21, 70 bar, 단마다 40 °C 냉각과 스크러버), 연료가스 분기, 가스 주입 2단(180, 350 bar), 해수 주입 310 bar.

**에이전트가 한 일.** `new_case_from_words`로 초안을 만들고, 앱이 물은 항목에 `new_case_answer`로 답한 뒤 `new_case_revise`로 몇 번 고쳤어요. 사본 풀이가 수렴하자 `request_open_new_case`로 열기를 요청했고, 사람이 앱에서 승인했어요. 이어서 `pfd_tidy_preview`로 새 배치를 미리 보고 `request_pfd_tidy`로 정리를 요청해 다시 승인을 받았어요. 마지막으로 `change_request_create`와 `change_request_trial`로 라이저 고도와 TEE-100 분배를 고치려 했어요.
- TEG 탈수를 대신한 성분 분리기 X-100은 사본 확인이 끝나지 않아 빼고, V-105 가스를 TEE-100에 바로 연결했어요.
- 흐름도 정리는 아이콘 129개를 27열에 놓고 새 버전 파일 `_v2.hsc`로 저장했어요. HYSYS 프로세스(PID)는 그대로였어요.

**결과.**

| 위치 | 압력 | 온도 | 유량 | 비고 |
|---|---:|---:|---:|---|
| 생산 라인 1개 입구 | 160 bar | 85 °C | 163.1 t/h | 기상분율 0.098 |
| 플로우라인 출구 6개 | 157.3~158.6 bar | 85.0 °C | 라인당 163.1 t/h | 기상분율 0.10~0.11 |
| 라이저 출구 6개 | 156.2~157.5 bar | 85.0 °C | 합계 978.5 t/h | |
| HP 분리기 V-100 | 21 bar | 77.7 °C | 가스 146.0, 오일 762.4, 물 70.1 t/h | |
| 안정화 원유(P-100 출구) | 4 bar | 45.1 °C | 733.0 t/h | E-102 열부하 19,655 kW |
| 생산수(MIX-101) | 1.8 bar | 78.1 °C | 70.1 t/h | |
| 주 압축기 K-102 | 70 bar | 179.5 °C | 162.9 t/h | 9,917 kW |
| 가스 주입 K-103 → K-104 | 180 → 350 bar | 119.8 / 83.5 °C | 75.5 t/h | 2,824 kW, 1,879 kW |

**해석.** 해저 6개 라인, 3단 분리, 가스 압축과 주입까지 유닛 42개짜리 케이스가 말로 만들어져 수렴했어요. 흐름도 정리 뒤에는 생산 라인이 왼쪽에 세로로 서고, 분리와 압축이 한 줄로 오른쪽으로 이어져 공정 순서대로 읽혀요. 숫자를 설계 검토에 쓰려면 먼저 고쳐야 할 값이 셋 있어요.
- 라이저 고도 +1,700 m가 풀이에 들어가지 않았어요. 라이저 압력강하가 약 1.1 bar뿐인데, 혼합 유체 밀도 545 kg/m³로 계산한 수두만 약 90 bar예요. 수정 요청으로도 배관 고도는 바꿀 수 없었어요.
- TEE-100이 50/50으로 나뉘어 연료가스가 75.5 t/h예요. 설계는 4 %(약 6.0 t/h)였어요. 비율을 바꾸는 수정 요청은 사본 시험에서 막혔어요.
- 해수 주입 유량이 1,650 m³/h 대신 100 kmol/h(1.8 t/h)로 들어갔고, 제품 이름(Stabilised Crude, Gas Injection, Water Injection)은 `P-100-Out` 같은 기본 이름으로 바뀌었어요.
- 배관은 단열로 계산했어요. 주변 온도와 열전달계수를 주지 않았기 때문이에요.

</details>

## 설치와 업데이트

1. [릴리스 페이지](https://github.com/wjgoarxiv/hysys-companion-releases/releases/latest)에서 `HYSYSCompanion_Native_Setup_<버전>.exe` 를 받아요.
2. 받은 파일의 SHA-256을 릴리스 페이지의 값과 비교해요.

   ```powershell
   Get-FileHash -Algorithm SHA256 `
     .\HYSYSCompanion_Native_Setup_<버전>.exe
   ```

3. 설치 파일을 실행해요.

**업데이트**: 설정 > 업데이트에서 새 버전을 확인해요. 받기와 설치는 직접 누를 때만 시작하고, 받은 파일의 체크섬이 맞아야 설치할 수 있어요. v0.10.39부터는 릴리스에 함께 올라간 `.sig` 서명까지 맞아야 앱 안에서 설치돼요.

**AI 코딩 도구에서 쓰기**: Claude Code, Codex, Grok, OpenCode, pi, Hermes, Antigravity에서 이 앱의 엔진을 쓰려면 앱을 설치한 뒤 [HYSYS Companion 플러그인](https://github.com/wjgoarxiv/hysys-companion-plugin)을 설치하세요.

이름과 로고 정책은 [TRADEMARK.md](TRADEMARK.md)에 있어요.

## 요구 사항

- Windows 10 또는 11
- Aspen HYSYS (설치된 상태)
- Microsoft Edge WebView2
- 앱 안의 AI 기능은 설정 > AI 계정에서 연결한 계정으로 동작해요. ChatGPT와 xAI Grok은 로그인으로 연결해요. Agent Link로 외부 AI 도구를 쓸 때는 앱에 AI 계정이 없어도 돼요.

설치 파일에 필요한 구성 요소가 들어 있어요. 별도로 Python을 설치하지 않아도 돼요.

## 자주 묻는 질문

<details>
<summary>내 케이스 파일이 바로 바뀌나요?</summary>

아니요. 승인하기 전에는 바뀌지 않아요. 값 변경은 바뀔 값을 먼저 보여주고, 승인한 뒤에만 적용하고, 되돌릴 수 있어요. 구조를 바꾸면 원본은 그대로 두고 `_vN.hsc` 새 파일을 만들어요.
</details>

<details>
<summary>HYSYS를 먼저 켜 둬야 하나요?</summary>

HYSYS가 꺼져 있으면 앱에서 바로 켤 수 있어요. 켜지면 자동으로 연결돼요. 직접 켠 HYSYS는 앱이 쓸 수 없어서, 케이스 확인이 막히면 그 HYSYS를 먼저 닫으라고 안내해요.
</details>

<details>
<summary>앱에 AI 계정이 없어도 쓸 수 있나요?</summary>

네. 템플릿으로 만들거나, Agent Link로 Claude Code 같은 외부 AI 도구를 연결하세요. HYSYS가 꺼져 있으면 먼저 "HYSYS를 켜 줘"라고 말하세요. 그다음 이렇게 말해 보세요.

| 해 볼 일 | 붙여 넣을 말 |
|---|---|
| 연결 확인 | HYSYS Companion으로 지금 열린 케이스와 계산 상태를 알려 줘. |
| 새 케이스 (앱 AI 없이) | HYSYS Companion으로 새 케이스를 만들어 줘. 메탄 90 mol%, 에탄 10 mol% 가스 1,000 kgmole/h를 80 °C, 3,000 kPa로 받아서 쿨러로 35 °C까지 식혀 줘. 쿨러 압력 강하는 50 kPa, 물성 패키지는 Peng-Robinson. 원료 스트림 이름은 Feed, 쿨러 이름은 E-100으로 해 줘. 사본에서 수렴하면 열기 승인을 요청해 줘. |
| 값 바꾸기 | 열린 케이스에서 Feed 온도를 90 °C로 바꿔 줘. 사본에서 먼저 풀어서 달라진 값을 보여 주고, 내가 좋다고 하면 적용 승인을 요청해 줘. |
| 장치 추가 | E-100 뒤에 압력 강하 50 kPa인 밸브 VLV-100을 넣어 줘. 사본에서 수렴하는지 먼저 확인해 줘. |
| 되돌리기 | 방금 적용한 변경을 되돌려 줘. |
</details>

<details>
<summary>회사 네트워크에서 AI 연결이 안 돼요.</summary>

설정 > 네트워크에서 프록시를 자동, 수동, 직접 중에 고를 수 있어요. 연결 테스트와 네트워크 다시 잡기 버튼으로 다시 잡아 볼 수 있어요.
</details>

<details>
<summary>문제가 생기면 어떻게 하나요?</summary>

설정에서 진단 정보를 저장하고, 이 저장소의 [Issues](https://github.com/wjgoarxiv/hysys-companion-releases/issues)에 알려 주세요. 키는 지우고 저장되지만 파일 경로는 남으니, 보내기 전에 확인해 주세요.
</details>

<details>
<summary>어떤 버전에서 무엇이 바뀌었나요?</summary>

[릴리스 페이지](https://github.com/wjgoarxiv/hysys-companion-releases/releases)에 버전마다 바뀐 점이 있어요.
</details>

<details>
<summary>기여하거나 보안 문제를 알리고 싶어요.</summary>

버그 알리기, 기능 제안, 튜토리얼 고치기는 [CONTRIBUTING.md](CONTRIBUTING.md)를 보세요. 보안 문제는 공개 이슈 대신 [SECURITY.md](SECURITY.md)의 비공개 신고 양식으로 알려 주세요. 모두 [행동 강령](CODE_OF_CONDUCT.md)을 지켜 주세요. 라이선스는 [Apache License 2.0](LICENSE)이고, 이름과 로고는 [TRADEMARK.md](TRADEMARK.md)를 따라요.
</details>

<p align="right"><a href="#ko">맨 위로</a> · <a href="#en">English</a></p>

<br>

<a id="en"></a>

# English

[Download](#download) · [Intro and tutorial](#intro-and-tutorial) · [Features](#features) · [Case studies](#case-studies) · [Install and update](#install-and-update) · [Requirements](#requirements) · [FAQ](#faq)

HYSYS Companion is a Windows desktop app that works beside Aspen HYSYS. Start a new case from words or a PFD picture, ask questions about the case you have open, and change it by describing the change. The app shows what will change first and applies it to HYSYS only after you approve.

This repository holds the installer, the intro and tutorial site, and a screen demo that runs on sample data. The app's engine code is not included.

## Download

**[Get the latest installer](https://github.com/wjgoarxiv/hysys-companion-releases/releases/latest)**

The installer on the release page is `HYSYSCompanion_Native_Setup_<version>.exe`. The app can also check for and download new versions itself. See [Install and update](#install-and-update).

## Intro and tutorial

See it in the browser before installing, on one page. The first part, Intro, shows what the app can do in 17 slides, in Korean and English. The second part, the tutorial (Korean), puts a guide bubble on a practice screen to point at the next thing to press; walk the 15 steps yourself or press "그냥 보기" (just watch). The contents list on the left jumps anywhere.

<p align="center">
  <a href="https://wjgoarxiv.github.io/hysys-companion-releases/#tutorial">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/tutorial/poster-dark.png">
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/tutorial/poster-light.png">
      <source media="(prefers-color-scheme: dark)" srcset="assets/tutorial/tutorial-dark.webp" type="image/webp">
      <source srcset="assets/tutorial/tutorial-light.webp" type="image/webp">
      <img src="assets/tutorial/poster-light.png" width="800" alt="Preview of tutorial step 5. The guide bubble points at New case in the menu, then at Describe in words, then moves to the request box as a sample request is typed.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://wjgoarxiv.github.io/hysys-companion-releases/#intro"><img src="https://img.shields.io/badge/Intro-7dcfff?style=for-the-badge&labelColor=16161e" alt="Start with the intro"></a>
  <a href="https://wjgoarxiv.github.io/hysys-companion-releases/#tutorial"><img src="https://img.shields.io/badge/Open%20the%20tutorial-7aa2f7?style=for-the-badge&labelColor=16161e" alt="Open the tutorial"></a>
  <a href="https://wjgoarxiv.github.io/hysys-companion-releases/ui-shell/"><img src="https://img.shields.io/badge/Screen%20demo-9ece6a?style=for-the-badge&labelColor=16161e" alt="Screen demo"></a>
</p>

- **Intro and tutorial**: [https://wjgoarxiv.github.io/hysys-companion-releases/](https://wjgoarxiv.github.io/hysys-companion-releases/). New here? Read the [Intro](https://wjgoarxiv.github.io/hysys-companion-releases/#intro) first, then go on to the [tutorial](https://wjgoarxiv.github.io/hysys-companion-releases/#tutorial) (Korean only).
- **Download as HTML**: the Download button at the top saves one file with both the intro and the tutorial. It opens offline with a double-click. [Direct link](https://wjgoarxiv.github.io/hysys-companion-releases/download/HYSYS-Companion-guide.html). Tutorial progress in the file is kept apart from the web page.
- **Screen demo**: the app's real screen code running on sample data. Start a new case from words on an empty screen and click through the questions, the draft and the approval card. It connects to no HYSYS and no AI, so it cannot build or open a case. The code is in [`ui-shell/`](ui-shell/).

## Features

### New case: start from words or a picture

Describe the process, or upload a PFD picture (PNG, JPEG or PDF), and the app shows a draft drawing first. Revise the draft by words or by hand, then the app runs a check solve on a copy in HYSYS. When the solve finishes and you approve, the case opens.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/workflow-dark.png">
    <img src="assets/workflow-light.png" width="900" alt="Flow diagram. A, New case: starting from words, a PFD picture or a PDF drawing, the app makes a draft drawing, you revise it, a copy is checked, and you approve and open. If the solve does not converge the app names the blocked unit and returns to revising. B, Agent on an open case: ask in words, preview the values that will change, approve, apply, then the next request.">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screens/newcase-approval-dark.png">
    <img src="assets/screens/newcase-approval-light.png" width="700" alt="The New case screen. A six-step progress card waits at the approval step, and below it the draft flowsheet with the Revise draft button and Draft and Drawing tabs.">
  </picture>
  <br>
  <sub>A gas compression template waiting for approval (Korean UI)</sub>
</p>

- On the "Here is the draft" card, edit components, streams, conditions, unit values, names and the property package directly, and undo any change. Removing a component rescales every stream composition to 100%, and the pressures and temperatures you type on a stream go into HYSYS as written.
- A case that did not converge can still be opened with "Open without converging". Once open, its card lists the unconverged recycles and the streams without values. If opening fails, the draft is kept.
- Missing values are asked about with a suggested value, and every value the app filled in is shown in the result, tagged "Auto-fixed", "Default" or "AI guess".
- When you start from words, the app first looks the process up on the web and shows the pages it used on the draft card. Turn it off in Settings > Web lookup.
- If a run stops on an error or a dropped connection, "Resume from the failed step" picks it up again and keeps the draft and answers made so far.
- A progress card shows what the app is doing now, how long that usually takes, and a plain name for each step. Its cancel button really stops the run.
- Start a new case and work in another window: Windows notifications and a taskbar flash tell you when it needs approval, needs an answer, stopped or finished. A "while you were away" card summarizes what happened.
- A copy of every case you create is saved in `Documents\HYSYS Companion\cases`.
- For a PDF with several pages, pick the page to read from the page previews.
- Five demo PFDs (LNG vaporization, gas compression, two-stage flash, propane refrigeration, mixing and letdown) let you try it right away.

### Open case: ask, change, undo

- **Case home**: Shows the flowsheet of the case open in HYSYS and the "problems to look at first". It follows when you switch cases.
- **Problems**: Shows why a unit does not converge and which value to change. Applies the fix when you approve.
- **Agent**: Change values by asking, for example "Change the Feed temperature to 40 °C". It previews the before and after values, applies only after you approve, and can be undone. A structural change keeps the original and writes a new `_vN.hsc` file.
- **Questions**: Ask "What is the reflux ratio of this column?" and the answer comes from the real values in the open case. A value it cannot find is reported as not found.
- **Versions**: Save snapshots, compare two versions with values and units, open an earlier version as a new file.
- **Studies**: Run a design-case table, a value sweep and Dynamics runs one after another on copies, and get told when they finish. Dynamics (the Case home prepare card, the new-case option and Dynamics studies) is still experimental. A dynamic copy is prepared automatically for processes made of valves and separators; if a compressor or a cooler is in the way, the card names it.
- **PFD**: Click a unit or stream to see the flows in and out with their values. Pick **Sheet view** under "View" to see the flowsheet as a PFD drawing with equipment symbols, with zoom, zoom out and fit.
- **Tidy flowsheet**: Press "Tidy flowsheet" on Case home to rearrange only the icon positions, feeds left and products right. Units, connections and values stay the same. The result is saved as a new version file (`_vN.hsc`) and the original is not changed. An outside AI can ask for the same thing, and it runs only after you approve it in the app.
- **Drawing export**: Save the flowsheet from Case home or a new-case draft as a drawing with a title block and stream table, in SVG, PNG or PDF.
- **Agent Link**: Connect an outside AI tool (Claude Code, Claude Desktop, Codex CLI, Gemini CLI, Cursor, VS Code, Grok Build, OpenCode) with one click. The connected tool can build new cases and change the open one even when the app has no AI account of its own. Before you connect, **See how it works** replays a real request (ask → tools → approve → apply in HYSYS). Once connected, watch the approval queue, tool timeline and case figures on one screen. To register it yourself from inside the agent you use, press **Preview** next to the tool: it shows the command (CLIs) or settings entry (apps) built from this PC's real paths and how to check it, with **Copy the command**.
- **Tutorial**: A 16-step walkthrough on the real screens; each step shows a short clip recorded from the app that opens larger on click, and it resumes where you stopped.

### A look at the screens

<table>
<tr>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/case-home-dark.png">
  <img src="assets/screens/case-home-light.png" width="420" alt="Case home. A flowsheet of a compressor, cooler and separator with SVG, PNG and PDF save buttons, and the problems panel.">
</picture>
<br><sub>Case home</sub>
</td>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/agent-approval-dark.png">
  <img src="assets/screens/agent-approval-light.png" width="420" alt="Agent panel. A request to change the Feed Gas temperature from 25 °C to 40 °C has been previewed and shows Approve and apply and Discard buttons.">
</picture>
<br><sub>Agent waiting for approval</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/newcase-revise-dark.png">
  <img src="assets/screens/newcase-revise-light.png" width="420" alt="Revise draft panel. A box for revising in words, and tabs to add a unit, add a stream, connect, disconnect and remove.">
</picture>
<br><sub>Revise the draft</sub>
</td>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/pdf-picker-dark.png">
  <img src="assets/screens/pdf-picker-light.png" width="420" alt="New case picture input. Page previews of a three-page PDF and five demo PFDs.">
</picture>
<br><sub>Pick a PDF page</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/versions-dark.png">
  <img src="assets/screens/versions-light.png" width="420" alt="Versions screen. Two snapshots compared by structure, spec and value, with no differences found.">
</picture>
<br><sub>Versions</sub>
</td>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/studies-dark.png">
  <img src="assets/screens/studies-light.png" width="420" alt="Studies screen. A six-run sweep of Feed Gas temperature from 10 °C to 50 °C, all converged, with E-100 duty in a table.">
</picture>
<br><sub>Studies</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/away-card-dark.png">
  <img src="assets/screens/away-card-light.png" width="420" alt="While-you-were-away card saying the new case opened at 15:15.">
</picture>
<br><sub>While you were away</sub>
</td>
<td width="50%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/settings-ai-dark.png">
  <img src="assets/screens/settings-ai-light.png" width="420" alt="Settings, AI accounts and AI model: signed-in accounts, model, reasoning effort and response speed.">
</picture>
<br><sub>AI accounts and model</sub>
</td>
</tr>
</table>

<sub>Captured from the installed app (Korean UI). File paths and process numbers are hidden.</sub>

### The kind of process it builds

<p align="center">
  <img src="assets/pfd-gas-compression.png" width="900" alt="PFD of a gas compression train. Feed gas passes inlet separator V-101, compressor K-101, aftercooler E-101 and product separator V-102 to become product gas, with an anti-surge recycle from compressor discharge to suction and a stream table.">
  <br>
  <sub>A sample gas compression train. Temperatures and pressures are illustrative.</sub>
</p>

### Working safely

- Your case does not change before you approve. New cases, structural changes and studies are solved on a copy first; a value change is previewed and rolled back if it fails.
- The app manages only the HYSYS it launched. A HYSYS you started yourself is left alone and the app only tells you.
- If HYSYS shows a confirmation window, the app waits and does not click it. The window text appears on the progress card. One exception: the app answers "No" when HYSYS asks whether to activate the app's own background check copy.
- Diagnostics can be saved from Settings. Keys are removed before saving; file paths stay.

## Case studies

The nine cases below are demonstration cases built for testing; the numbers come from HYSYS solves, not plant data. In each one an AI agent (Claude Code) used only the tools of the HYSYS Companion [plugin](https://github.com/wjgoarxiv/hysys-companion-plugin) to read the open case, try a change on a copy, run studies on copies and write a meeting memo. A person gave only the opening question. In all nine the open case was never changed and no apply request was made. Each picture is the case's PFD as drawn in Aspen HYSYS V11, captured from the HYSYS window; click one to open it at full size. The limits the memos found, and conditions that could not be computed, are kept as they were. Cases 1 to 7 ran on engines before v0.10.52, where `change_request_trial` only previewed values; it now solves the change on a copy (cases 8 and 9). Cases 10 and 11 build a new case from words; in case 11 a person approved opening the new case and the flowsheet tidy in the app.

| # | Case | Operating question | Studies / runs | Headline result |
|---|---|---|---|---|
| 1 | `lng_bunkering_demo.hsc` | What happens to BOG compressor power and cooler duty when the receiving tank pressure rises? | 2 studies / 7 runs (7 converged) | BOG pressure 101.3 to 200.0 kPa: K-100 power 188.1 to 109.3 kW, E-100 duty 338.8 to 258.9 kW. BOG flow is a fixed input, so this is not enough to say the current spec is sufficient |
| 2 | `lng_terminal_pts_bunkering.hsc` | Can BOG compressor K-101 handle a bunkering rate raised from 1,500 to 2,000 m³/h? | 2 result studies / 19 runs (16 converged, 3 failed) | With normal jetty-line heat ingress (95 kW), 2,000 m³/h gives K-101 suction 7,200 kg/h (90 % of the 8,000 kg/h rating). At 10x ingress (950 kW) it reaches 8,543 kg/h, over the rating |
| 3 | `megi_fgss.hsc` | Do the HP vaporizer and HP pump stay within rating across load when ME-GI fuel gas goes from 45 to 55 °C? | 2 studies / 11 runs (6 converged, 5 failed) | At 45 °C, 100% MCR, E-201 duty is 1,437.39 kW (89.8 % of the 1,600 kW rating). The 55 °C case could not be computed, so that judgement is open |
| 4 | `fpso_teg_dehydration.hsc` | With hot inlet gas and a lower TEG circulation rate, does dry gas still meet 84 ppmv water? | 2 studies / 23 runs (23 converged) | At 30 °C inlet every rate meets the limit (65.1 to 65.6 ppmv); from 35 °C every rate exceeds it (86.1 to 86.4 ppmv). A 25 % rate cut moves 65.6 to 65.2 ppmv |
| 5 | `fpso_gas_compression.hsc` | Can the plant take more associated gas within driver (4,500 kW each) and cooler (9,000 kW each) limits? | 2 studies / 9 runs (8 converged, 1 failed) | At 35 °C cooler outlet everything is within limits up to 105 % of design; at 110 % K-100 (4,569 kW) and E-101 (9,144 kW) exceed theirs. Cooler outlets of 40 °C and above could not be computed |
| 6 | `fpso_dewpoint_control.hsc` | Within the 1,400 kW summer chiller capacity, how far must the chiller outlet temperature rise? | 2 studies / 38 runs (38 converged) | The current -15 °C needs 1,569.8 kW at design flow, over the limit. At -10 °C it needs 1,169.8 kW, but the gas-gas exchanger heat balance is off by 287.4 kW and the corrected view differs |
| 7 | `fpso_fuel_gas_conditioning.hsc` | Can the gas turbines run on fuel gas with the preheater E-400 bypassed? | 3 studies / 30 runs (30 converged) | Without preheat the KO drum liquid is 688 kg/h (limit 300 kg/h). All 16 combinations studied exceed the limit (563 to 2,330 kg/h) |
| 8 | `ccs_co2_compression.hsc` | In winter, is it safe if the E-503 outlet falls to 20 °C (no liquid CO2, compressor limits)? | 2 studies plus 1 copy run inside the change trial / 29 runs (29 converged) | At E-503 outlet 20 °C: V-503 liquid 0, dew-point margin 10.52 °C (requirement 10 °C). Feasible range is E-503 outlet 20 to 35 °C and CO2 100 to 130 t/h. Recommended setpoint 25 °C |
| 9 | `fsru_regas_recondenser.hsc` | Can the FSRU run at 100 t/h night send-out and 12 t/h BOG during STS without venting, and does 1,000 kPa in the recondenser help? | 2 studies plus 1 copy run inside the change trial / 65 runs (65 converged) | Zero vent in all 64 study runs. The real limit is K-601 at 742.9 kW with 12 t/h BOG (700 kW rating); at 1,000 kPa it is over from 10 t/h, so keep 800 kPa |
| 10 | `saf_hp_lp_flash_stabilization_dyn.hsc` | Can a SAF (HEFA/FT C8–C14) two-stage flash train be built from words, converted to Dynamics, and tested under valve + level-SP steps? | New case + Dynamics prepare + 300 s Dynamics run (all converged / PASS) | Steady-state recovers 97.0 wt% (77,317.7 kg/h) as liquid SAF. In the 300 s Dynamics run, VLV-100 step (60 % at 30 s) stays stable and LIC-V-100 SP step (50 → 55 % at 150 s) raises V-100 level smoothly to 54.0 % with zero overshoot |
| 11 | `guyana_deepwater_fpso_production.hsc` | Can a whole deepwater FPSO be built from words using public data (Liza Unity class: 220,000 bopd oil, 400 MMscfd gas, about 1,700 m water depth, six 12-inch production lines), and can its 129-icon PFD be tidied? | 1 new case (copy converged) + 1 flowsheet tidy | Converged with 42 units, 59 material streams and 28 energy streams. Stabilised crude 733.0 t/h (45 °C, 4 bar), produced water 70.1 t/h. The tidy moved 129 icons into 27 columns and saved `_v2.hsc`; the HYSYS PID did not change. The riser elevation (+1,700 m) and the TEE-100 split (4/96) did not reach the solve |

### HYSYS PFD of each case

| # | HYSYS PFD and what the flowsheet holds |
|---|---|
| 1 | <a href="assets/cases/lng_bunkering_demo.png"><img src="assets/cases/lng_bunkering_demo.png" width="460" alt="Aspen HYSYS V11 PFD of lng_bunkering_demo.hsc"></a><br>**LNG bunkering vessel: tank pressure and the BOG system** (`lng_bunkering_demo.hsc`)<br>Five units: pump P-100, valve VLV-100, flash drum V-100, compressor K-100 and cooler E-100. The BOG base point is 101.325 kPa, 25 °C and 100 kgmole/h (2,955.6 kg/h). K-100 discharges at 600 kPa and 152.4 °C; E-100 outlet is 580 kPa and -40 °C. Base duties are K-100 188.1 kW and E-100 338.8 kW. |
| 2 | <a href="assets/cases/lng_terminal_pts_bunkering.png"><img src="assets/cases/lng_terminal_pts_bunkering.png" width="860" alt="Aspen HYSYS V11 PFD of lng_terminal_pts_bunkering.hsc"></a><br>**Pipe-to-ship LNG bunkering at 2,000 m³/h** (`lng_terminal_pts_bunkering.hsc`)<br>Storage tank, in-tank pump P-101, jetty line heat ingress E-101, ship-side manifold, fuel tank filling (VLV-101, V-101), vapour return (MIX-101, E-102), merge with storage-tank BOG (MIX-102), BOG compressor K-101, then the reliquefier. At the base rate (1,500 m³/h) bunkering is 675,000 kg/h (1,506 m³/h at the ship), ship tank 121 kPa, manifold LNG -161.4 °C. K-101 suction is 6,400 kg/h (storage-tank BOG 4,000 plus ship vapour 2,400) at -135.3 °C, 108 kPa to 900 kPa, 452 kW. Equipment data: K-101 rated 8,000 kg/h (at 108 kPa suction), motor 600 kW. Jetty-line heat ingress is normally about 95 kW but can be several times larger in the first 30 minutes. |
| 3 | <a href="assets/cases/megi_fgss.png"><img src="assets/cases/megi_fgss.png" width="860" alt="Aspen HYSYS V11 PFD of megi_fgss.hsc"></a><br>**ME-GI fuel gas supply system (FGSS)** (`megi_fgss.hsc`)<br>Fuel tank LNG, LP pump P-201, HP pump P-202 (300 bar), HP vaporizer E-201 (heated by glycol water), then ME-GI; and fuel tank BOG, LP BOG compressor K-201, BOG heater E-202, then the generator engines and GCU. At 100 % MCR the fuel flow is 8,400 kg/h and FG to ME-GI is 45.0 °C at 29,700 kPa. Equipment data: P-202 two units (one spare), motor 300 kW each, minimum stable flow 2,000 kg/h; E-201 rated 1,600 kW; K-201 rated 700 kg/h. |
| 4 | <a href="assets/cases/fpso_teg_dehydration.png"><img src="assets/cases/fpso_teg_dehydration.png" width="300" alt="Aspen HYSYS V11 PFD of fpso_teg_dehydration.hsc"></a><br>**TEG dehydration contactor** (`fpso_teg_dehydration.hsc`)<br>Wet gas (Gas, 5,000 kPa) enters at the bottom of the column and lean TEG (LeanOil) at the top; dry gas (OffGas) and rich TEG (RichOil) leave. In the design case the throughput is 5,000 kgmole/h (about 100.2 MMSCFD), inlet gas 30.0 °C, wet gas water 1,000 ppmv. Lean TEG is 40.0 kgmole/h at 40.0 °C (TEG 0.9223, H2O 0.0777 mole fraction), and design dry-gas water is 65.6 ppmv. |
| 5 | <a href="assets/cases/fpso_gas_compression.png"><img src="assets/cases/fpso_gas_compression.png" width="860" alt="Aspen HYSYS V11 PFD of fpso_gas_compression.hsc"></a><br>**Associated gas compression on an FPSO** (`fpso_gas_compression.hsc`)<br>First-stage separator gas (900 kPa), suction scrubber V-100, first-stage compressor K-100, intercooler E-100, V-101, second-stage compressor K-101, aftercooler E-101, V-102, then export gas. The V-101 and V-102 condensates are combined (MIX-101), let down (VLV-100) and recycled to the suction (RCY-1). The design point is 35 °C cooler outlet and 3,000 kgmole/h of associated gas. Equipment data: drivers for K-100 and K-101 are 4,500 kW each; E-100 and E-101 are rated 9,000 kW each. |
| 6 | <a href="assets/cases/fpso_dewpoint_control.png"><img src="assets/cases/fpso_dewpoint_control.png" width="860" alt="Aspen HYSYS V11 PFD of fpso_dewpoint_control.hsc"></a><br>**Hydrocarbon dew point control on an FPSO** (`fpso_dewpoint_control.hsc`)<br>Compressed associated gas (7,000 kPa, 35 °C), gas-gas exchanger cold side (E-300), propane chiller (E-301, outlet -15 °C), low-temperature separator (LTS, V-300). LTS gas is warmed to 28 °C in the warm side exchanger (E-302) and leaves as sales gas; LTS condensate (NGL) is let down through VLV-300 to 2,000 kPa and flashed in V-301. At the 2,800 kgmole/h design flow, E-301 duty is 1,569.8 kW, sales gas is 2,176.8 kgmole/h (43.62 MMSCFD) and NGL product is 14,310 kg/h (25.69 m³/h). Equipment data: E-301 rated 1,800 kW (1,400 kW available in summer), refrigeration COP assumed 2.4 at -15 °C and 3.1 at -5 °C, NGL pump design 20 m³/h. |
| 7 | <a href="assets/cases/fpso_fuel_gas_conditioning.png"><img src="assets/cases/fpso_fuel_gas_conditioning.png" width="860" alt="Aspen HYSYS V11 PFD of fpso_fuel_gas_conditioning.hsc"></a><br>**Fuel gas conditioning with the preheater bypassed** (`fpso_fuel_gas_conditioning.hsc`)<br>High-pressure gas from before dew point control (7,000 kPa, 35 °C, 1,100 kgmole/h) goes through hot water preheater E-400 (outlet 70 °C), pressure control valve PCV-400 (2,800 kPa), fuel gas KO drum V-400, electric superheater E-401 (outlet 60 °C), and on to three gas turbines. Currently the PCV-400 outlet is 47.8 °C (vapour fraction 1.0), V-400 liquid is 0 kg/h and E-401 duty is 196.0 kW. Equipment data: E-401 rated 450 kW (maximum outlet 90 °C), V-400 liquid handling capacity 300 kg/h, total turbine fuel demand about 1,100 kgmole/h (900-1,200). |
| 8 | <a href="assets/cases/ccs_co2_compression.png"><img src="assets/cases/ccs_co2_compression.png" width="860" alt="Aspen HYSYS V11 PFD of ccs_co2_compression.hsc"></a><br>**CO2 compression for CCS in winter** (`ccs_co2_compression.hsc`)<br>Captured CO2 (150 kPa, 40 °C, 125 t/h, 95.5 % CO2 with N2, methane and ethane impurities) is compressed in four stages by K-501 to K-504, passing a seawater cooler (E-501 to E-504) and a KO drum (V-501 to V-503) at each stage, and sent as dense phase at 15,000 kPa. At the design point the E-503 outlet is 30 °C and the fourth-stage suction is 4,720 kPa and 30.0 °C. Equipment conditions: each stage's suction gas must be at least 10 °C above its dew point, V-503 has no design for liquid CO2, K-504 motor 3,000 kW, four-stage total power limit 14,000 kW. |
| 9 | <a href="assets/cases/fsru_regas_recondenser.png"><img src="assets/cases/fsru_regas_recondenser.png" width="860" alt="Aspen HYSYS V11 PFD of fsru_regas_recondenser.hsc"></a><br>**FSRU regasification: night turndown and ship-to-ship transfer** (`fsru_regas_recondenser.hsc`)<br>Cargo LNG 400 t/h (120 kPa, -161.2 °C) → booster pump P-601 → 800 kPa. Cargo BOG 9 t/h (120 kPa, -130 °C, 14 mol% N₂) → compressor K-601 → 800 kPa. Both mix in the recondenser (MIX-601 + V-601), then HP pump P-602 takes it to 9,500 kPa and seawater vaporizer E-601 sends it out at 5 °C. Base: send-out 409 t/h, vent 0 kg/h, P-601 238.4 kW, P-602 2,956.1 kW, K-601 557.2 kW, E-601 75,946.5 kW. Ratings: P-601 400 kW, P-602 3,500 kW, K-601 700 kW, E-601 90 MW. |
| 10 | <a href="assets/cases/saf_hp_lp_flash_dynamics.png"><img src="assets/cases/saf_hp_lp_flash_dynamics.png" width="860" alt="300 s Aspen HYSYS Dynamics transient response of saf_hp_lp_flash_stabilization_dyn.hsc"></a><br>**SAF two-stage flash stabilization (Steady-State + 300 s Dynamics)** (`saf_hp_lp_flash_stabilization_dyn.hsc`)<br>Built from words on v0.10.54 with Peng-Robinson: SAF hydroprocessing effluent (`SAF_Feed`, 50 °C, 4,500 kPa, 1,000 kgmol/h, 79,724.8 kg/h; H2/C1/C3/C6 + C8–C14 paraffins) → inlet valve `VLV-100` (4,000 kPa) → HP separator `V-100` (`H2_Recycle_Gas` 1,918.2 kg/h + `HP_SAF_Liquid` 77,806.6 kg/h) → letdown valve `VLV-101` (450 kPa) → LP stabilizer drum `V-101` (`LP_Fuel_Gas` 489.0 kg/h + `LP_SAF_Liquid`) → product valve `VLV-102` (200 kPa, `SAF_Product` 77,317.7 kg/h, 97.0 wt% recovery). `dynamics_ready=true` and `dynamics_prepare` added overhead gas valves (`V-100-H2_Recycle_Gas-V`, `V-101-LP_Fuel_Gas-V`) and auto level controllers (`LIC-V-100`, `LIC-V-101`), then ran a 300 s transient study in Aspen HYSYS Dynamics. |
| 11 | <a href="assets/cases/guyana_fpso_production.png"><img src="assets/cases/guyana_fpso_production.png" width="860" alt="Aspen HYSYS V11 PFD of guyana_deepwater_fpso_production_v2.hsc after the flowsheet tidy: six subsea lines on the left, separation, gas compression and injection to the right"></a><br>**Deepwater FPSO production facility, after the flowsheet tidy** (`guyana_deepwater_fpso_production.hsc`)<br>From the left: six production lines (subsea flowline FL-* then riser RS-*, each 2,600 kmol/h at 160 bar and 85 °C), production header MIX-100, inlet choke VLV-100 (21 bar), three-phase separators V-100/V-101/V-102 (21, 6 and 1.8 bar, with heaters E-100 to 80 °C and E-101 to 90 °C between them), crude cooler E-102 (45 °C) and export pump P-100. Gas is compressed by K-100 (6.2 bar), K-101 (21 bar) and K-102 (70 bar, 9,917 kW), with a 40 °C cooler and a scrubber after each stage, then TEE-100 splits it into fuel gas and gas injection (K-103 to 180 bar, K-104 to 350 bar). The bottom row is the seawater injection pumps P-101/P-102 (310 bar). The picture is `_v2.hsc` after **Tidy flowsheet** placed the 129 icons in 27 columns, captured in HYSYS V11; units, connections and values did not change. Three values are off: the riser elevation of +1,700 m did not reach the solve (RS-N1 drops only 1.1 bar), TEE-100 splits 50/50, and the seawater flow went in as 100 kmol/h. Case 11 under Details has the full account. TEG dehydration (X-100) was left out so the case would converge. |

### Details

<details>
<summary><b>1. LNG bunkering vessel: tank pressure and the BOG system</b> · What happens to BOG compressor power and cooler duty when the receiving tank pressure rises?</summary>

`lng_bunkering_demo.hsc`

**Situation.** An engineer doing basic design of a 7,500 m³ LNG bunkering vessel faces an owner technical meeting that afternoon. The owner is expected to say that the receiving vessel's tank pressure may run higher than assumed, and to ask how much BOG compressor power and downstream cooler duty rise and whether the current spec holds. The engineer asked for a change trial on a copy, a pressure sweep, a stream table and a one-page memo, and told the agent not to submit any apply request.

**What the agent ran.** 44 HYSYS Companion tool calls, including rejected ones: reading state and structure (`status`, `case_overview`, `problems`, `case_item` x3, `studies_catalog`), drafting and trying the change (`change_request_create` and `change_request_trial`, once each), studies (`study_from_words` x2, `study_create_and_start` x3, `study_get` x27) and exports (`export_streams` x2, `export_study` x1). `change_request_trial` returned only a value preview and did not solve a copy, so the numbers come from copy studies.
- Study 1: sweep of BOG pressure from 101.325 to 401.325 kPa in 5 steps, 6 runs with the base run, 6 converged.
- Study 2: check of the 200 kPa change (matrix), 1 run, converged. The 200 kPa value was a test value picked by the agent, not given by the owner.
- Exports: stream table (xlsx), study results (xlsx).
- The open case was never changed and no apply request was made.

**Results.** Assumptions: compressor suction pressure equals the receiving tank vapour return pressure, piping losses ignored, BOG flow, temperature and the 600 kPa discharge pressure held fixed.

| BOG pressure (kPa) | K-100 power (kW) | E-100 duty (kW) | K-100 discharge temp. (°C) | BOG flow (kg/h) |
|---|---|---|---|---|
| 101.3 (base) | 188.1 | 338.8 | 152.4 | 2,955.6 |
| 176.3 | 123.3 (-34.5 %) | 273.2 (-19.4 %) | 112.0 | 2,955.6 |
| 200.0 (proposed) | 109.3 (-41.9 %) | 258.9 (-23.6 %) | 102.8 | 2,955.6 |
| 251.3 | 84.7 (-55.0 %) | 233.8 (-31.0 %) | 86.4 | 2,955.6 |
| 326.3 | 57.8 (-69.3 %) | 206.0 (-39.2 %) | 67.8 | 2,955.6 |
| 401.3 | 37.4 (-80.1 %) | 184.7 (-45.5 %) | 53.2 | 2,955.6 |

**Interpretation.** In this model a higher suction pressure lowers the compression ratio, so power and cooler duty both fall. At 200 kPa power drops by 78.8 kW and duty by 79.9 kW, so the compression heat that disappears comes straight off the cooler load. With the same BOG flow, a higher tank pressure does not set the design of K-100 or E-100. But the BOG flow is a fixed input, the feed composition is a placeholder (C1/C2/C3/N2 at 25 mol% each) and Terminal_LNG enters as a gas rather than a liquid (pump power 809.9 kW, outlet 458 °C), so these results alone cannot show that the current spec is sufficient. The owner's tank pressure range and return flow, the real composition, and the K-100 rating and efficiency are needed for a recalculation.

</details>

<details>
<summary><b>2. Pipe-to-ship LNG bunkering at 2,000 m³/h</b> · Can BOG compressor K-101 handle a bunkering rate raised from 1,500 to 2,000 m³/h?</summary>

`lng_terminal_pts_bunkering.hsc`

**Situation.** A process engineer at an LNG import terminal is preparing the first pipe-to-ship (PTS) bunkering next month, for a 15,000 TEU LNG-fuelled container ship with a 12,000 m³ fuel tank. The ship operator wants to raise the rate from 1,500 to 2,000 m³/h to shorten the port stay, and bunkering stops when the fuel tank reaches 50 kPag (about 151 kPa). The engineer asked for K-101 load and ship-side vapour generation in numbers, and for studies to pick out which of rate, tank pressure and jetty-line heat ingress matter.

**What the agent ran.** 29 tool calls, including rejected ones: reading (`status` x2, `case_overview`, `problems`, `case_item` x3, `studies_catalog`), the change (`change_request_create` and `change_request_trial`, once each), studies (`study_from_words` x2, `study_create_and_start` x4, `study_get` x8, `study_cancel` x1) and exports (`export_streams` x2, `export_study` x2). The change scaled bunkering flow and displaced ship vapour by 4/3 together. `change_request_trial` returned only a preview, so the numbers come from studies.
- Four studies were started. The first (2 runs, failed because monitors could not be read) and the second (cancelled and re-created) were discarded.
- Result study A: matrix of bunkering rate x jetty heat ingress x ship tank pressure, 14 runs including the base, 11 converged. The 3 runs that changed tank pressure (141 and 151 kPa) failed on a write error.
- Result study B: flash-onset check (rate x ingress), 5 runs, all converged.
- Exports: base stream table (xlsx) and two study result files (xlsx).
- The open case was never changed and no apply request was made.

**Results.** Displaced ship vapour was scaled in proportion to the bunkering rate.

| Case | Jetty-line heat ingress | Ship flash gas (kg/h) | K-101 suction (kg/h) | K-101 power (kW) | vs. rating (flow / power) |
|---|---|---|---|---|---|
| 1,500 m³/h (base) | 95 kW | 0 | 6,400 | 452 | 80 % / 75 % |
| 1,750 m³/h | 95 kW | 0 | 6,800 | 482 | 85 % / 80 % |
| 2,000 m³/h (requested) | 95 kW | 0 | 7,200 | 511 | 90 % / 85 % |
| 2,000 m³/h | 285-665 kW (3-7x) | 0 | 7,200 | 511 | 90 % / 85 % |
| 2,000 m³/h | 950 kW (10x) | 1,343 | 8,543 | 586 | 107 % / 98 % |
| 1,500 m³/h | 665 kW (7x) | 704 | 7,104 | 491 | 89 % / 82 % |
| 1,500 m³/h | 950 kW (10x) | 2,525 | 8,925 | 592 | 112 % / 99 % |
| 1,000 m³/h | 475 kW (5x) | 671 | 6,271 | 430 | 78 % / 72 % |

**Interpretation.** With normal cooldown (95 kW ingress), 2,000 m³/h stays inside the K-101 rating (flow 90 %, power 85 %, 800 kg/h of margin). At about 7 times normal ingress (665 kW) 2,000 m³/h still showed zero flash, but at 10 times (950 kW) both 1,500 and 2,000 m³/h exceeded the 8,000 kg/h rated flow. For the same ingress a lower rate heats each kilogram more and flashes sooner, so the real ingress in the first 30 minutes decides the answer. The memo proposed accepting 2,000 m³/h conditionally (manifold LNG at or below -160.7 °C, K-101 suction at or below 7,600 kg/h) with a staged ramp-up from 1,000 to 1,500 m³/h. Limits: tank pressure was held at 121 kPa, so how fast pressure rises is outside the calculation, and the K-101 efficiency could not be read, so 511 kW needs machine and motor losses added before it is compared with the 600 kW motor.

</details>

<details>
<summary><b>3. ME-GI fuel gas supply system (FGSS)</b> · Do the HP vaporizer and HP pump stay within rating across load when ME-GI fuel gas goes from 45 to 55 °C?</summary>

`megi_fgss.hsc`

**Situation.** An engineer owns the fuel gas supply system (FGSS) of a 15,000 TEU LNG-fuelled container ship with an ME-GI main engine. The engine maker asks to raise the fuel gas temperature at the ME-GI inlet from 45 to 55 °C, and the owner wants evidence that the HP pump and vaporizer stay within rating during long low-load (25-50 % MCR) operation. The engineer asked for a trial of the 55 °C change, a load study at 25, 50, 75 and 100 % MCR, a check of the case's version history, and a stream table and HTML report.

**What the agent ran.** 28 tool calls, including rejected ones: reading (`status`, `case_overview`, `problems`, `versions_list` x2, `case_item` x3, `studies_catalog`), the change (`change_request_create` and `change_request_trial`, once each), studies (`study_from_words` x2, `study_create_and_start` x4, `study_get` x6) and exports (`export_streams` x2, `export_report` x2, `export_study` x1).
- Study 1: sweep of fuel flow proportional to 25, 50, 75 and 100 % MCR at 45 °C, 5 runs with the base run, all 5 converged.
- Study 2: probe of E-201 duty to find the 55 °C condition, 6 runs, 1 converged, 5 failed on a write error.
- For the 55 °C change, `change_request_trial` returned only a preview, and a matrix study was refused because the ME-GI inlet temperature cannot be changed in a study. The 55 °C duty was therefore not computed.
- Exports: stream table (xlsx), case report (html), load study results (xlsx). Nine tool problems are listed as they happened at the end of the memo.
- The open case was never changed and no apply request was made.

**Results.** 45 °C basis; copy study with fuel flow scaled in proportion to MCR.

| Load | Fuel flow (kg/h) | P-202 power (kW) (vs. 300 kW motor) | E-201 duty (kW) (vs. 1,600 kW rating) | vs. 2,000 kg/h minimum flow |
|---|---|---|---|---|
| 25% MCR | 2,100 | 55.14 (18.4 %) | 359.35 (22.5 %) | +100 kg/h (5 %) |
| 50% MCR | 4,200 | 110.29 (36.8 %) | 718.70 (44.9 %) | 2.1x |
| 75% MCR | 6,300 | 165.43 (55.1 %) | 1,078.05 (67.4 %) | 3.15x |
| 100% MCR | 8,400 | 220.58 (73.5 %) | 1,437.39 (89.8 %) | 4.2x |
| 100% MCR, 55 °C | 8,400 | not computed | not computed (judgement open) | - |

**Interpretation.** At 45 °C P-202 sits inside its 300 kW motor at every load, and power and duty scale in direct proportion to flow. E-201 is the concern: at 100 % MCR it already uses 89.8 % of its rating, so whether 55 °C fits in the remaining 162.6 kW (10.2 %) is the key question, and it was not computed this time. At 25 % MCR the fuel flow of 2,100 kg/h is only 100 kg/h (5 %) above the P-202 minimum stable flow, so below that point (about 23.8 % MCR by proportional scaling) minimum-flow recirculation or another operating scheme is needed. The memo's next step is to solve 55 °C directly in HYSYS and, if 100 % MCR exceeds 1,600 kW, review the vaporizer rating or the glycol water conditions. Limits: P-202 efficiency is fixed at 70 % and the K-201 efficiency could not be read.

</details>

<details>
<summary><b>4. TEG dehydration contactor</b> · With hot inlet gas and a lower TEG circulation rate, does dry gas still meet 84 ppmv water?</summary>

`fpso_teg_dehydration.hsc`

**Situation.** A topside process engineer on an FPSO is reviewing the TEG dehydration contactor T-100. Seawater cooler fouling pushes the inlet gas from 30 °C up to 38-40 °C on some days, and the operations team wants to cut TEG circulation by 20-30 % to save regenerator fuel gas. The design basis is dry-gas water at or below 84 ppmv (about 4 lb/MMSCF), and this review covers the contactor only (the regenerator is out of scope).

**What the agent ran.** 23 tool calls, including rejected ones: reading (`status`, `case_overview`, `case_item` x2, `problems`, `studies_catalog`), a dynamics readiness check (`dynamics_readiness` x1, check only, nothing prepared or run), the change (`change_request_create` x2, `change_request_trial` x1), studies (`study_from_words` x2, `study_create_and_start` x2, `study_get` x5) and exports (`export_streams` x2, `export_study` x2). `change_request_trial` returned only a preview, so the water value for the 25 % cut came from a study.
- Test study: 2 runs to check the monitors, both converged.
- Main study: matrix of inlet gas temperature 30, 35, 38 and 40 °C by lean TEG 28, 30, 32, 36 and 40 kgmole/h (70-100 % of design), 21 runs with the base run, all 21 converged.
- Dynamics readiness: the tool's verdict is "cannot prepare" (columns are not yet supported).
- Exports: stream table (xlsx), study results (xlsx and csv).
- The open case was never changed and no apply request was made.

**Results.** Dry gas (OffGas) water in ppmv (H2O mole fraction x 10^6). An asterisk (*) marks a value above the 84 ppmv limit.

| Inlet gas temperature | 28 kgmole/h (70 %) | 30 (75 %) | 32 (80 %) | 36 (90 %) | 40 (100 %, design) |
|---|---|---|---|---|---|
| 30 °C | 65.1 | 65.2 | 65.2 | 65.4 | 65.6 |
| 35 °C | 86.1* | 86.2* | 86.2* | 86.3* | 86.4* |
| 38 °C | 101.4* | 101.4* | 101.4* | 101.4* | 101.5* |
| 40 °C | 112.8* | 112.8* | 112.8* | 112.8* | 112.7* |

TEG 25 % cut (40 to 30 kgmole/h, inlet 30 °C): dry-gas water 65.6 to 65.2 ppmv, rich TEG flow 46.06 to 35.72 kgmole/h.

**Interpretation.** The variable that decides the water limit is inlet gas temperature, not TEG circulation. At 30 °C every rate meets the limit, and from 35 °C every rate exceeds it, so the boundary lies between 30 and 35 °C. At a given temperature the spread between 70 and 100 % circulation is within 0.5 ppmv, so a 25 % cut meets the limit in the model only at 30 °C inlet, and on 38-40 °C days restoring the circulation does not fix it. The memo puts holding the inlet near 30 °C first and suggests trying the circulation cut only at 30 °C inlet, in steps. The limits are clear: every calculation fixed wet-gas water at 1,000 ppmv (in reality saturated water rises with temperature), and the tool could not read the column's stage count or specifications.

</details>

<details>
<summary><b>5. Associated gas compression on an FPSO</b> · Can the plant take more associated gas within compressor driver and cooler limits?</summary>

`fpso_gas_compression.hsc`

**Situation.** A topside process engineer on an FPSO is reviewing the associated gas compression system. In the rainy season seawater warms and the coolers cannot hold the 35 °C design outlet, reaching 40-45 °C, and there is a suspicion that heavier gas has raised compressor load. The engineer asked for a 40 °C cooler outlet change and a study of cooler outlet 30-45 °C against associated gas flow of 80-110 % of design.

**What the agent ran.** 23 tool calls, including rejected ones: reading (`status`, `case_overview`, `problems`, `studies_catalog`), the change (`change_request_create` and `change_request_trial`, once each), studies (`study_from_words` x3, `study_create_and_start` x3, `study_get` x6) and exports (`export_streams` x2, `export_report` x2, `export_study` x1).
- Study 1: associated gas flow 2,400 to 3,300 kgmole/h (80-110 % of design) at a fixed 35 °C cooler outlet, 8 runs with the base run, all 8 converged.
- Study 2: probe that sets cooler duty directly, 1 run, failed on a write error.
- The change tool accepted a cooler outlet temperature, but studies refused to change it, so the 40 °C change and the 30-45 °C axis were not computed. `change_request_trial` also returned only a preview.
- Exports: stream table (xlsx), flow study results (xlsx), case report (html). Eight tool problems are listed in the memo.
- The open case was never changed and no apply request was made.

**Results.** Copy study at a fixed 35 °C cooler outlet. Percentages in brackets are against the 4,500 kW drivers and 9,000 kW cooler rating. Bold marks values over a limit.

| Associated gas (kgmole/h, % of design) | K-100 (kW) | K-101 (kW) | E-101 (kW) | Export gas (kg/h) | Recycle (kg/h) |
|---|---|---|---|---|---|
| 2,400 (80 %) | 3,322 (73.8 %) | 2,950 (65.6 %) | 6,646 (73.8 %) | 57,709 | 32,749 |
| 2,550 (85 %) | 3,530 (78.4 %) | 3,135 (69.7 %) | 7,062 (78.5 %) | 61,322 | 34,786 |
| 2,700 (90 %) | 3,737 (83.0 %) | 3,319 (73.7 %) | 7,476 (83.1 %) | 64,917 | 36,853 |
| 2,850 (95 %) | 3,944 (87.6 %) | 3,502 (77.8 %) | 7,889 (87.7 %) | 68,509 | 38,923 |
| 3,000 (100 %) | 4,153 (92.3 %) | 3,689 (82.0 %) | 8,311 (92.3 %) | 72,159 | 40,904 |
| 3,150 (105 %) | 4,362 (96.9 %) | 3,875 (86.1 %) | 8,731 (97.0 %) | 75,802 | 42,890 |
| 3,300 (110 %) | **4,569 (101.5 %)** | 4,059 (90.2 %) | **9,144 (101.6 %)** | 79,392 | 44,961 |

**Interpretation.** At the design cooling condition (35 °C), both drivers and both coolers are within limits up to 105 % of design, and at 110 % K-100 and E-101 exceed theirs together. Interpolating, both limits are reached near 108 % of design (about 3,250 kgmole/h), which is a reference value only. Even at design flow K-100 and E-101 have only about 8 % margin, so if cooler outlets rise to 40-45 °C in the rainy season the limit could be reached at design flow. The memo recommends keeping hot-season throughput at or below 105 % of design for now, and, since the recycle supplies about one third of K-100 load, studying on a copy whether the V-102 high-pressure condensate can go to a separate treatment instead of back to the first-stage suction. The main limitation is that cooler outlet temperature could not be varied, so the rainy-season operating range cannot be set; compressor efficiency and a recent gas analysis are also needed.

</details>

<details>
<summary><b>6. Hydrocarbon dew point control on an FPSO</b> · Within the 1,400 kW summer chiller capacity, how far must the chiller outlet temperature rise?</summary>

`fpso_dewpoint_control.hsc`

**Situation.** A gas processing engineer on an FPSO is reviewing the export gas hydrocarbon dew point (HCDP) control system. The sales gas contract requires a hydrocarbon dew point at or below 0 °C at transport pressure. A colder chiller outlet makes the dew point safer but raises propane refrigeration compressor power. In summer the available chiller duty is limited to 1,400 kW, and associated gas flow may rise 10 % above the 2,800 kgmole/h design. The engineer asked for a change raising the chiller outlet to -10 °C and a study of chiller outlet -20 to -5 °C against feed flow of 90-110 % of design.

**What the agent ran.** 29 tool calls, including rejected ones: reading (`status` x2, `case_overview`, `problems`, `case_item`, `studies_catalog`), the change (`change_request_create` and `change_request_trial`, once each), studies (`study_from_words` x2, `study_create_and_start` x2, `study_get` x10) and exports (`export_streams` x3, `export_report` x2, `export_study` x2). `change_request_trial` returned only a preview (`solved: false`), so, as the tool advised, the change was run as a study.
- Study 1: trial of the -10 °C change, 2 runs with the base run, both converged.
- Study 2: matrix of chiller outlet -20, -17.5, -15, -12.5, -10, -7.5 and -5 °C by associated gas flow 2,520 to 3,080 kgmole/h (90-110 % of design), 36 runs with the base run, all 36 converged.
- Exports: stream table (xlsx), both study results (xlsx), case report (html).
- The open case was never changed and no apply request was made.

**Results.** Design flow, chiller outlet -15 to -10 °C. The COP at -10 °C was not given, so the memo reports a range between 2.4 and 3.1.

| Item | -15 °C (current) | -10 °C (proposed) | Change |
|---|---|---|---|
| E-301 chiller duty | 1,569.8 kW | 1,169.8 kW | -400.0 kW (-25.5 %) |
| Compressor power (via COP) | 654 kW (COP 2.4) | 377-487 kW (COP 3.1-2.4) | lower |
| E-302 warm-side duty | 1,545.8 kW | 1,450.9 kW | -94.9 kW |
| Sales gas flow | 2,176.8 kgmole/h (43.62 MMSCFD) | 2,286.5 kgmole/h (45.82 MMSCFD) | +109.7 kgmole/h (+5.0 %) |
| Sales gas nC4 mole fraction | 0.0095 | 0.0114 | heavier |
| LTS condensate | 623.2 kgmole/h | 513.5 kgmole/h | -109.7 kgmole/h |
| NGL product | 14,310 kg/h (25.69 m³/h) | 12,240 kg/h (22.04 m³/h) | -2,070 kg/h (-14.5 %) |
| NGL product temperature | -40.9 °C | -34.9 °C | +6.0 °C |

In the study (model E-301 basis) the lowest chiller outlet that keeps the 1,400 kW summer limit at design flow (100 %) is about -12.9 °C (linear interpolation between grid points).

**Interpretation.** Taken at face value, the -15 °C setting cannot process design flow in summer (even 90 % flow needs 1,413 kW), while -10 °C stays inside the limit up to 110 % flow (1,287 kW). But the gas-gas exchanger heat balance does not close: the cold side E-300 removes 1,833.2 kW while the warm side E-302 receives only 1,545.8 kW, a 287.4 kW gap. The memo corrected for this with E-300 + E-301 - E-302 and found that at design flow even -10 °C needs 1,552 kW, over the summer limit, and that about -7 °C would be needed to stay within it. The two views differ enough that modelling the exchanger as one unit and re-solving should come first. The dew point cannot be checked directly with this case: it has no dew point or phase envelope result, the feed composition ends at butane (no C5+), and the contract transport pressure was not given. Raising the chiller temperature makes the sales gas heavier and shrinks the dew point margin. Checking it needs an extended GC analysis, the transport pressure, a cricondentherm calculation and measured HCDP analyzer values.

</details>

<details>
<summary><b>7. Fuel gas conditioning with the preheater bypassed</b> · Can the gas turbines run on fuel gas with the preheater E-400 bypassed?</summary>

`fpso_fuel_gas_conditioning.hsc`

**Situation.** A utilities and power engineer on an FPSO must bypass the fuel gas preheater E-400 for several days because of hot water system maintenance. The gas turbine maker requires the fuel gas to be at least 28 °C above its hydrocarbon dew point, with no liquid ahead of the fuel nozzles. During maintenance, winter seawater can pull the feed gas temperature down to 25 °C. The engineer asked for a no-preheat change, a study of feed gas 25-35 °C against fuel flow of 900-1,200 kgmole/h, and the superheater outlet temperature required.

**What the agent ran.** 50 tool calls, including rejected ones: reading (`status`, `case_overview`, `problems`, `studies_catalog`, `case_item`), the change (`change_request_create` and `change_request_trial`, once each), studies (`study_create_and_start` x3, `study_get` x33) and exports (`export_streams` x2, `export_report` x2, `export_study` x3). `change_request_trial` returned only a preview (`solved: false`), so the numbers come from studies.
- Study 1: check of the no-preheat change (E-400 outlet 35 °C), 2 runs with the base run, both converged.
- Study 2: no preheat, E-401 outlet held at 60 °C, feed gas 25, 28, 31 and 35 °C by fuel 900, 1,000, 1,100 and 1,200 kgmole/h, 16 runs, all 16 converged.
- Study 3: E-401 outlet set to the dew point (KO drum gas temperature) plus 28 °C, rounded up, and re-run, 12 runs, all 12 converged.
- Exports: stream table (xlsx), three study results (xlsx), case report (html).
- The open case was never changed and no apply request was made. The change request (cr-bf2700aa) was trial-only and remains unapplied.

**Results.** No-preheat trial (E-400 outlet = 35 °C, 1,100 kgmole/h, E-401 outlet kept at 60 °C).

| Item | Current (70 °C preheat) | No preheat (35 °C) | Limit |
|---|---|---|---|
| PCV-400 outlet temperature | 47.8 °C | 8.5 °C (vapour fraction 0.986) | - |
| V-400 liquid | 0 kg/h | 688 kg/h (15.2 kgmole/h) | 300 kg/h |
| Gas to turbines | 1,100 kgmole/h | 1,084.8 kgmole/h | - |
| E-401 duty | 196.0 kW | 791.8 kW | 450 kW |
| E-400 duty | 679.4 kW | 5.9 kW | - |

In the operating-range study (16 combinations) KO drum liquid ranged from 563 kg/h (feed 35 °C, 900 kgmole/h) to 2,330 kg/h (25 °C, 1,200 kgmole/h), and E-401 duty at a 60 °C outlet was 648-905 kW, over the 450 kW rating in every case. With the outlet lowered to dew point + 28 °C (31-37 °C), E-401 duty is at most 438.3 kW at 1,100 kgmole/h or less, within rating.

**Interpretation.** The KO drum decides it. In every combination of feed 25-35 °C and fuel 900-1,200 kgmole/h the liquid exceeds the 300 kg/h handling capacity, with a high-level trip risk, so no range for operating without preheat was found in this study. The superheater fits within rating at 1,100 kgmole/h or less if its setpoint is lowered to dew point + 28 °C, but a separate way to handle the KO drum liquid is still required. The memo therefore does not recommend simply bypassing E-400 and asks to look first at a substitute heat source (such as temporary heating) for the maintenance period. Limits: the tool gave no dew point property, so the KO gas temperature stood in for it; the model composition has no C5+ or water; and the bypass was modelled as an E-400 outlet of 35 °C, which leaves the 50 kPa pressure drop in place.

</details>

<details>
<summary><b>8. CO2 compression for CCS in winter</b> · In winter, is it safe if the E-503 outlet falls to 20 °C (no liquid CO2, compressor limits)?</summary>

`ccs_co2_compression.hsc`

**Situation.** A process engineer on a CCS project is reviewing winter operation of a four-stage compression system that sends captured CO2 to a subsea storage pipeline. When seawater drops to 8 °C and the temperature control valve fails to hold, the E-503 outlet can fall to 15-20 °C. The fourth-stage suction (about 4,700 kPa) is near the CO2 critical point, so if it gets too cold, liquid CO2 can form in V-503 and reach the K-504 suction. The engineer asked for a change lowering the E-503 outlet to 20 °C and a study of E-503 outlet 15-35 °C against CO2 flow of 100-140 t/h.

**What the agent ran.** 59 tool calls, including rejected ones: reading (`status`, `case_overview`, `problems`, `studies_catalog`), the change (`change_request_create` and `change_request_trial`, once each), studies (`study_from_words` x1, `study_create_and_start` x2, `study_get` x44) and exports (`export_streams` x2, `export_report` x2, `export_study` x2).
- Change trial: inside `change_request_trial` one copy run converged (it showed only temperature, duty and power, so the same condition was re-checked with a study).
- Study 1: check of E-503 outlet 20 °C (125 t/h), 2 runs with the base run, both converged.
- Study 2: E-503 outlet 15, 20, 25, 30 and 35 °C by CO2 100, 110, 120, 130 and 140 t/h, 26 runs with the base run, all 26 converged (about 80 s per run, about 38 min in total).
- Exports: stream table (xlsx), two study results (xlsx), case report (html).
- The open case was never changed and no apply request was made.

**Results.** E-503 outlet 20 °C change trial (125 t/h, on a copy).

| Item | 30 °C (current) | 20 °C (winter) | Change |
|---|---|---|---|
| V-503 liquid | 0 kg/h | 0 kg/h | none |
| Stage 4 suction temperature / density | 30 °C / 110.97 kg/m³ | 20 °C / 122.41 kg/m³ | density +10.3 % |
| Stage 4 suction dew-point margin | 20.52 °C | 10.52 °C | 0.52 °C above the 10 °C requirement |
| K-504 power | 2,582.6 kW | 2,362.7 kW | -219.9 kW |
| Four-stage total power | 12,922.7 kW | 12,702.9 kW | -219.9 kW |
| E-503 / E-504 duty | 4,797.5 / 8,010.1 kW | 5,317.5 / 7,270.3 kW | E-503 +520 kW |
| Stage 4 discharge temperature | 140.2 °C | 126.3 °C | -13.9 °C |

In the study, the range that meets all of dew-point margin at least 10 °C, K-504 at most 3,000 kW, total at most 14,000 kW and V-503 liquid 0 is E-503 outlet 20 to 35 °C and CO2 flow 100 to 130 t/h (on a 5 °C, 10 t/h grid). The stage 4 suction dew point stayed at 9.48 °C regardless of flow or temperature, and V-503 liquid was 0 kg/h in all 26 runs.

**Interpretation.** In the model, liquid CO2 forms at or below the stage 4 suction dew point of 9.48 °C, but the real lower bound is set by the maker's requirement of at least 10 °C above dew point. The calculated floor is therefore 19.48 °C, and running at 20 °C leaves only 0.52 °C of margin. A case where the TCV fails to hold at 8 °C seawater and the outlet drops to 15-20 °C breaks that requirement. Power falls as the outlet gets colder (about 220 kW per 10 °C at 125 t/h), but what limits winter power is flow, not temperature: at 140 t/h the total exceeds its limit at every temperature. The memo recommends a winter setpoint of 25 °C (15.5 °C dew-point margin), a low-temperature alarm and interlock at 20 °C or above, and CO2 flow of 130 t/h or less. Limits: the composition has no water, so water separation in V-501 to V-503 and hydrates cannot be judged with this model; the property package was not reported; and the compressors use a fixed 78 % adiabatic efficiency with no performance curves, so surge margin is not reflected.

</details>

<details>
<summary><b>9. FSRU regasification: night turndown and ship-to-ship transfer</b> · Can the FSRU turn down and take more BOG without venting from the recondenser?</summary>

`fsru_regas_recondenser.hsc`

**Situation.** An FSRU operations engineer must cut send-out to 100 t/h at night, and BOG rises to 12 t/h during ship-to-ship (STS) cargo transfer. With low send-out and high BOG, the recondenser may not absorb all the BOG and V-601 vents to flare, which is not allowed in normal operation. The candidate fix is raising the recondenser pressure from 800 to 1,000 kPa. The engineer asked for a change trial, a send-out × BOG study, a pressure comparison and a memo, and no apply request.

**What the agent ran.** Reading state and structure (`status`, `case_overview`, `problems`, `case_item` x2, `studies_catalog`), drafting the change and solving it on a copy (`change_request_create`, `change_request_trial` once, with vent and pump power named in `watch`), two studies (`study_create_and_start`) and exports (stream table, two study results, HTML report). The agent waited for each study in the same session with `study_get`.
- Change: cargo LNG 400 to 150 t/h, solved on a copy, converged.
- Study 1: recondenser 800 kPa, LNG 100 to 450 t/h (50 t/h steps) × BOG 6 to 12 t/h, 32 runs, all converged.
- Study 2: recondenser 1,000 kPa, same grid, 32 runs, all converged.
- The open case was never changed and no apply request was made.

**Results.**

| BOG (t/h) | Lowest send-out with zero vent (800 / 1,000 kPa) | K-601 power (kW, 800 / 1,000 kPa) | Recondenser inlet at 100 t/h (°C, 800 / 1,000) |
|---|---|---|---|
| 6 | 106 / 106 t/h | 371.5 / 428.0 | -148.3 / -147.6 |
| 8 | 108 / 108 t/h | 495.3 / 570.6 | -144.6 / -143.7 |
| 10 | 110 / 110 t/h | 619.1 / 713.3 | -141.0 / -140.0 |
| 12 | 112 / 112 t/h | 742.9 / 855.9 | -137.6 / -136.5 |

Night change (LNG 150 t/h): vent 0, send-out 159 t/h, P-601 89.4 kW, P-602 1,178.7 kW, E-601 28,324.2 kW.

**Interpretation.** All 64 runs had zero vent, so the lowest send-out sits at the study's lower bound (LNG 100 t/h) and the effect of 1,000 kPa cannot be told apart in this range. The real limit is the compressor: at 12 t/h BOG, K-601 needs 742.9 kW against its 700 kW rating, and at 1,000 kPa it is over from 10 t/h (713.3 kW). The memo recommends keeping 800 kPa and recalibrating the model against plant vent events before re-evaluating. Limits: V-601 is an adiabatic equilibrium flash with no contact efficiency or heat ingress, and pump and compressor efficiencies are fixed regardless of flow.

</details>

<details>
<summary><b>10. SAF two-stage flash stabilization (Steady-State + 300 s Dynamics)</b> · End-to-end creation from words, Dynamics conversion, and valve/level step transient simulation</summary>

`saf_hp_lp_flash_stabilization_dyn.hsc`

**Situation.** A process engineer wants to test end-to-end Sustainable Aviation Fuel (HEFA/FT C8–C14) modeling in Aspen HYSYS V11 — from natural-language flowsheet creation and steady-state mass balance through automatic Dynamics conversion and a 300-second control-loop disturbance run.

**What the agent ran.** Built on v0.10.54 with explicit owner approval at each HYSYS-mutating gate:
- `new_case_from_words(dynamics_ready=True)` → copy-check converged in 48 s → `request_open_new_case` (owner approved) → `case_overview` verified 0.00 kg/h mass balance closure.
- `dynamics_readiness` confirmed all 9 units ready (`VLV-100`, `VLV-101`, `VLV-102`, two overhead gas valves, `V-100`, `V-101`, `LIC-V-100`, `LIC-V-101`).
- `dynamics_prepare` (owner approved) converted a copy to `saf_hp_lp_flash_stabilization_dyn.hsc` (`PASS`, P/F specs + `LIC-V-100`/`LIC-V-101` auto PID tuning written and readback-verified) → `request_open_dynamics_case` (owner approved).
- `request_dynamics_run` (owner approved) ran 300 s in Aspen HYSYS Dynamics with two scheduled steps: `VLV-100` opening to 60 % at `t = 30 s`, then `LIC-V-100` level setpoint from 50 % to 55 % at `t = 150 s`, recording 8 variables and exporting the 8-panel plot via `dynamics_run_figure`.

**Results.**

| Signal | Initial (`t = 0 s`) | End (`t = 300 s`) | Dynamic behavior |
|---|---:|---:|---|
| `VLV-100 Opening` | 50.0 % | 60.0 % | Stepped at `t = 30 s`; brief pulse in `V-100` pressure, immediately stable at 40.00 bar |
| `LIC-V-100 Output` | 50.0 % | ~32.0 % | Proportional drop to 40 % at `t = 150 s`, integral action reaches ~31.7 % around `t = 270 s` then begins recovery |
| `V-100 Level` | 50.0 % | ~54.0 % | Smooth monotonic rise toward 55 % setpoint with zero overshoot |
| `V-100 Pressure` | 40.00 bar | ~40.17 bar | Gentle +0.17 bar rise as liquid holdup compresses vapor space |
| `V-101 Level` / `Pressure` | 50.0 % / 4.50 bar | ~47.5 % / ~4.27 bar | Downstream LP drum level and pressure dip while HP drum accumulates holdup |
| `LIC-V-101 Output` | 50.0 % | ~38.2 % | Product valve gradually throttles to protect LP drum level |
| `SAF_Product Mass Flow` | 77,318 kg/h | ~56,500 kg/h | Temporary ~27 % dip during HP drum accumulation before settling back |

**Interpretation.** The entire workflow from natural-language description to converged steady-state mass balance (97.0 wt% SAF recovery), automated Dynamics preparation, and 300-second closed-loop PID transient response ran smoothly end to end. Scope note: automatic `dynamics_prepare` currently covers valve and separator trains (adding coolers, compressors, or columns requires manual Dynamics setup).

</details>

<details>
<summary><b>11. Deepwater FPSO production facility: built from words, then tidied</b> · Can a whole deepwater FPSO be built from words with public data, and its PFD tidied?</summary>

`guyana_deepwater_fpso_production.hsc` (after the tidy, `guyana_deepwater_fpso_production_v2.hsc`)

**Situation.** The request was one case covering the whole facility, from the seabed to the topsides, based on public data for a deepwater FPSO (Liza Unity class: 220,000 bopd oil, 400 MMscfd gas, 250,000 bwpd water injection, about 1,700 m water depth, six 12-inch production lines with steel lazy-wave risers). The subsea pipes were to be close to real dimensions, and the PFD was to be tidied at the end.

**Design input.**
- Fluid: Peng-Robinson, 16 components (N2, CO2, C1 to C10, n-C15, n-C20, H2O). A 31.9 API crude with about 26 mol% produced water.
- Subsea: six production lines from three drill centres, each 2,600 kmol/h at 160 bar and 85 °C. Flowlines of 3,600 to 6,600 m (elevation +50 to +150 m), then risers of 2,700 m (elevation +1,700 m). Every pipe has 0.273 m inside diameter, 0.3238 m outside diameter, 0.000046 m roughness and 10 segments.
- Topsides: inlet choke to 21 bar, three three-phase separator stages (21, 6 and 1.8 bar), crude cooling to 45 °C and an export pump to 4 bar, three gas compression stages (6.2, 21 and 70 bar, each with a 40 °C cooler and a scrubber), a fuel gas split, two gas injection stages (180 and 350 bar) and seawater injection at 310 bar.

**What the agent ran.** `new_case_from_words` made the draft; the agent answered the app's questions with `new_case_answer` and revised the draft a few times with `new_case_revise`. Once the copy solve converged it filed `request_open_new_case`, and a person approved it in the app. It then previewed the new layout with `pfd_tidy_preview` and filed `request_pfd_tidy`, approved the same way. Finally it tried to fix the riser elevation and the TEE-100 split with `change_request_create` and `change_request_trial`.
- Component splitter X-100, standing in for TEG dehydration, kept the copy check from finishing, so it was removed and the V-105 gas goes straight to TEE-100.
- The tidy placed 129 icons in 27 columns and saved a new version file, `_v2.hsc`. The HYSYS process (PID) stayed the same.

**Results.**

| Point | Pressure | Temperature | Flow | Note |
|---|---:|---:|---:|---|
| One production line, inlet | 160 bar | 85 °C | 163.1 t/h | vapour fraction 0.098 |
| Six flowline outlets | 157.3 to 158.6 bar | 85.0 °C | 163.1 t/h per line | vapour fraction 0.10 to 0.11 |
| Six riser outlets | 156.2 to 157.5 bar | 85.0 °C | 978.5 t/h in total | |
| HP separator V-100 | 21 bar | 77.7 °C | gas 146.0, oil 762.4, water 70.1 t/h | |
| Stabilised crude (P-100 outlet) | 4 bar | 45.1 °C | 733.0 t/h | E-102 duty 19,655 kW |
| Produced water (MIX-101) | 1.8 bar | 78.1 °C | 70.1 t/h | |
| Main compressor K-102 | 70 bar | 179.5 °C | 162.9 t/h | 9,917 kW |
| Gas injection K-103 → K-104 | 180 → 350 bar | 119.8 / 83.5 °C | 75.5 t/h | 2,824 kW, 1,879 kW |

**Interpretation.** A 42-unit case with six subsea lines, three separation stages, gas compression and injection was built from words and converged. After the tidy the production lines stand in a column on the left, and separation and compression run in one line to the right, so the PFD reads in process order. Three values need fixing before the numbers can feed a design review.
- The riser elevation of +1,700 m did not reach the solve. Each riser loses about 1.1 bar, while the hydrostatic head alone, at a mixture density of 545 kg/m³, is about 90 bar. A change request could not set pipe elevation either.
- TEE-100 splits 50/50, so fuel gas is 75.5 t/h against a design of 4 % (about 6.0 t/h). A change request for the ratio was stopped in the copy trial.
- Seawater injection went in as 100 kmol/h (1.8 t/h) instead of 1,650 m³/h, and the product names (Stabilised Crude, Gas Injection, Water Injection) became default names such as `P-100-Out`.
- The pipes are adiabatic, because no ambient temperature or heat transfer coefficient was given.

</details>

## Install and update

1. Download `HYSYSCompanion_Native_Setup_<version>.exe` from the [release page](https://github.com/wjgoarxiv/hysys-companion-releases/releases/latest).
2. Compare the file's SHA-256 with the value on the release page.

   ```powershell
   Get-FileHash -Algorithm SHA256 `
     .\HYSYSCompanion_Native_Setup_<version>.exe
   ```

3. Run the installer.

**Update**: check for a new version in Settings > Updates. Downloading and installing start only when you press the button, and installing requires the downloaded file's checksum to match. From v0.10.39 the in-app install also requires the `.sig` signature published with the release.

**Use from AI coding tools**: to use this app's engine from Claude Code, Codex, Grok, OpenCode, pi, Hermes or Antigravity, install the app, then the [HYSYS Companion plugin](https://github.com/wjgoarxiv/hysys-companion-plugin).

The name and logo policy is in [TRADEMARK.md](TRADEMARK.md).

## Requirements

- Windows 10 or 11
- Aspen HYSYS, installed
- Microsoft Edge WebView2
- AI features inside the app run on the account you connect in Settings > AI accounts. ChatGPT and xAI Grok connect by sign-in. Using an outside AI tool through Agent Link needs no AI account in the app.

The installer carries what the app needs. You do not need to install Python separately.

## FAQ

<details>
<summary>Does my case file change right away?</summary>

No. Nothing changes before you approve. A value change is previewed first, applied only after you approve, and can be undone. A structural change keeps the original and writes a new `_vN.hsc` file.
</details>

<details>
<summary>Do I have to start HYSYS first?</summary>

If HYSYS is off, the app can start it for you and connects automatically. A HYSYS you started yourself cannot be used by the app; if the case check is blocked, the app tells you to close that HYSYS first.
</details>

<details>
<summary>Can I use it without an AI account in the app?</summary>

Yes. Start from a template, or connect an outside AI tool such as Claude Code through Agent Link. If HYSYS is off, say "Start HYSYS" first. Then try these.

| Try | Paste this |
|---|---|
| Check the connection | With HYSYS Companion, tell me which case is open and whether it solved. |
| A new case (no AI in the app) | Build a new case with HYSYS Companion. Take 1,000 kgmole/h of gas, 90 mol% methane and 10 mol% ethane, at 80 °C and 3,000 kPa, and cool it to 35 °C in a cooler with a 50 kPa pressure drop. Use Peng-Robinson, and name the feed stream Feed and the cooler E-100. If it converges on a copy, ask for approval to open it. |
| Change a value | In the open case, set the Feed temperature to 90 °C. Solve it on a copy first and show me what moved, then ask for approval to apply it once I agree. |
| Add a unit | Put a valve VLV-100 with a 50 kPa pressure drop after E-100. Check that it converges on a copy first. |
| Undo | Undo the change you just applied. |
</details>

<details>
<summary>AI will not connect on a company network.</summary>

In Settings > Network you can choose automatic, manual or direct proxy handling. The connection test and re-detect buttons let you retry.
</details>

<details>
<summary>What if something goes wrong?</summary>

Save diagnostics from Settings and report it in this repository's [Issues](https://github.com/wjgoarxiv/hysys-companion-releases/issues). Keys are removed before saving; file paths stay, so check the file first.
</details>

<details>
<summary>What changed in each version?</summary>

Each version's changes are listed on the [release page](https://github.com/wjgoarxiv/hysys-companion-releases/releases).
</details>

<details>
<summary>How can I contribute or report a security problem?</summary>

See [CONTRIBUTING.md](CONTRIBUTING.md) for bug reports, feature ideas and tutorial fixes. Report security problems through the private form in [SECURITY.md](SECURITY.md), not a public issue. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md). The license is the [Apache License 2.0](LICENSE); the name and logo follow [TRADEMARK.md](TRADEMARK.md).
</details>

<br>

<p align="center">
  <a href="#ko">한국어</a> · <a href="#en">English</a> · <a href="https://github.com/wjgoarxiv/hysys-companion-releases/releases/latest">Download</a> · <a href="https://github.com/wjgoarxiv/hysys-companion-releases/releases">Releases</a> · <a href="https://github.com/wjgoarxiv/hysys-companion-releases/issues">Issues</a> · <a href="CONTRIBUTING.md">Contributing</a> · <a href="SECURITY.md">Security</a> · <a href="CODE_OF_CONDUCT.md">Code of Conduct</a> · <a href="LICENSE">License</a>
</p>

<p align="center">
  <sub>이 저장소의 내용은 <a href="LICENSE">Apache License 2.0</a>으로 배포돼요. · The contents of this repository are licensed under the <a href="LICENSE">Apache License 2.0</a>.</sub>
</p>

<p align="center">
  <sub>Designed by</sub><br>
  <a href="https://github.com/wjgoarxiv">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/woojin-go-lockup-dark.svg">
      <img src="assets/woojin-go-lockup-light.svg" width="140" alt="WOOJIN GO">
    </picture>
  </a><br>
  <sub><a href="https://github.com/wjgoarxiv">github.com/wjgoarxiv</a></sub>
</p>
