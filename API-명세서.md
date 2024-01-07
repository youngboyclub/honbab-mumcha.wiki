# API 명세서
[API_명세서.pdf](https://drive.google.com/file/d/1v3trg-SRA32-5IS3huxvZSiZlMex5T4q/view?usp=drive_link)

## Board-Controller

| 기능 설명 | URL | HTTP Method |
| --- | --- | --- |
| 모든 모집글 조회 | /api/board | GET |
| 모집글 작성 | /api/board/new | POST |
| 모집글 삭제 | /api/board/boardDetails/delete/{id} | DELETE |
| 모집글 수정 | /api/board/boardDetails/edit/{id} | PUT |
| 모집글 상세 페이지 조회 | /api/board/boardDetails/{id} | GET |
| 음식 카테고리 검색 | /api/board/food/{foodCategory} | GET |
| 장소 카테고리 검색 | /api/board/place/{placeCategory} | GET |
| 키워드 검색 | /api/board/findby/{keyword} | GET |

## Application-Controller

| 기능 설명 | URL | HTTP Method |
| --- | --- | --- |
| 참가하기 | /api/app/participate | POST |
| 참여중인 파티리스트 불러오기 | /api/app/find/participants | POST |
| 파티참가 수락하기 | /api/app/acceptparticipants | POST |
| 파티참가 거절하기 | /api/app/denyparticipants | POST |
| 좋아요 버튼 활성화 | /api/app/likes | POST |
| 좋아요 버튼 비활성화 | /api/app/dislikes | POST |
| 좋아요 클릭한 모집글 리스트 불러오기 | /api/app/find/likes | POST |
| 특정 모집글의 좋아요 유무 조회 | /api/app/find/like/{id} | GET |

## Mypage-Controller

| 기능 설명 | URL | HTTP Method |
| --- | --- | --- |
| 내가 참여중인 모든글 조회 | /api/my | GET |
| 카테고리 별 게시물 조회(내가 쓴 글, 참여 중인 파티, 내 좋아요 목록) | /api/my/board/{myCategory} | GET |
| 내 모집글에 신청한 유저 리스트 | /api/my/party | POST |
| 특정 모집글에 대한 참가자리스트 조회 | /api/my/party/{id} | GET |

## User-Controller

| 기능 설명 | URL | HTTP Method |
| --- | --- | --- |
| 유저 찾기 | /api/users | GET |
| 최근 유저 찾기 | /api/users/current | GET |
| 유저 정보 수정 | /api/users/edit | POST |
| 이메일 인증 | /api/users/emails/authenticationRequest | POST |
| 이메일 코드 보내기 | /api/users/emails/codeChecked | POST |
| 로그인 | /api/users/login | POST |
| 회원가입 | /api/users/new | POST |