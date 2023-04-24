<a href="https://github.com/Mindlestick/Django-pragmatic/tree/f6d4e3655d206f7eff7e455188d085cab60ce6e8/accountapp" style="font-size:2.0em;"> 🔗 Account App 이동</a>

### ✔️ 회원가입
  - django의 UserCreationForm 사용
  - 계정 생성 성공했으면 reverse_lazy로 원래 있던 페이지 복귀

<details>
<summary>📷 View</summary>
<div markdown="1">

<img width="491" alt="Untitled" src="https://user-images.githubusercontent.com/82570289/234048078-e26458c9-4a59-4a3b-a5b6-c6be20aa71d8.png">

</div>
</details>
<br>

### ✔️ 로그인
  - django의 LoginView, LogoutView 사용

<details>
<summary>📷 View</summary>
<div markdown="1">

<img width="558" alt="Untitled (1)" src="https://user-images.githubusercontent.com/82570289/234049837-91aed745-e6b7-4a46-b49b-27d43d6a6d93.png">

</div>
</details>
<br>

### ✔️ 회원 정보 수정
  - decorator 이용해 로그인한 사용자가 회원 정보를 수정할 사용자와 같은지 확인
  - django의 UserCreationForm을 상속 받아 커스터마이징한 AccountUpdateForm 사용(사용자 id는 수정하지 못하게 비활성화 처리)
  - 회원 정보 수정 성공했으면 reverse_lazy로 원래 있던 페이지 복귀

<details>
<summary>📷 View</summary>
<div markdown="1">

<img width="505" alt="Untitled (2)" src="https://user-images.githubusercontent.com/82570289/234052463-ec66d3bb-f827-4ce1-9559-e6233a8e7c19.png">

</div>
</details>
<br>

### ✔️ 회원 탈퇴
  - decorator 이용해 로그인한 사용자가 회원 탈퇴할 사용자와 같은지 확인
  - 회원 탈퇴 성공했으면 reverse_lazy로 로그인 페이지 이동

<details>
<summary>📷 View</summary>
<div markdown="1">

![스크린샷 2023-04-25 011051](https://user-images.githubusercontent.com/82570289/234054846-dd11fd40-474a-412c-8a6b-9c214affc308.png)

</div>
</details>
<br>

### ✔️ 작성한 게시글 목록
  - 사용자가 작성한 게시글 리스트 노출
  - 작성한 게시글이 없다면 'No Articles YET!' 문구 노출

<details>
<summary>📷 View</summary>
<div markdown="1">

> 게시글 리스트 노출
<img width="953" alt="스크린샷 2023-04-25 013510" src="https://user-images.githubusercontent.com/82570289/234060614-2a871d91-46bf-4b3a-8285-5591ba371ccf.png">

<br><br>

> 작성한 게시글이 없는 경우
<img width="362" alt="스크린샷 2023-04-25 013646" src="https://user-images.githubusercontent.com/82570289/234060503-5d5f38e3-bdc6-4fa2-922c-435ab88eb70c.png">

</div>
</details>
<br>

💻 code