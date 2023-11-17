# API 명세서
[apinote.pdf](https://github.com/youngboyclub/honbab-mumcha/files/13387897/apinote.pdf)

## 상세
<h2>Board - Controller</h2>

기능 설명 | URL | HTTP Method
-- | -- | --
게시글 랜더링 | /api/board | GET
게시글 상세 페이지 입장 | /api/board/{id} | GET
게시글 삭제 | /api/board/delete/{id} | DELETE
게시글 수정 | /api/board/edit/{id} | PUT
음식 카테고리 랜더링 | /api/board/food/{foodCategory} | GET
글작성 | /api/board/new | POST
장소 카테고리 랜더링 | /api/board/place/{placeCategory} | GET

<h2>Application-Controller</h2>

기능 설명 | URL | HTTP Method
-- | -- | --
좋아요 버튼 해제 | /api/app/dislikes | POST
마이페이지 - 내가 좋아요 한 게시글 모아보기 | /api/app/find/likes | POST
참여자 모아보기 | /api/app/find/participants | POST
좋아요 버튼 활성화 | /api/app/likes | POST
참가하기 | /api/app/participants | POST


<h2>Mypage-Controller</h2>

기능 설명 | URL | HTTP Method
-- | -- | --
내가 쓴 게시글 보여주기 | /api/my | GET
카테고리 별 내가 쓴 게시물 보여주기 | /api/my/board/{myCategory} | GET
파티 참여한 유저 보여주기 | /api/my/party/{id} | GET


<h2>User-Controller</h2>

기능 설명 | URL | HTTP Method
-- | -- | --
유저 찾기 | /api/users | GET
최근 유저 찾기 | /api/users/current | GET
유저 정보 수정 | /api/users/edit | POST
이메일 인증 | /api/users/emails/authenticationRequest | POST
이메일 코드 보내기 | /api/users/emails/codeChecked | POST
로그인 | /api/users/login | POST
회원가입 | /api/users/new | POST
