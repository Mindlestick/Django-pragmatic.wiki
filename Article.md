## 📌 게시글
<a href="https://github.com/Mindlestick/Django-pragmatic/tree/f6d4e3655d206f7eff7e455188d085cab60ce6e8/articleapp">🔗Article App 폴더로 이동</a>

### ✔️ 게시글 작성
  - 제목과 사진을 작성하지 않으면 게시글 생성 불가능
  - 카테고리를 지정하지 않아도 게시글 생성 가능
  - 로그인하지 않은 사용자가 게시글을 작성하려고 하면 로그인 페이지로 이동
  - 오픈소스(Medium Editor)를 이용해 게시글 내용 글씨체 변경 가능
<a href="https://github.com/Mindlestick/Django-pragmatic/blob/a5040d6799bd0a96864075f499a50bb516897cf8/articleapp/templates/articleapp/create.html#L5">💻 code</a>


<details>
<summary>📷 View</summary>
<div markdown="1">

<img width="513" alt="스크린샷 2023-05-10 005540" src="https://github.com/Mindlestick/Django-pragmatic/assets/82570289/19d93a38-9c4e-4b5e-9b73-c2cf07364546">

</div>
</details>
<br>

### ✔️ 게시글 조회
  - MagicGrid를 이용한 카드형 배치 <a href="https://github.com/Mindlestick/Django-pragmatic/tree/a5040d6799bd0a96864075f499a50bb516897cf8/templates/snippets">💻 code</a>
  - 한 페이지에 게시글 15개씩 노출되게 paginate_by 설정
<a href="https://github.com/Mindlestick/Django-pragmatic/blob/b72f394770cf833f9e2e2a62abc7d5f800dcba07/articleapp/views.py#L61">💻 code</a>

<details>
<summary>📷 View</summary>
<div markdown="1">

<img width="1242" alt="스크린샷 2023-05-09 233727" src="https://github.com/Mindlestick/Django-pragmatic/assets/82570289/6677655c-4586-46ed-b4fd-32d60515c020">

</div>
</details>
<br>

### ✔️ 게시글 수정, 삭제
  - 게시글 작성자 본인에게만 삭제와 수정 버튼 노출

<details>
<summary>📷 View</summary>
<div markdown="1">

![127 0 0 1_8000_articles_detail_41](https://github.com/Mindlestick/Django-pragmatic/assets/82570289/3533ae03-d757-4f9f-8942-481e9426b248)

<img width="736" alt="스크린샷 2023-05-10 003429" src="https://github.com/Mindlestick/Django-pragmatic/assets/82570289/9e23f49c-004c-4a32-b2ff-339e152f9d0a">

</div>
</details>
<br>

### ✔️ 댓글
<a href="https://github.com/Mindlestick/Django-pragmatic/tree/f6d4e3655d206f7eff7e455188d085cab60ce6e8/commentapp">🔗Comment App 폴더로 이동</a>
  - 댓글 작성자 본인에게만 삭제 버튼 노출

<details>
<summary>📷 View</summary>
<div markdown="1">

![127 0 0 1_8000_articles_detail_38](https://github.com/Mindlestick/Django-pragmatic/assets/82570289/0a24d0f9-52e8-46de-ab92-fcad4eb6c080)

</div>
</details>
<br>