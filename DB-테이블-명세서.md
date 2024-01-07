# 테이블 명세서

[DB테이블 명세.pdf](https://github.com/youngboyclub/honbab-mumcha/files/13387453/DB.pdf)


<h2>USER</h2>

key | 컬럼설명 | 컬럼명(영어) | 타입 | NULL | 비고
-- | -- | -- | -- | -- | --
PK | 사용자번호 | USER_ID | BIGINT | NOT NULL |  
  | 생성일 | REG_DATE | DATETIME | NOT NULL |  
  | 아이디 | USER_EMAIL | VARCHAR(255) | NOT NULL |  
  | 비밀번호 | USER_PWD | VARCHAR(255) | NOT NULL |  
  | 이름 | USER_NAME | VARCHAR(255) | NOT NULL |  
  | 생년월일 | BIRTHDAY | DATETIME | NOT NULL |  
  | 휴대폰번호 | PHONE_NUMBER | VARCHAR(255) | NOT NULL |  
  | 거주지역(주소) | ADDRESS | VARCHAR(255) | NULL |  
  | 성별 | GENDER | VARCHAR(255) | NOT NULL |  
  | MBTI | MBTI | VARCHAR(32) | NULL |  


<h2>LIKES</h2>

key | 컬럼설명 | 컬럼명(영어) | 타입 | NULL | 비고
-- | -- | -- | -- | -- | --
PK | 찜번호 | LIKE_ID | BIGINT | NOT NULL | AI
FK | 사용자 번호 | USER_ID | BIGINT | NOT NULL |  
FK | 모집글 번호 | BOARD_ID | BIGINT | NOT NULL |  
  | 등록일 | REG_DATE | DATETIME | NOT NULL |  
  | 찜 상태 | STATUS | INT | NOT NULL | default : 0


<h2>PARTICIPANTS</h2>

key | 컬럼설명 | 컬럼명(영어) | 타입 | NULL | 비고
-- | -- | -- | -- | -- | --
PK | 참가번호 | PARTICIPANTS_ID | BIGINT | NOT NULL | AI
FK | 사용자번호 | USER_ID | BIGINT | NOT NULL |  
FK | 모집글 번호 | BOARD_ID | BIGINT | NOT NULL |  
  | 참여상태 | STATUS | INT | NULL | default : 0
accept : 1 |   |   |   |   |  
reject : -1 |   |   |   |   |  

<h2>PARTYBOARD</h2>

key | 컬럼설명 | 컬럼명(영어) | 타입 | NULL | 비고
-- | -- | -- | -- | -- | --
PK | 모집글 번호 | BOARD_ID | BIGINT | NOT NULL | AI
FK | 사용자 번호 | USER_ID | BIGINT | NOT NULL |  
  | 등록일 | REG_DATE | DATETIME | NOT NULL |  
  | 제목 | TITLE | VARCHAR(32) | NOT NULL |  
  | 내용 | CONTENT | VARCHAR(2000) | NOT NULL |  
  | 모임시간 | TIME | DATETIME | NOT NULL |  
  | 모임날짜 | MEET_DATE | DATETIME | NOT NULL |  
  | 음식 카테고리 | FOOD_CATEGORY | VARCHAR(100) | NOT NULL |  
  | 장소카테고리 | PLACE_CATEGORY | VARCHAR(255) | NOT NULL |  
  | 모집상태 | STATUS | INT | NOT NULL | default : 0
accept : 1 |   |   |   |   |  
reject : -1 |   |   |   |   |  
  | 모집인원 | PEOPLE | INT | NOT NULL |  
  | 식당이름 | RESTRAUNT_NAME | VARCHAR(255) | NOT NULL |  
  | 식당주소 | RESTRAUNT_ADDRESS | VARCHAR(255) | NOT NULL |  
  | 조회수 | HIT | BIGINT | NOT NULL | default : 0
  | 최종수정일 | LAST_MODIFIED | DATETIME | NOT NULL |  
  | 주소X좌표 | LOCATION_X | VARCHAR(255) | NOT NULL |  
  | 주소Y좌표 | LOCATION_Y | VARCHAR(255) | NOT NULL |  


<h2>REVIEW(기능 추가 예정)</h2>

key | 컬럼설명 | 컬럼명(영어) | 타입 | NULL | 비고
-- | -- | -- | -- | -- | --
PK | 리뷰번호 | REVIEW_NO | BIGINT | NOT NULL |  
FK | 모집글 번호 | BOARD_NO | BIGINT | NOT NULL |  
FK | 파일 번호 | FILE_NO | BIGINT | NOT NULL |  
  | 내용 | CONTENT | VARCHAR(2000) | NULL |  
  | 별점 | RATE | INT | NOT NULL |  
  | 작성일 | REG_DATE | DATETIME | NULL |  
  | 조회수 | HIT | INT | NULL |  


<h2>REPLY(기능 추가 예정)</h2>

key | 컬럼설명 | 컬럼명(영어) | 타입 | NULL | 비고
-- | -- | -- | -- | -- | --
PK | 댓글번호 | REPLY_ID | BIGINT | NOT NULL |  
FK | 사용자번호 | USER_ID | BIGINT | NOT NULL |  
  | 페이지 유형 | PAGE_TYPE | INT | NULL |  
  | 내용 | CONTENT | VARCHAR(2000) | NULL |  
  | 등록일 | REG_DATE | DATETIME | NOT NULL |  


