# novelClip Windows 배포 안내 (v14)

최신 소스: `/mnt/project-files/novelClip_v14.tcl`
- v3: v2(Windows 멈춤 수정) + 리눅스 보완. 소스 표시 `[v3]`
- v4: v3 + 배포용 변경 (콘솔 exe, 기록 제한, OAuth 분리). 표시 `[v3-deploy]`, 차이는 `deploy/novelClip_v3_to_v4.diff`
- v5: v4 + 사용자 요청 (암호 5회 실패 시 삭제 유지, 메인 창 "항상 위", 상용문구 다중 선택). 표시 `[v5]`, 차이는 `deploy/novelClip_v4_to_v5.diff`
- v6: v5 + Windows 캡처 자동저장 실패 대응. 표시 `[v6]`, 차이는 `deploy/novelClip_v5_to_v6.diff`
- v7: v6 + 캡처 저장/복원을 PowerShell 없이 TWAPI로 처리. 표시 `[v7]`, 차이는 `deploy/novelClip_v6_to_v7.diff`
- v8: v7 + 캡처 파일 일련번호 한 자리 (`sshot_YYYYMMDD_HHMM_1.png`). 표시 `[v8]`, 차이는 `deploy/novelClip_v7_to_v8.diff`
- v9: v8 + 메인 창 폭을 양쪽 버튼 줄이 다 보이게 자동 조정, "전체 삭제" 버튼은 창이 좁아도 잘리지 않음. 표시 `[v9]`, 차이는 `deploy/novelClip_v8_to_v9.diff`
- v10: v9 + OAuth 정보를 exe 안에서 먼저 읽음 (일반 사용자는 exe만 받으면 됨). 표시 `[v10]`, 차이는 `deploy/novelClip_v9_to_v10.diff`
- v11: v10 + exe에 묶인 json 이름이 달라도(client_secret_*.json) 인식, build_win.bat이 json을 자동으로 찾고 exe 안에 들어갔는지 확인. 표시 `[v11]`, 차이는 `deploy/novelClip_v10_to_v11.diff`
- v12: v11 + OAuth 파일을 못 쓴 이유를 후보마다 로그에 남김, 로그인 토큰 파일을 잘못 넣으면 알아보고 build_win.bat이 빌드를 막음. 표시 `[v12]`, 차이는 `deploy/novelClip_v11_to_v12.diff`
- v13: v12 + 상용문구 창 Ctrl+F 검색. 표시 `[v13]`, 차이는 `deploy/novelClip_v12_to_v13.diff`
- v14: v13 + 클립보드 매니저를 최소화해도 상용문구창은 그대로 남음 (상용문구창이 독립 창이 되어 작업표시줄에 따로 보임). 표시 `[v14]`, 차이는 `deploy/novelClip_v13_to_v14.diff`

## 1. 폴더 구성

| 파일 | 용도 |
|---|---|
| `../novelClip_v14.tcl` | 소스 하나로 GUI exe, 콘솔 exe, 리눅스 실행 모두 사용 |
| `novelClip_v3_to_v4.diff`, `novelClip_v4_to_v5.diff`, `novelClip_v5_to_v6.diff`, `novelClip_v6_to_v7.diff`, `novelClip_v7_to_v8.diff`, `novelClip_v8_to_v9.diff`, `novelClip_v9_to_v10.diff`, `novelClip_v10_to_v11.diff`, `novelClip_v11_to_v12.diff`, `novelClip_v12_to_v13.diff`, `novelClip_v13_to_v14.diff` | 단계별 변경점 (다른 작업과 합칠 때 사용) |
| `build_win.bat` | Windows에서 exe 두 개 빌드 |
| `build_cross_linux.sh` | 리눅스에서 Windows exe 두 개 교차 빌드 (`-w` 옵션) |
| `novelClip_oauth.example.json` | Google OAuth 설정 파일 예시 |

## 2. exe를 두 개 만드는 이유

freewrap으로 만든 GUI exe(`freewrap.exe`)는 Windows의 "GUI 프로그램"이라서 명령 프롬프트에 아무것도 출력하지 못합니다. 그래서 `novelClip.exe -p` 는 결과가 사라집니다.
`freewrapTCLSH.exe` 로 감싸면 "콘솔 프로그램"이 되어 표준 입출력이 정상 동작합니다. 대신 Tk가 들어 있지 않습니다.

v4부터 소스는 Tk가 없으면 자동으로 콘솔 모드로 동작하도록 바꿨습니다.

- `novelClip.exe` (freewrap): 기존과 같은 GUI. 더블클릭용.
- `novelClipc.exe` (freewrapTCLSH): `-c`, `-p`, `-sc`, `-sp`, `-u` 전용. 옵션 없이 실행하면 사용법을 보여 주고 끝납니다.

콘솔 exe의 시스템 클립보드 접근 순서:
1. freewrap에 들어 있는 TWAPI (`twapi::read_clipboard_text` / `write_clipboard_text`). freewrap 6.73과 7.03 모두 Windows판에 TWAPI가 들어 있습니다. 7.03의 `freewrapTCLSH.exe` 안에 TWAPI가 들어 있는 것은 파일 내용으로 확인했습니다.
2. TWAPI를 못 불러오면 PowerShell `Get-Clipboard` / `Set-Clipboard` (느리지만 동작). 한글이 깨지지 않도록 Base64로 주고받습니다.

콘솔 출력 인코딩은 콘솔 코드페이지를 따라갑니다 (TWAPI로 확인, 65001이면 UTF-8, 아니면 cp949). 강제로 바꾸려면 `set NOVELCLIP_CONSOLE_ENCODING=utf-8`.

사용 예:

```bat
novelClipc.exe -c "복사할 글"
novelClipc.exe -p > clip.txt
type memo.txt | novelClipc.exe -sc -
novelClipc.exe -sp
```

리눅스는 v3처럼 `./novelClip_v14.tcl` 로 실행합니다 (첫 줄이 tclsh로 다시 실행). 화면(DISPLAY)이 없어 Tk를 못 불러와도 이제 오류 없이 CLI 옵션이 동작하며, 이때는 `wl-paste`, `xclip`, `xsel` 중 설치된 것을 씁니다.

**v3의 tclsh 재실행 줄과 freewrap 충돌 여부.** 충돌하지 않습니다. `# \` 다음 줄의 `exec ...` 는 Tcl에서는 주석의 연속이라 freewrap이 스크립트를 실행할 때 무시됩니다 (tclsh로 직접 실행해서 재실행 반복 없이 동작하는 것으로 확인). freewrapTCLSH에는 Tk가 없어서 v3의 `package require Tk` 가 오류를 냈을 텐데, v4에서 `catch` 로 감싸 해결했습니다. 마지막의 `tkwait window .` 와 `exit 0` 도 freewrap GUI exe에서 문제없을 것으로 봅니다 (freewrap으로 실제 실행해 보지는 못했습니다).

**추측:** freewrap GUI exe는 wish처럼 시작할 때 Tk가 이미 올라와 있으므로, wish와 같이 `-c`, `-u` 를 Tk 옵션으로 가로챌 수 있습니다. v3의 argv 비우기는 이미 로드된 Tk에는 효과가 없습니다. 그래서 Windows에서 CLI 옵션은 `novelClipc.exe` 로만 쓰는 것을 권합니다.

## 3. 빌드 방법

### Windows에서

1. `novelClip_v14.tcl` 과 freewrap 압축 파일의 `win64\freewrap.exe`, `win64\freewrapTCLSH.exe` 를 `deploy` 폴더에 복사합니다.
2. (선택) 아이콘 `novelClip.ico` 를 같은 폴더에 둡니다. freewrap은 BMP 형식이고 크기가 정확히 맞는 아이콘만 바꿉니다 (16, 32, 48, 128, 256px).
3. **`novelClip_oauth.json` 을 같은 폴더(`deploy`)에 둡니다.** 빌드할 때 exe 안에 들어갑니다. 없으면 경고가 나오고 Google 동기화가 안 되는 exe가 만들어집니다 (5장 참고).
4. `build_win.bat` 실행. 결과는 `dist\novelClip.exe`, `dist\novelClipc.exe`.

내부 명령은 다음과 같습니다.

```bat
freewrap.exe      novelClip_v14.tcl -i novelClip.ico -o dist\novelClip.exe  novelClip_oauth.json
freewrapTCLSH.exe novelClip_v14.tcl -o dist\novelClipc.exe novelClip_oauth.json
```

빌드가 끝나면 `[OK] verified: novelClip_oauth.json is inside dist\novelClip.exe` 가 나와야 합니다. `[WARN]` 이나 `[ERROR]` 가 나오면 json이 빠진 것이니 배포하지 마세요. 소스 파일 이름은 `novelClip_v14.tcl` 또는 `novelClip.tcl` 둘 다 됩니다. json은 `novelClip_oauth.json` 이 없으면 `novelClip_oauth.json.json`(확장자 숨김 때문에 생기는 이름)이나 Google에서 받은 `client_secret_*.json` 을 대신 씁니다.

사용자에게는 `dist` 폴더의 exe만 나눠 주면 됩니다. `novelClip_oauth.json` 은 따로 배포하지 마세요.

### 리눅스에서 Windows용 교차 빌드

```sh
FW_LINUX=~/freewrap/linux64 FW_WIN=~/freewrap/win64 ./build_cross_linux.sh
```

리눅스판과 Windows판 freewrap 버전이 같아야 합니다.

## 4. 바뀐 기능

### 4-1. 클립보드 기록 개수 제한
- 왼쪽(시스템), 오른쪽(Sun) 목록 각각 최대 **200개** (`::max_history`). 넘으면 가장 오래된 것부터 버립니다.
- 바꾸려면 소스 상단 `set ::max_history 200` 을 고치거나 환경변수 `NOVELCLIP_MAX_HISTORY` 를 씁니다. 0이면 제한 없음.
- `poll_clipboards` 가 0.1초마다 확인하므로, 어느 경로로 추가되든 적용됩니다.

### 4-2. 암호 5회 실패 시 동작 (요청에 따라 기존 방식 유지)
- v4에서 넣었던 "백업 후 잠금"은 되돌렸습니다. v3와 똑같이 5회 틀리면 해당 ID의 상용문구 파일을 지우고 새 암호 설정 창을 엽니다.
- 다만 그 새 암호 설정 창이 원래 코드에서는 오류로 뜨지 않았습니다 (`grid` 에 `-in` 이 빠져 있었음). v5에서 고쳤습니다.

### 4-3. 클립보드 관리자 창 "항상 위" (v5)
- 메인 창 위쪽 줄에 "항상 위" 체크버튼을 추가했습니다. 기본은 꺼져 있습니다.
- 설정은 저장되지 않아 프로그램을 다시 켜면 꺼진 상태로 시작합니다.

### 4-4. 상용문구 목록 다중 선택 (v5)
- Ctrl+클릭, Shift+클릭으로 여러 개를 고를 수 있습니다.
- 여러 개를 고르면 내용이 목록 순서대로 줄바꿈으로 이어져 오른쪽 편집 칸에 보이고, 클립보드에도 복사됩니다.
- 삭제(Delete 키, 우클릭 메뉴): 고른 항목을 모두 지웁니다. 2개 이상이면 한 번 확인합니다.
- 위/아래/맨 위/맨 아래 이동: 고른 항목을 한 덩어리로 묶어 옮깁니다.
- 수정 저장은 한 항목만 골랐을 때만 됩니다. 새 항목 추가와 "줄 분리"는 마지막으로 고른 항목 뒤에 넣습니다.
- 드래그로 순서 바꾸기는 기존처럼 한 항목씩 됩니다. Ctrl/Shift를 누른 채 클릭하면 드래그가 시작되지 않습니다.

### 4-4-1. 상용문구 검색 Ctrl+F (v13)
- 상용문구 창에서 Ctrl+F를 누르면 목록 위에 "찾기" 칸이 나옵니다. 입력하는 대로 제목과 본문에서 찾습니다 (영문 대소문자 구분 없음).
- 일치하는 항목은 목록에서 노란색으로 표시되고, 첫 항목이 선택되어 오른쪽 본문에 일치 부분이 강조됩니다. 오른쪽에 "1 / 3" 처럼 위치가 나옵니다.
- Enter: 다음 일치, Shift+Enter: 이전 일치 (끝에서 처음으로 돌아감), Esc: 검색 닫기.
- 검색으로 이동할 때는 클립보드에 복사하지 않습니다. 복사는 기존처럼 목록을 클릭하면 됩니다.

### 4-5. 캡처 자동저장 (PowerShell 도우미) 보강 (v6)
- 도우미 스크립트를 `.ps1` 파일로 쓰지 않고 `-EncodedCommand` 로 넘깁니다. 실행 정책(ExecutionPolicy)이나 사용자 폴더 경로 때문에 막히던 경우를 피합니다.
- C# 컴파일(`Add-Type`)이 막힌 PC에서는 클립보드 변경 번호 없이 이미지 내용(해시)만으로 중복을 거릅니다.
- 상주 도우미가 3번 연속 실패하면 자동저장을 끄지 않고, 예전처럼 요청마다 PowerShell을 새로 띄우는 방식으로 바꿉니다. 이 방식도 비동기라 화면은 멈추지 않습니다. 두 방식 모두 실패할 때만 자동저장을 끕니다.
- 오류 기록: `%USERPROFILE%\novelClip_ps_helper.log` (PowerShell 오류 메시지 포함).
- 클립보드 감시 루프에서 오류가 한 번 나도 감시가 멈추지 않습니다. 오류는 상태줄과 위 로그에 남습니다.
- 진단: `novelClipc.exe --diag-ps` 를 명령 프롬프트에서 실행하면 PowerShell 버전, 언어 모드, 실행 정책, 두 방식 시험 결과, 로그 끝부분을 출력합니다.

### 4-6. 캡처 저장을 PowerShell 없이 처리 (v7)
- v6 로그를 보면 PowerShell이 스크립트 첫 줄도 실행하지 못하고 1초 안에 끝났습니다 (PowerShell 쪽 기록이 한 줄도 없음). 콘솔이 없는 GUI exe에서 띄운 PowerShell이 바로 종료되거나, 보안 프로그램이 막는 경우로 보입니다.
- v7은 freewrap Windows판에 들어 있는 TWAPI로 클립보드를 직접 읽습니다. PowerShell을 띄우지 않습니다.
  - 클립보드에 "PNG" 형식이 있으면 그대로 저장, 없으면 비트맵(CF_DIB)을 PNG로 바꿔 저장 (Full HD 기준 약 0.2~0.3초)
  - 클립보드 변경 알림(`start_clipboard_monitor`)을 받아, 바뀌지 않았으면 읽지 않음
  - "그림판 붙여넣기"는 저장된 PNG를 비트맵 + PNG 형식으로 클립보드에 올림
- TWAPI를 못 불러오는 환경(예: TWAPI 없는 wish로 실행)에서만 예전 PowerShell 방식을 씁니다.
- 로그 첫 줄에 `native image mode on` 이 보이면 새 방식으로 동작 중입니다.

### 4-7. 기존 버그도 같이 고침
- `-sc -` (표준 입력에서 읽기)가 "Unknown option" 으로 거부되던 것.

## 5. OAuth client secret 처리

v2, v3 소스 상단에 Google OAuth `client_secret` 이 그대로 들어 있었습니다. v4부터 소스에서 뺐고, **v10부터는 빌드할 때 exe 안에 넣는 방식이 기본**입니다. 그래서 일반 사용자는 exe 하나만 받으면 Google 동기화를 쓸 수 있습니다.

프로그램은 다음 순서로 찾습니다.

1. exe 안에 함께 묶은 `novelClip_oauth.json` (freewrap 7.x는 `//zipfs:/app/`, 6.x는 `/zvfs/...`)
2. 환경변수 `NOVELCLIP_GOOGLE_CLIENT_ID`, `NOVELCLIP_GOOGLE_CLIENT_SECRET`
3. 환경변수 `NOVELCLIP_OAUTH_FILE` 이 가리키는 파일
4. 사용자 폴더 `%USERPROFILE%\novelClip_oauth.json` (리눅스: `~/.novelClip_oauth.json` 또는 `~/.config/novelClip/oauth.json`)
5. exe(또는 .tcl) 옆의 `novelClip_oauth.json`

**헷갈리기 쉬운 두 파일 (v12에서 확인된 문제).**
- `novelClip_oauth.json`: Google Cloud Console에서 만든 **OAuth 클라이언트 정보** (`client_id`, `client_secret`). 모든 사용자가 같은 값을 씁니다. exe 안에 넣는 것은 이 파일입니다. `deploy/novelClip_oauth.json` 에 원본 소스의 값으로 만들어 두었습니다 (secret을 교체하면 이 파일도 고치세요).
- `%USERPROFILE%\novelClip_google_oauth.json`: 프로그램이 Google 로그인 후 저장하는 **개인 로그인 토큰** (`refresh_token` 등). 그 사람의 Google Drive에 접근할 수 있는 열쇠이므로 절대 exe에 넣거나 배포하면 안 됩니다. build_win.bat은 이 파일이 들어오면 빌드를 멈춥니다.

2~5는 exe 안에 없을 때만 씁니다 (개발할 때나 리눅스에서 .tcl로 실행할 때). 어디서도 못 찾으면 사용자에게 "이 프로그램에는 Google 연동 정보가 들어 있지 않습니다. 배포한 분에게 문의하세요." 라고 알리고, 로그 창에 찾아본 위치를 함께 남깁니다. 예시 파일(`.example.json`)의 자리표시 값은 무시합니다.

파일은 Google Cloud Console에서 내려받은 `client_secret_xxx.json` 을 이름만 바꿔 쓰면 됩니다.

**알아 둘 점.** Google 문서는 데스크톱 앱을 "비밀을 지킬 수 없는 공개 클라이언트"로 봅니다. 그래서 배포한 exe 안에 있든 옆 파일에 있든 secret은 결국 사용자가 꺼낼 수 있습니다. 이건 막을 수 없고, Google도 그렇게 전제합니다. 문서상으로는 데스크톱 앱의 secret이 선택 사항이지만, 실제로는 Google 토큰 서버가 데스크톱 클라이언트에 secret을 요구한다는 보고가 개발자 포럼에 여러 건 있습니다. 그래서 secret 자체를 없애기는 어렵습니다.

권장 순서:
1. **지금 쓰는 secret을 교체하세요.** 이 프로젝트에 올린 소스(원본, v2, v3, diff)에 secret이 들어 있습니다. Google Cloud Console > 사용자 인증 정보 > 해당 OAuth 클라이언트에서 새 secret을 추가하고 옛 것은 사용 중지합니다. 그런 다음 새 값을 `novelClip_oauth.json` 에만 넣습니다.
2. 소스 저장소(git 등)에는 `novelClip_oauth.json` 을 넣지 말고 `.example.json` 만 둡니다.
3. secret을 바꾸면 `novelClip_oauth.json` 을 고친 뒤 exe를 다시 빌드해서 배포해야 합니다.
4. (다음 단계 제안) PKCE(`code_challenge`, S256)를 로그인 흐름에 추가하세요. Google이 데스크톱 앱에 권장하는 방식이고, 가로챈 인증 코드를 재사용하는 공격을 막아 줍니다. SHA-256은 freewrap에 들어 있는 tcllib의 `sha256` 패키지로 계산할 수 있습니다. 이번에는 구현하지 않았습니다.

## 6. freewrap 버전 선택

| | freewrap 6.73 (2020) | freewrap 7.03 (2026-07) |
|---|---|---|
| Tcl/Tk | 8.6.10 | 9.0 |
| TWAPI | 4.4 | 5.2 |
| 묶은 파일 경로 | `/zvfs/...` | `//zipfs:/app/...` |

소스는 Tcl 8.6 기준으로 작성되었으므로 **6.73이 가장 안전합니다**. 7.03은 Tcl 9라서 인코딩 오류를 더 엄격하게 처리하는 등 동작이 다를 수 있습니다. 눈에 띈 곳 하나(curl 응답 디코딩)는 `catch` 로 감쌌지만, 7.03으로 간다면 전체 기능을 한 번 시험해야 합니다. v4 소스는 두 버전의 묶은 파일 경로를 모두 찾도록 해 두었습니다.

## 6-1. 소스 노출 / 암호화 (중요)

지금 exe 안의 Tcl 소스가 그대로 보이는 이유는 **freewrap 7.x가 Tcl 9의 기본 `zipfs`(암호화 없는 일반 zip)** 를 쓰기 때문입니다. 압축 해제 도구로 exe를 열면 소스가 그대로 나옵니다.

**freewrap로 할 수 있는 것**

- **freewrap 6.73(Tcl 8.6)으로 빌드하면 묶은 파일이 자동으로 암호화됩니다.** 6.2판부터 넣은 기능으로, 묶은 파일은 freewrap 자체의 암호화된 ZVFS에 들어가고, 일반 압축 해제 도구로는 소스가 보이지 않습니다. 변조하면 실행이 거부됩니다. **일반 사용자에게 소스가 그냥 보이는 문제는 6.73으로 바꾸면 바로 해결됩니다.**
- 7.x에는 이 암호화가 없습니다(ZVFS 대신 Tcl 9 zipfs로 바뀌면서 빠짐). 7.x 공식 변경 이력에도 묶은 파일 암호화 항목이 없습니다.

**한계 (꼭 알아 두실 점)**

- freewrap의 암호화는 **같은 버전의 freewrap.exe를 가진 사람이면 `::freewrap::unpack` 으로 풀 수 있습니다.** freewrap 문서도 "같은 버전·같은 암호의 freewrap을 가진 사람은 쉽게 읽을 수 있다"고 밝힙니다. 즉 **일반 사용자를 막는 수준이지, 작정한 사람을 막는 진짜 보호는 아닙니다.**
- 더 강하게 하려면 freewrap을 직접 C로 빌드해 **고유 암호를 심은 전용 freewrap.exe** 를 만들어야 합니다(freewrap 문서 권장). C 빌드 도구가 필요해 배포용으로는 부담이 큽니다.
- Tcl 코드를 바이트컴파일해 소스를 아예 없애는 방식(옛 TclPro `.tbc`/tbcload)은 freewrap이 지원하지 않고, Tcl 8.6/9에서는 현실적인 수단이 없습니다.

**정리**

- 일반 사용자에게 소스가 안 보이게 하는 것이 목적이면: **freewrap 6.73으로 빌드**하세요. 이것이 freewrap에서 할 수 있는 가장 간단하고 효과적인 방법입니다.
- 소스 노출은 **exe 안에 넣은 `novelClip_oauth.json`(client secret 포함) 노출 문제이기도 합니다.** 6.73으로 암호화하면 일반 사용자가 꺼내 보기는 어려워지지만, 데스크톱 앱의 OAuth client secret은 원래 완전한 비밀이 아니므로(구글도 비밀로 간주하지 않음) 암호화만으로 완전히 안전해지는 것은 아닙니다. 유출되었던 secret은 교체를 권합니다.


## 7. 확인한 것과 추측

확인함 (리눅스, Tcl/Tk 8.6, 가상 화면, v4 합본으로 다시 시험):
- `./novelClip_v14.tcl` 재실행 경로 유지, DISPLAY 없이 `-sc`, `-sp`, `-sc -`, `-h` 동작, 옵션 없이 실행하면 사용법 출력 후 종료
- GUI 시작, 기록 200개 제한 (5개로 낮춰 시험)
- 암호 5회 실패 시 파일 삭제 후 새 암호 창 표시 (v5)
- 다중 선택: 이어 붙여 복사, 묶음 이동(아래, 맨 위, 맨 아래), 여러 개 삭제, 여러 개 선택 시 수정 거부 (v5)
- "항상 위" 체크버튼 기본 꺼짐, 누르면 값이 켜짐. 가상 화면에는 창 관리자가 없어 실제로 위에 뜨는지는 못 봤습니다
- OAuth json 파일을 읽어 client id/secret 설정. exe 안 파일이 환경변수와 외부 파일보다 먼저 쓰이는 순서, 예시 파일 무시 (v10, 가짜 freewrap 파일시스템으로 시험)

**추측 (Windows에서 확인 필요):** 이 작업 환경에서는 내려받은 freewrap 실행 파일을 돌리는 것이 허용되지 않아 실제 빌드는 못 했습니다.
- `novelClipc.exe` 에서 TWAPI 클립보드 읽기/쓰기, 콘솔 코드페이지 감지, 한글 출력
- PowerShell 대체 경로 (TWAPI가 없을 때)
- `build_win.bat` 실제 실행, 아이콘 교체
- freewrap 7.03(Tcl 9)에서 GUI 전체 동작
- 기록 200개는 제가 임의로 정한 값입니다
