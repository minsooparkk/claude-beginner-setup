# Claude 초심자 사전 설정

Claude Code를 처음 쓰는 분이 Windows 노트북에 실습 환경을 한 번에 갖출 수 있게 정리한 안내 파일입니다. 회계와 세무 실무 강의의 사전 준비용으로 만들었습니다.

## 쓰는 법

1. https://claude.com/download 에서 Claude 데스크톱 앱을 받아 설치하고 로그인합니다.
2. 앱 위쪽의 Code(코드) 탭을 엽니다. Code 탭은 Claude 유료 플랜(Pro 이상)이 있어야 열립니다.
3. 이 저장소의 `claude-code-setup.md`를 내려받아 Code 탭에 첨부하고 "이 파일대로 진행해 줘"라고 보냅니다.
4. Claude가 이미 있는 것은 건너뛰고 없는 것만 설치한 뒤 마지막에 결과 표를 보여 줍니다. 표에 ❌ 줄이 없으면 끝입니다.

## 데스크톱 앱 설정

Claude Code를 오래 돌려 두거나 휴대폰으로 이어서 쓰려면 앱 설정에서 켜 둘 항목이 있습니다. 그림과 주의할 점은 `claude-desktop-settings.md`에 있습니다: 권한 우회 모드 허용, Remote Control, 절전 모드 방지, 동적 워크플로.

## 설치되는 것

- Git, Python 3.14, Node.js LTS: winget으로 설치
- 엑셀과 PDF 작업용 Python 패키지: pandas, openpyxl, xlrd, pdfplumber, python-docx, python-pptx, matplotlib
- Aside CLI: Claude가 로그인된 내 Aside 브라우저를 움직이게 하는 도구입니다. Aside 브라우저 앱은 https://aside.com/download 에서 사람이 먼저 설치합니다.

## 알아 둘 것

- Windows 10(22H2 이상) 또는 11 기준입니다. Mac은 부록의 공식 주소를 따릅니다.
- 회사 노트북이라 설치가 막히면 파일 1번 표를 IT 담당자에게 전달해 설치를 요청하시면 됩니다.
- 공인인증서 비밀번호, 주민등록번호 같은 민감정보는 AI에 알려 주지 않습니다. 신고 제출이나 송금 같은 마지막 버튼은 사람이 누릅니다.

## 확인한 출처 (2026-12-13)

- winget 공식 패키지 목록(Git.Git, Python.Python.3.14, OpenJS.NodeJS.LTS)
- Python Windows 공식 안내: https://docs.python.org/3/using/windows.html
- Aside CLI 공식 안내: https://docs.aside.com/help/developers
- Claude 파일 만들기와 편집 도움말: https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude

## 만든 사람

박민수 공인회계사
