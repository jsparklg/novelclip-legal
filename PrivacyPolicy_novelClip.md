# novelClip 개인정보처리방침 (Privacy Policy)

Dec 18, 2026 · @박대표

## 1\. 개요 및 적용 범위

novelClip은 사용자의 컴퓨터(Windows, Linux)에서 실행되는 클립보드 관리 프로그램입니다. novelClip은 별도의 서버를 운영하지 않으며, 사용자가 원할 때에만 사용자 본인의 Google Drive에 암호화된 스니펫 파일을 저장하고 불러옵니다.

이 방침은 novelClip 데스크톱 프로그램(novelClip.exe, novelClipc.exe, novelClip.tcl)과, 이 프로그램이 Google 계정 로그인 및 Google Drive 동기화 기능을 통해 접근하는 정보에 적용됩니다.

* 운영자: 우림소프트웨어  
* 문의: jsparklg68@gmail.com  
* 시행일: 2026년 12월 18일

## 2\. 수집하는 정보와 Google 데이터 접근 범위

novelClip은 사용자가 스니펫 창에서 Google 로그인을 직접 선택한 경우에만 Google 계정에 접근하며, 요청하는 권한은 아래 두 가지뿐입니다.

| 권한(OAuth scope) | 접근하는 정보 | 사용 목적 |
| :---- | :---- | :---- |
| https\://www\.googleapis.com/auth/userinfo.email | Google 계정 이메일 주소 | 로그인한 계정을 화면에 표시하고, 여러 계정 중 어느 계정으로 동기화하는지 구분 |
| https\://www\.googleapis.com/auth/drive.file | novelClip이 만들었거나 사용자가 novelClip으로 연 Drive 파일만 | 사용자 Drive의 novelClip\_Vault 폴더에 암호화된 스니펫 파일(novelClip\_snippets\_\<ID\>.enc)을 만들고, 덮어쓰고, 내려받기 |

drive.file 권한으로는 사용자 Drive의 다른 파일과 폴더를 보거나 바꿀 수 없습니다. novelClip은 Gmail, 연락처, 캘린더 등 다른 Google 데이터에 접근하지 않습니다.

### Google과 관계없는 로컬 데이터

* 클립보드 기록: 프로그램 메모리에만 있으며(최대 200개), 프로그램을 끄면 사라집니다. 어디로도 전송하지 않습니다.  
* 스니펫 파일: 사용자 컴퓨터의 홈 폴더에 암호화되어 저장됩니다.  
* 화면 캡처 이미지(Windows): 사용자가 켠 경우 사용자 컴퓨터의 sShot 폴더에 저장됩니다.  
* 진단 로그: 오류 확인용 로그가 사용자 컴퓨터에만 저장되며, 이메일이나 비밀 값은 기록하지 않습니다.

운영자는 위 정보 중 어떤 것도 받거나 볼 수 없습니다.

## 3\. 정보의 사용, 저장, 공유, 삭제

Google에서 받은 정보는 사용자 본인의 컴퓨터와 본인의 Google Drive에만 있으며, 운영자나 제3자에게 전송되지 않습니다.

* **사용**: 이메일 주소는 로그인 계정 표시에만, Drive 권한은 스니펫 백업과 복원에만 사용합니다. 광고, 분석, 프로파일링, AI 학습에는 사용하지 않습니다.  
* **암호화**: 스니펫은 사용자가 정한 비밀번호로 컴퓨터에서 암호화된 뒤 Drive에 올라가므로, Drive에는 암호문만 저장됩니다. 비밀번호는 Drive에 올리지 않습니다.  
* **로그인 토큰 저장**: 다시 로그인하지 않아도 되도록 Google 인증 토큰과 이메일 주소를 사용자 홈 폴더의 novelClip\_google\_oauth.json 파일(Linux는 .novelClip\_google\_oauth.json)에 저장합니다.  
* **통신**: Google과의 모든 통신은 HTTPS(accounts.google.com, oauth2.googleapis.com, www\.googleapis.com)로만 이루어집니다. 로그인 응답은 사용자 컴퓨터 안의 127.0.0.1 주소로만 돌아옵니다.  
* **공유**: 운영자는 Google 사용자 데이터를 판매하거나 제3자에게 제공하지 않습니다. 법령에 따른 요청이 있더라도 운영자는 이 데이터를 보관하고 있지 않습니다.  
* **보관 기간과 삭제**: 데이터는 사용자가 지울 때까지 사용자 컴퓨터와 Drive에 남습니다. 삭제 방법은 아래와 같습니다.  
  1. novelClip 스니펫 창의 \[로그아웃\] 버튼을 누르면 컴퓨터에 저장된 로그인 토큰 파일이 삭제됩니다.  
  2. [Google 계정 → 보안 → 서드파티 앱 및 서비스](https://myaccount.google.com/connections)에서 novelClip의 접근 권한을 취소할 수 있습니다.  
  3. Google Drive의 novelClip\_Vault 폴더를 지우면 백업된 스니펫이 삭제됩니다.  
  4. 프로그램을 지우고 홈 폴더의 novelClip 관련 파일을 지우면 로컬 데이터가 모두 삭제됩니다.

## 4\. Google API 제한적 사용, 보안, 사용자 권리

novelClip이 Google API로부터 받은 정보를 사용하거나 다른 앱으로 전송하는 것은 제한적 사용(Limited Use) 요건을 포함한 [Google API 서비스 사용자 데이터 정책](https://developers.google.com/terms/api-services-user-data-policy)을 준수합니다.

* **보안**: 스니펫은 암호화된 상태로만 저장·전송되고, 비밀번호를 5회 틀리면 로컬 스니펫 파일이 삭제됩니다. 로그인 토큰 파일은 사용자 홈 폴더에 있으므로, 컴퓨터를 다른 사람과 함께 쓰는 경우 사용 후 로그아웃하시기 바랍니다.  
* **사용자 권리**: 사용자는 언제든 Google 로그인 없이 로컬 모드로 쓸 수 있고, 3장의 방법으로 접근 권한을 취소하거나 데이터를 삭제할 수 있습니다. 운영자는 사용자 데이터를 보관하지 않으므로 별도의 열람·삭제 요청 절차가 필요하지 않습니다.  
* **아동**: novelClip은 만 14세 미만 아동을 대상으로 하지 않으며, 아동의 정보를 일부러 수집하지 않습니다.  
* **방침 변경**: 이 방침이 바뀌면 이 페이지에 시행일과 함께 게시합니다. 새로운 Google 데이터를 쓰게 되면 앱에서 다시 동의를 받습니다.  
* **문의**: jsparklg68@gmail.com

## Privacy Policy (English)

Effective date: December 18, 2026\. Operator: Urim Software. Contact: jsparklg68@gmail.com.

novelClip is a desktop clipboard manager for Windows and Linux. It runs no server of its own. When you choose to sign in with Google, it stores an encrypted snippet file in your own Google Drive and reads it back.

### Google user data we access

| Scope | Data | Purpose |
| :---- | :---- | :---- |
| https\://www\.googleapis.com/auth/userinfo.email | Your Google account email address | Show which account is signed in and tell accounts apart |
| https\://www\.googleapis.com/auth/drive.file | Only Drive files that novelClip created or that you opened with novelClip | Create, update and download the encrypted snippet file (novelClip\_snippets\_\<ID\>.enc) in the novelClip\_Vault folder of your Drive |

novelClip cannot see or change any other file in your Drive, and it does not access Gmail, Contacts, Calendar or any other Google data.

### How we use, store and share it

* Your email address is used only to display the signed-in account. Drive access is used only to back up and restore your snippets. Neither is used for advertising, analytics, profiling or training AI models.  
* Snippets are encrypted on your computer with a password you choose before upload, so Drive holds only ciphertext. Your password is never uploaded.  
* To keep you signed in, the OAuth token and your email address are saved in novelClip\_google\_oauth.json (.novelClip\_google\_oauth.json on Linux) in your home folder.  
* All traffic to Google uses HTTPS (accounts.google.com, oauth2.googleapis.com, www\.googleapis.com). The sign-in response returns only to 127.0.0.1 on your own computer.  
* Data stays on your computer and in your own Google Drive. It is never sent to the operator or any third party, and it is never sold.  
* Clipboard history is kept only in memory (up to 200 items), is lost when the program closes, and is never transmitted.

### Retention and deletion

Data stays until you delete it. Press \[Logout\] in the snippet window to delete the saved token; revoke access at [Google Account \> Third-party apps & services](https://myaccount.google.com/connections); delete the novelClip\_Vault folder in Drive to remove backups; delete the novelClip files in your home folder to remove local data.

### Limited Use

novelClip’s use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

### Children and changes

novelClip is not directed to children under 13 and does not knowingly collect their data. Changes to this policy will be posted on this page with a new effective date.