- [테이블 명세서](https://www.notion.so/teamsparta/1ca2dc3ef5148049ba7cc3d34e2a7287)





<html>
<body>
<!--StartFragment--><h2>📌 <strong>테이블 구조 요약</strong></h2>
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


<!-- notionvc: 906c7a73-42f6-4b87-abfa-ea3a5b404d09 --><!--EndFragment-->
</body>
</html>
