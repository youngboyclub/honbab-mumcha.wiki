# 테이블 명세서
[DB 테이블 명세서.pdf](https://drive.google.com/file/d/1k2JBx9n4l7rlIgHAvgpla_PAImU2mC5y/view?usp=drive_link)

## PARTYBOARD

| key | 컬럼설명 | 컬럼명(영어) | 타입 | NULL | 비고 |
| --- | --- | --- | --- | --- | --- |
| PK | 모집글 번호 | BOARD_ID | BIGINT | NOT NULL | AI |
| FK | 사용자 번호 | USER_ID | BIGINT | NOT NULL |  |
|  | 등록일 | REG_DATE | DATETIME(6) | NOT NULL |  |
|  | 제목 | TITLE | VARCHAR(255) | NOT NULL |  |
|  | 내용 | CONTENT | VARCHAR(2000) | NOT NULL |  |
|  | 모임시간 | TIME | TIME | NOT NULL |  |
|  | 모임날짜 | MEET_DATE | DATETIME(6) | NOT NULL |  |
|  | 음식 카테고리 | FOOD_CATEGORY | VARCHAR(255) | NOT NULL |  |
|  | 장소카테고리 | PLACE_CATEGORY | VARCHAR(255) | NOT NULL |  |
|  | 모집상태 | STATUS | INT | NOT NULL | default: 0, accept: 1, accept: 1 |
|  | 모집인원 | PEOPLE | INT | NOT NULL |  |
|  | 식당이름 | RESTAURANT_NAME | VARCHAR(255) | NOT NULL |  |
|  | 식당주소 | RESTAURANT_ADDRESS | VARCHAR(255) | NOT NULL |  |
|  | 조회수 | HIT | BIGINT | NOT NULL | default: 0 |
|  | 최종수정일 | LAST_MODIFIED | DATETIME(6) | NOT NULL |  |
|  | 주소X좌표 | LOCATION_X | VARCHAR(255) | NOT NULL |  |
|  | 주소Y좌표 | LOCATION_Y | VARCHAR(255) | NOT NULL |  |

## USERS

| key | 컬럼설명 | 컬럼명(영어) | 타입 | NULL | 비고 |
| --- | --- | --- | --- | --- | --- |
| PK | 사용자번호 | USER_ID | BIGINT | NOT NULL |  |
|  | 생성일 | REG_DATE | DATETIME(6) | NOT NULL |  |
|  | 아이디 | USER_EMAIL | VARCHAR(255) | NOT NULL |  |
|  | 비밀번호 | USER_PWD | VARCHAR(255) | NOT NULL |  |
|  | 이름 | USER_NAME | VARCHAR(255) | NOT NULL |  |
|  | 생년월일 | BIRTHDAY | DATE | NOT NULL |  |
|  | 휴대폰번호 | PHONE_NUMBER | VARCHAR(255) | NOT NULL |  |
|  | 거주지역(주소) | ADDRESS | VARCHAR(255) | NULL |  |
|  | 성별 | GENDER | VARCHAR(255) | NOT NULL |  |
|  | MBTI | MBTI | VARCHAR(255) | NULL |  |

## PARTICIPANTS

| key | 컬럼설명 | 컬럼명(영어) | 타입 | NULL | 비고 |
| --- | --- | --- | --- | --- | --- |
| PK | 참가번호 | PARTICIPANTS_ID | BIGINT | NOT NULL | AI |
| FK | 사용자번호 | USER_ID | BIGINT | NOT NULL |  |
| FK | 모집글 번호 | BOARD_ID | BIGINT | NOT NULL |  |
|  | 참여상태 | STATUS | INT | NOT NULL | default: 0, accept: 1, reject: -1 |

## LIKES

| key | 컬럼설명 | 컬럼명(영어) | 타입 | NULL | 비고 |
| --- | --- | --- | --- | --- | --- |
| PK | 찜번호 | LIKE_ID | BIGINT | NOT NULL | AI |
| FK | 사용자 번호 | USER_ID | BIGINT | NOT NULL |  |
| FK | 모집글 번호 | BOARD_ID | BIGINT | NOT NULL |  |
|  | 등록일 | REG_DATE | DATETIME(6) | NOT NULL |  |

## REVIEW(기능 추가 예정)

| key | 컬럼설명 | 컬럼명(영어) | 타입 | NULL | 비고 |
| --- | --- | --- | --- | --- | --- |
| PK | 리뷰번호 | REVIEW_NO | BIGINT | NOT NULL |  |
| FK | 모집글 번호 | BOARD_NO | BIGINT | NOT NULL |  |
| FK | 파일 번호 | FILE_NO | BIGINT | NOT NULL |  |
|  | 내용 | CONTENT | VARCHAR(2000) | NULL |  |
|  | 별점 | RATE | INT | NOT NULL |  |
|  | 작성일 | REG_DATE | DATETIME(6) | NULL |  |
|  | 조회수 | HIT | INT | NULL |  |

## REPLY(기능 추가 예정)

| key | 컬럼설명 | 컬럼명(영어) | 타입 | NULL | 비고 |
| --- | --- | --- | --- | --- | --- |
| PK | 댓글번호 | REPLY_ID | BIGINT | NOT NULL |  |
| FK | 사용자번호 | USER_ID | BIGINT | NOT NULL |  |
|  | 페이지 유형 | PAGE_TYPE | INT | NULL |  |
|  | 내용 | CONTENT | VARCHAR(2000) | NULL |  |
|  | 등록일 | REG_DATE | DATETIME(6) | NOT NULL |  |