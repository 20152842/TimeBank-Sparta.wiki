- [테이블 명세서](https://www.notion.so/teamsparta/1ca2dc3ef5148049ba7cc3d34e2a7287)


<html>
<body>
<!--StartFragment--><hr>
<p><strong>1. 사용자 테이블 (<code>users</code>)</strong></p>

필드명 | 데이터 타입 | 설명
-- | -- | --
user_id | BIGINT (PK) | 사용자 ID (기본키)
username | VARCHAR(50) | 사용자 이름
password | VARCHAR(255) | 암호화된 비밀번호
email | VARCHAR(100) | 이메일 주소
phone_number | VARCHAR(20) | 전화번호
user_role | ENUM('ROLE_USER', 'ROLE_ADMIN') | 사용자 역할
trust_score | FLOAT | 신뢰도 점수


<!-- notionvc: 743df3b9-45e9-4b46-97f8-d820bc1d024e --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3><strong>2. 사용자 프로필 테이블 (<code>user_profiles</code>)</strong></h3>

필드명 | 데이터 타입 | 설명
-- | -- | --
profile_id | BIGINT (PK) | 프로필 ID (기본키)
user_id | BIGINT (FK) | 사용자 ID (외래키)
nickname | VARCHAR(10) | 사용자 닉네임
help_services | TEXT | 제공 가능한 서비스 유형
need_services | TEXT | 필요한 서비스 유형
location | VARCHAR(255) | 위치 정보
introduction | TEXT | 자기소개


<!-- notionvc: c5800ad4-af1c-480c-b540-cd32f2965ba4 --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><hr>
<h3><strong>3. 시간 포인트 관리 테이블 (<code>time_accounts</code>)</strong></h3>

필드명 | 데이터 타입 | 설명
-- | -- | --
account_id | BIGINT (PK) | 계정 ID (기본키)
user_id | BIGINT (FK) | 사용자 ID (외래키)
total_points | INT | 총 보유 포인트
available_points | INT | 사용 가능한 포인트
held_points | INT | 임시 차감된 포인트


<hr>
<!-- notionvc: 124441c4-106f-4039-b732-1b880a12ec78 --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><hr>
<h3><strong>4. 포인트 거래 내역 테이블 (<code>point_transactions</code>)</strong></h3>

필드명 | 데이터 타입 | 설명
-- | -- | --
transaction_id | BIGINT (PK) | 거래 ID (기본키)
account_id | BIGINT (FK) | 계정 ID (외래키)
transaction_type | ENUM('CREDIT', 'DEBIT', 'HOLD', 'RELEASE') | 거래 유형
amount | INT | 거래 포인트 수량
transaction_reason | VARCHAR(255) | 거래 이유 (예: 가입 보너스)
related_transaction_id | BIGINT (FK, NULLABLE) | 관련 거래 ID


<hr>
<!-- notionvc: 59e415be-08c5-4a30-8a56-d972e3138c4f --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><hr>
<h3><strong>5. 도움 요청 글 테이블 (<code>help_requests</code>)</strong></h3>

필드명 | 데이터 타입 | 설명
-- | -- | --
request_id | BIGINT(PK) | 요청 ID (기본키)
requester_id | BIGINT | 요청자 ID
title | VARCHAR(255) | 요청 제목
description | TEXT | 요청 설명
required_time | INT | 필요한 시간 (단위: 분)
location | VARCHAR(255) | 요청 장소
scheduled_datetime | DATETIME | 요청 예정 시간
requested_points | INT | 가격
status | ENUM('OPEN', 'IN_PROGRESS', 'COMPLETED', 'CANCELLED') | 요청 상태


<hr>
<!-- notionvc: 5caf0987-8cc0-46a5-b69b-578129276297 --><!--EndFragment-->
</body>
</html>



<html>
<body>
<!--StartFragment--><hr>
<h3><strong>6. 서비스 신청자 테이블 (<code>helper</code>)</strong></h3>

필드명 | 데이터 타입 | 설명
-- | -- | --
helper_id | BIGINT (PK) | 신청 ID (기본키)
user_id | BIGINT (FK) | 요청 ID (외래키)
help_requests_id | BIGINT (FK) | 작성글 ID (외래키)
status | ENUM('APPLIED', 'ACCEPTED', 'DECLINED', 'CANCELLED') | 신청 상태


<hr>
<!-- notionvc: f252c545-4b70-4221-b39b-caead231e7f5 --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><hr>
<h3><strong>7. 서비스 실제 거래 테이블 (<code>help_trading</code>)</strong></h3>

필드명 | 데이터 타입 | 설명
-- | -- | --
transaction_id | BIGINT(PK) | 거래 ID (기본키)
request_id | BIGINT | 요청 ID
requester_id | BIGINT | 요청자 ID
helper_id | BIGINT | 제공자 ID
start_time | DATETIME | 서비스 시작 시간
end_time | DATETIME | 서비스 종료 시간
actual_points | INT | 실제 정산된 포인트
requester_approval | BOOLEAN | 요청자 승인 여부
provider_approval | BOOLEAN | 제공자 확인 여부
status | ENUM('IN_PROGRESS', 'COMPLETED', 'DISPUTED', 'CANCELLED') | 거래 상태


<!-- notionvc: f79d2000-2339-4419-a60f-d064ad86bbd5 --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><hr>
<h3><strong>8. 리뷰 및 평점 테이블 (<code>reviews</code>)</strong></h3>

필드명 | 데이터 타입 | 설명
-- | -- | --
review_id | BIGINT (PK) | 리뷰 ID (기본키)
transaction_id | BIGINT (FK) | 거래 ID (외래키)
reviewer_id | BIGINT (FK) | 리뷰 작성자 ID (외래키)
reviewee_id | BIGINT (FK) | 리뷰 대상 ID (외래키)
rating | TINYINT (1~5) | 평점 (1~5점)
comment | TEXT | 리뷰 내용


<hr>
<!-- notionvc: 75b87506-3036-4277-9f04-598e043d898e --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><hr>
<h3><strong>9. 알림 테이블 (<code>notifications</code>)</strong></h3>

필드명 | 데이터 타입 | 설명
-- | -- | --
notification_id | BIGINT (PK) | 알림 ID (기본키)
recipient_id | BIGINT (FK) | 수신자 ID (외래키)
sender_id | BIGINT (FK, NULLABLE) | 발신자 ID (외래키, 시스템 알림일 경우 NULL)
notification_type | ENUM('SERVICE_REQUEST', 'TRANSACTION_UPDATE', 'POINT_UPDATE', 'ADMIN_NOTICE') | 알림 유형
message | TEXT | 알림 메시지
is_read | BOOLEAN | 읽음 여부


<!-- notionvc: 2fc679f0-1ddd-45b7-a5ec-e7b09340296b --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><hr>
<h2>📌 <strong>테이블 구조 요약</strong></h2>
<h3><strong>1. 사용자 테이블 (<code>users</code>)</strong></h3>

필드명 | 데이터 타입 | 설명
-- | -- | --
user_id | BIGINT (PK) | 사용자 ID (기본키)
username | VARCHAR(50) | 사용자 이름
password | VARCHAR(255) | 암호화된 비밀번호
email | VARCHAR(100) | 이메일 주소
phone_number | VARCHAR(20) | 전화번호
user_role | ENUM('ROLE_USER', 'ROLE_ADMIN') | 사용자 역할
trust_score | FLOAT | 신뢰도 점수


<!-- notionvc: 87515001-a969-4699-9511-647d1394e398 --><!--EndFragment-->
</body>
</html>