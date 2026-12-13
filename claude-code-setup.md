# Claude 초심자를 위한 Claude Code 첫 설치 안내 (Windows)

> **사용법**
> 이 파일 전체를 Claude 데스크톱 앱의 **코드(Code) 탭**에 그대로 붙여 넣거나,
> 파일을 첨부하고 **"이 파일대로 진행해 줘"** 라고 입력하세요.
> 나머지는 Claude가 알아서 확인·설치하고, 끝나면 버전을 표로 보여 줍니다.
>
> ※ 붙여 넣으면 아래 프로그램들의 라이선스에 동의하고 설치하는 것으로 진행됩니다.

---

## 1. 설치하는 것

### 프로그램

| 프로그램 | 하는 일 | 회계 업무에서는 |
|---|---|---|
| **Git** | 변경 이력 · 되돌리기 | 결산 자동화 파일을 잘못 고쳤을 때 어제 상태로 복구 |
| **Python** | 엑셀 · 데이터 계산 | 분개장 집계, 계정별 원장 대사, 시산표 검증 |
| **Node.js** | 커넥터 · 도구 실행 | 외부 서비스와 연결하는 도구(MCP 커넥터) 실행 |
| **Aside CLI** | Claude가 웹브라우저를 직접 조작 | DART 감사보고서 찾기, 홈택스·은행 화면 조회, 웹 자료 내려받기 |

> Aside CLI는 aside.com **Aside 브라우저**(로그인된 내 브라우저)를 Claude가 명령으로 움직이게 해 주는 도구입니다. Aside 브라우저 앱이 먼저 설치되어 있어야 합니다.

### Python 패키지

| 패키지 | 구분 | 용도 |
|---|---|---|
| pandas | 필수 | 표 데이터 집계·피벗·대사 |
| openpyxl | 필수 | .xlsx 엑셀 읽기·쓰기, 서식·수식 |
| xlrd | 권장 | 예전 형식 .xls 엑셀 읽기 |
| pdfplumber | 권장 | PDF 속 표(통장 거래내역, 세금계산서 등) 추출 |
| python-docx | 권장 | 워드 문서 만들기 |
| python-pptx | 권장 | PPT 만들기 |
| matplotlib | 권장 | 그래프·차트 |

## 2. 시작 전 확인 (사람이 할 일)

- Windows 10(22H2 이상) 또는 11, 인터넷 연결 (Aside 공식 요구 사양)
- 설치 중 **"이 앱이 디바이스를 변경하도록 허용하시겠어요?"** 창이 뜨면 **[예]** 클릭
- **Aside 브라우저**를 https://aside.com/download 에서 내려받아(Windows는 `AsideInstaller-…-win-x64.exe`) 설치하고 로그인해 두기 (Aside CLI가 이 브라우저에 연결됩니다). 이 설치는 사람이 직접 합니다.
- 회사 PC라 설치가 막혀 있다면, 이 문서의 1번 표를 IT 담당자에게 전달해 설치를 요청하세요

---

## 3. Claude에게 주는 지시 (여기부터 Claude가 실행)

### 진행 규칙
- 사용자는 **Claude Code 를 처음 쓰는 사람**입니다(회계·세무 실무자가 많습니다). 전문용어는 쉬운 말로 풀어서 설명하세요.
- 명령은 **PowerShell 기준**입니다. 현재 셸이 Bash라면 `powershell.exe -NoProfile -Command '...'` 처럼 **작은따옴표**로 감싸서 실행하세요. 큰따옴표로 감싸면 Bash가 `$env:Path`, `$f` 같은 `$` 변수를 먼저 바꿔 버려 명령이 깨집니다. 명령이 길거나 `$`가 많으면 .ps1 파일로 저장해 `powershell.exe -NoProfile -ExecutionPolicy Bypass -File 파일경로` 로 실행하세요.
- **Aside 브라우저는 Claude가 설치하지 않습니다.** 받는 곳은 https://aside.com/download 하나뿐이고(만든 회사: AT YOUR SIDE INC), winget·npm·pip·choco 목록에는 없습니다. winget·npm·pip·choco에서 "aside"를 검색하거나 이름이 비슷한 프로그램을 설치하지 마세요. 브라우저가 없으면 사용자에게 위 주소에서 설치하라고 안내만 하고 나머지 단계는 계속 진행하세요.
- **이미 설치된 것은 다시 설치하지 마세요.**
- 각 단계가 끝나면 결과를 한 줄로 알려 주세요.
- 오류가 나면 같은 명령을 반복하지 말고, 멈춰서 원인과 해결 방법을 쉬운 말로 설명하세요.

### 1단계. 현재 상태 확인
```powershell
winget --version
git --version
py --version
python --version
node --version
npm --version
aside --version
```
- `python`을 입력했을 때 Microsoft Store가 열리거나 "Python was not found"가 나오면 **미설치**로 판단합니다.
- `winget` 자체가 없으면 설치를 진행하지 말고, 5번 "자주 막히는 곳"의 해결 방법을 안내하세요.

### 2단계. 없는 것만 winget으로 설치
```powershell
winget install --id Git.Git -e --source winget --accept-package-agreements --accept-source-agreements
winget install --id Python.Python.3.14 -e --source winget --accept-package-agreements --accept-source-agreements
winget install --id OpenJS.NodeJS.LTS -e --source winget --accept-package-agreements --accept-source-agreements
```
- Python 3.14를 찾지 못하면 `Python.Python.3.13` 으로 바꿔 그 줄만 다시 실행하세요.
- 참고: Python 공식 문서는 Windows 에서 새 방식인 'Python install manager' 를 권하고, 예전 설치 파일과 `py` 런처를 지원 중단 예정(deprecated)으로 두었습니다. 위 winget 명령(3.14 설치 파일)은 2026년 12월 현재 정상 배포되고 `py` 런처도 함께 설치되므로 그대로 씁니다. 3.14 는 엑셀용 패키지(pandas, matplotlib)의 Windows 설치 파일이 모두 나와 있는 판입니다.

Aside CLI는 Aside 공식 설치 스크립트로 설치합니다(winget 목록에 없음). `aside --version` 이 이미 나오면 건너뜁니다.
이 스크립트는 자기 서명을 확인하므로 **파일로 저장한 뒤 실행**해야 합니다. `irm … | iex` 로 바로 실행하면 "Download and run the signed Windows installer as a file." 오류로 멈춥니다.
```powershell
$ErrorActionPreference = 'Stop'
$ProgressPreference = 'SilentlyContinue'
$installer = Join-Path $env:TEMP 'aside-install.ps1'
$publisher = 'CN=AT YOUR SIDE INC, O=AT YOUR SIDE INC, L=San Francisco, S=California, C=US'
Invoke-WebRequest -UseBasicParsing -Uri https://releases.aside.com/install.ps1 -OutFile $installer
$signature = Get-AuthenticodeSignature -LiteralPath $installer
if ($signature.Status -ne 'Valid' -or $null -eq $signature.SignerCertificate -or $signature.SignerCertificate.Subject -ne $publisher -or $null -eq $signature.TimeStamperCertificate) {
  throw "Aside CLI installer signature verification failed ($($signature.Status): $($signature.StatusMessage))."
}
powershell.exe -NoLogo -NoProfile -ExecutionPolicy Bypass -File $installer
```
- 위 명령은 Aside 공식 개발 문서(docs.aside.com/help/developers)의 Windows 설치 명령 그대로입니다. 설치 파일의 서명(AT YOUR SIDE INC)을 먼저 확인하고, 맞을 때만 실행합니다.
- Aside 브라우저 앱의 **설정 → Developers** 에서도 CLI 를 설치·업데이트할 수 있습니다. 명령이 막히면 사용자에게 이 메뉴를 안내하세요.
- 회사 PC에서 서명 확인이 `UnknownError` 로 실패하면, IT 담당자에게 `Microsoft Identity Verification Root Certificate Authority 2020` 인증서를 '신뢰할 수 있는 루트 인증 기관'에 추가해 달라고 요청하도록 안내하세요.
- 설치 위치는 `%LOCALAPPDATA%\Aside\CLI` 이고 관리자 권한이 필요 없습니다.
- 설치 스크립트가 실패하면 다른 설치 방법(winget·npm 등)을 찾지 말고, 오류 문구를 그대로 사용자에게 보여 주세요.
- 이미 설치되어 있는데 버전이 오래됐다면 `aside update` 로 올립니다.

### 3단계. 새로 설치한 프로그램 인식시키기
```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
```
- 이 명령은 같은 PowerShell 창(같은 명령 호출) 안에서만 효과가 있습니다. Claude가 명령마다 새 셸을 여는 경우에는 이 줄을 확인 명령 앞에 함께 붙여 실행하거나, 전체 경로로 확인하세요(예: `& "$env:LOCALAPPDATA\Aside\CLI\current\aside.exe" --version`).
- 그래도 `git`, `py`, `node`, `aside`가 인식되지 않으면, 사용자에게 **Claude 앱을 완전히 닫았다가 다시 열고** 이 파일을 다시 붙여 넣도록 안내하세요. (이미 설치된 것은 건너뛰므로 처음부터 다시 해도 괜찮습니다.)

### 4단계. Python 패키지 설치
```powershell
py -m pip install --upgrade pip
py -m pip install pandas openpyxl
py -m pip install xlrd pdfplumber python-docx python-pptx matplotlib
```
- `py`가 없으면 `python -m pip` 으로 바꿔 실행하세요.

### 5단계. Git 기본 설정 (처음 한 번)
사용자에게 **이름과 이메일**을 물어본 뒤 설정하세요.
```powershell
git config --global user.name "사용자 이름"
git config --global user.email "사용자 이메일"
git config --global core.quotepath false
```
- `core.quotepath false` 는 한글 파일명이 깨져 보이지 않게 하는 설정입니다.

### 6단계. Aside 브라우저 연결 확인
```powershell
aside account list
```
- 계정이 보이면(`*` 표시가 지금 쓰는 계정) 연결된 것입니다.
- 로그인하라는 안내가 나오면 `aside login` 을 실행하고, **`Signed in as ...` 가 나올 때까지 그 명령을 끄지 마세요.** 화면에 나온 8자리 코드를 사용자에게 알려 주고, 사용자가 Aside 브라우저의 **설정 → Devices** 에서 그 코드를 승인하면 연결됩니다. 코드 승인은 사용자가 직접 합니다.
- `Cannot open Windows installation key aside.install.sig` 오류가 나오면 다른 Windows 사용자(관리자 권한 창 포함)로 실행한 것입니다. 키를 지우거나 Aside 를 다시 설치하지 말고, Aside 를 쓰는 같은 사용자로 관리자 권한 없이 다시 실행하세요.
- Aside 브라우저 앱이 없다는 오류가 나오면 2번 "시작 전 확인"의 Aside 설치를 안내하고, 나머지 단계는 계속 진행하세요.

이어서 Claude Code 가 Aside 를 언제 어떻게 부를지 알려 주는 공식 스킬을 설치합니다.
```powershell
aside skills install --target claude-code
aside guide
```
- `aside guide` 는 사용 안내를 보여 주는 명령입니다(연결 확인용이 아닙니다).

### 7단계. 최종 확인
```powershell
git --version
py --version
node --version
npm --version
aside --version
py -m pip show pandas openpyxl xlrd pdfplumber python-docx python-pptx matplotlib | Select-String "^(Name|Version):"
```

### 8단계. 결과를 표로 보고
아래 형식으로 보여 주세요.

| 항목 | 상태 | 버전 | 비고 |
|---|---|---|---|
| Git | ✅ 기존 설치 / 🆕 새로 설치 / ❌ 실패 | | |
| Python | | | |
| Node.js | | | |
| npm | | | |
| Aside CLI | | | 브라우저 연결 여부 |
| pandas | | | |
| openpyxl | | | |
| xlrd | | | |
| pdfplumber | | | |
| python-docx | | | |
| python-pptx | | | |
| matplotlib | | | |

표 아래에 ❌가 있다면 해결 방법을, 모두 정상이라면 아래 4번의 요청 예시 중 하나를 바로 해 보자고 안내하세요.

---

## 4. 설치 후: 엑셀 · 워드 · PPT · PDF는 말하면 만듭니다

예시 요청:
- "이 분개장 엑셀로 **계정과목별 합계표** 만들어 줘"
- "시산표 **차변·대변 합계가 맞는지** 검증해 줘"
- "PDF 통장 거래내역을 **엑셀로 바꿔** 줘"
- "거래처별 매출을 집계해서 **PPT 3장**으로 요약해 줘"
- "이 결산 폴더를 **Git으로 이력 관리** 시작해 줘"
- "Aside로 **DART에서 ○○회사 감사보고서**를 찾아서 내려받아 줘"

**안 되면** → Claude 앱 **설정의 Capabilities** 에서 **코드 실행과 파일 생성(Code execution and file creation)** 이 켜져 있는지 확인하세요. 새 설정 화면에서는 이름이 **파일 만들기·편집(Create and edit files)** 입니다.

## 5. 자주 막히는 곳

| 증상 | 해결 |
|---|---|
| `winget`을 찾을 수 없음 | Microsoft Store에서 **"앱 설치 관리자(App Installer)"** 를 설치·업데이트 |
| 설치는 됐는데 `git`/`py`/`node`/`aside`를 인식 못 함 | Claude 앱을 완전히 종료 후 다시 열기 |
| `aside` 가 브라우저에 연결하지 못함 | Aside 브라우저 앱을 켜고 로그인한 뒤 `aside login` 으로 다시 연결(설정 → Devices 에서 코드 승인) |
| `Cannot open Windows installation key aside.install.sig` | 다른 사용자·관리자 권한으로 실행한 것. 키를 지우거나 재설치하지 말고 같은 사용자로 다시 실행 |
| 설치 서명 확인이 `UnknownError` | 회사 PC 보안 설정. IT 담당자에게 Microsoft Identity Verification Root CA 2020 인증서 추가 요청 |
| `aside guide` 가 없는 명령이라고 나옴 | CLI가 오래된 것이므로 `aside update` 실행 |
| `python` 입력 시 Microsoft Store가 열림 | `py` 를 사용하거나, Windows 설정 → 앱 → 고급 앱 설정 → **앱 실행 별칭**에서 python.exe·python3.exe 끄기 |
| 회사 보안 프로그램이 설치를 차단 | IT 담당자에게 1번 표를 전달해 설치 요청 |
| pip 설치 중 SSL·프록시 오류 | 회사망 보안 설정 문제일 가능성. IT팀 문의 또는 다른 네트워크에서 재시도 |
| 한글 파일명이 `\354\235...` 처럼 보임 | `git config --global core.quotepath false` |

## 6. 안전 수칙

- **원본은 지키기**: "원본은 건드리지 말고 사본으로 작업해 줘"라고 요청하세요.
- **민감정보 주의**: 주민등록번호·계좌번호가 들어 있는 파일은 필요한 열만 남기고 작업하세요.
- **결과는 검증 후 사용**: 합계 대사, 샘플 몇 건 직접 확인은 사람이 마지막에 하세요.
- **브라우저 작업은 조회까지**: Aside는 내가 로그인한 계정으로 움직입니다. 송금·신고 제출·메일 발송 같은 마지막 버튼은 사람이 직접 누르세요.

## 부록. 직접 내려받고 싶을 때 (공식 사이트)

- Git: https://git-scm.com/download/win
- Python: https://www.python.org/downloads/windows/ 에서 원하는 버전 아래의 **Windows installer (64-bit)** (설치 첫 화면에서 **"Add python.exe to PATH"** 체크). python.org 첫 화면의 큰 버튼은 이제 'Python install manager' 이고, 그 방식은 이 체크 상자가 없습니다.
- Node.js: https://nodejs.org/ (**LTS** 버전 선택)
- Aside 브라우저: https://aside.com/download (CLI는 브라우저 설치 뒤 3번의 2단계 명령, 또는 앱의 설정 → Developers 에서 설치)
- Aside CLI 공식 안내: https://docs.aside.com/help/developers (Mac 은 터미널에서 `curl -fsSL https://releases.aside.com/install.sh | bash`)

