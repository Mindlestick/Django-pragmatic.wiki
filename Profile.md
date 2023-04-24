## 📌 프로필
<a href="https://github.com/Mindlestick/Django-pragmatic/tree/f6d4e3655d206f7eff7e455188d085cab60ce6e8/profileapp">🔗Profile App 폴더로 이동</a>

### ✔️ 프로필 생성
  - 프로필을 아직 생성하지 않은 상태면 'Create Profile' 문구 노출
  - 로그인한 사용자가 프로필을 수정할 사용자와 같으면 'Create Profile' 클릭 가능
  - 이미지 파일, 닉네임, 프로필 메세지 입력 받기
  - 프로필 생성 성공했으면 reverse로 본인 프로필 페이지 복귀

<details>
<summary>📷 View</summary>
<div markdown="1">

> 프로필을 생성하지 않은 상태
<img width="255" alt="스크린샷 2023-04-25 024803" src="https://user-images.githubusercontent.com/82570289/234076067-a68effba-975e-4473-ae69-3160baf18db3.png">

<br>

> 프로필을 생성
<img width="320" alt="스크린샷 2023-04-25 025114" src="https://user-images.githubusercontent.com/82570289/234077940-fcdfbd40-5bed-44b8-8ec1-cbecfe10c840.png">

</div>
</details>
<br>

### ✔️ 프로필 수정
  - 로그인한 사용자가 프로필을 수정할 사용자와 같으면 수정 버튼 노출
  - 수정할 이미지 파일, 닉네임, 프로필 메세지 입력 받기
  - 프로필 수정 성공했으면 reverse로 본인 프로필 페이지 복귀

<details>
<summary>📷 View</summary>
<div markdown="1">

<img width="951" alt="Untitled (6)" src="https://user-images.githubusercontent.com/82570289/234081681-ccaf5a54-3c2c-4c74-8299-dfb0223ba801.png">

> 해당 유저가 로그인 한 상태(프로필 수정, 회원 정보 수정, 탈퇴 버튼 노출)
<img width="852" alt="Untitled (4)" src="https://user-images.githubusercontent.com/82570289/234081336-fbe6bf78-f07d-41d0-8ff8-92f912f270b0.png">

> 해당 유저가 로그인 하지 않은 상태(프로필 수정, 회원 정보 수정, 탈퇴 버튼 노출되지 않음)
<img width="999" alt="Untitled (5)" src="https://user-images.githubusercontent.com/82570289/234081360-9b00d868-900f-48d8-9a32-d4be70be0159.png">

</div>
</details>
<br>


💻 code
