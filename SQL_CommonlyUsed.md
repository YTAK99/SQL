> **기준:** MySQL 8.4 LTS / MariaDB·PostgreSQL·Oracle 비교  
> **참고:** 명령은 DBMS·버전에 따라 다를 수 있으며, 예제는 설명을 위해 독립적으로 작성한 것도 있다. 한 문서의 모든 SQL을 순서대로 실행하는 스크립트는 아니다.

## 목차

1. [SQL 기초와 주석](#01-sql-기초와-주석)
2. [DB·테이블 조회 및 생성](#02-db테이블-조회-및-생성)
3. [자료형과 제약조건](#03-자료형과-제약조건)
4. [테이블 수정·삭제](#04-테이블-수정삭제)
5. [INSERT / UPDATE / DELETE](#05-insert--update--delete)
6. [SELECT 기본](#06-select-기본)
7. [WHERE 조건](#07-where-조건)
8. [정렬·중복·페이징](#08-정렬중복페이징)
9. [집계 함수와 GROUP BY](#09-집계-함수와-group-by)
10. [JOIN](#10-join)
11. [서브쿼리·EXISTS·CTE](#11-서브쿼리existscte)
12. [문자열·숫자·날짜 함수](#12-문자열숫자날짜-함수)
13. [CASE·NULL 처리](#13-casenull-처리)
14. [집합 연산과 윈도 함수](#14-집합-연산과-윈도-함수)
15. [인덱스·VIEW·EXPLAIN](#15-인덱스viewexplain)
16. [트랜잭션·잠금](#16-트랜잭션잠금)
17. [권한·계정·백업 기초](#17-권한계정백업-기초)
18. [실무에서 자주 쓰는 패턴](#18-실무에서-자주-쓰는-패턴)
19. [SQL 보안·주의사항](#19-sql-보안주의사항)
20. [MySQL·MariaDB·PostgreSQL·Oracle 비교](#20-mysqlmariadbpostgresqloracle-비교)
21. [자주 하는 실수](#21-자주-하는-실수)
22. [공식 문서](#22-공식-문서)

---

## 01. SQL 기초와 주석

```sql
-- 한 줄 주석: SQL 공통으로 가장 무난
/* 여러 줄
   주석 */

SELECT 1 + 2 AS result;  -- 결과: 3
```

- MySQL·MariaDB의 `--` 주석은 뒤에 공백 등이 필요하므로 `-- 설명`처럼 작성.
- MySQL·MariaDB에서는 `#` 한 줄 주석도 가능하지만, **Oracle·PostgreSQL과 호환을 생각하면 `--`** 사용.
- 문장 끝 `;`은 명령어 구분자. SQL 클라이언트에서 여러 문장을 실행할 때 특히 중요.
- SQL 키워드는 대소문자를 대개 구분하지 않지만 **테이블·컬럼 이름의 대소문자 동작은 DBMS와 설정에 따라 달라질 수 있음**.

```sql
-- SQL 작성 순서 (기본)
SELECT column1, column2
FROM table_name
WHERE condition
GROUP BY column1
HAVING COUNT(*) >= 2
ORDER BY column1 DESC
LIMIT 10;
```

**자주 사용하는 분류**

| 종류 | 의미 | 대표 명령 |
|---|---|---|
| DDL | 구조 정의 | CREATE, ALTER, DROP, TRUNCATE |
| DML | 데이터 조작 | INSERT, UPDATE, DELETE |
| DQL | 데이터 조회(학습용 분류) | SELECT |
| DCL | 권한 제어 | GRANT, REVOKE |
| TCL | 트랜잭션 제어 | COMMIT, ROLLBACK, SAVEPOINT |

## 02. DB·테이블 조회 및 생성

### DB 조회·선택

```sql

-- 모든 테이블 조회 --
SELECT table_schema, table_name
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;


-- 모든 테이블과 컬럼 조회 --
SELECT table_name, column_name, data_type
FROM information_schema.columns
WHERE table_schema = 'public'
ORDER BY table_name, ordinal_position;


-- 특정 테이블의 모든 컬럼 조회
SELECT column_name, data_type
FROM information_schema.columns
WHERE table_schema = 'public'
AND table_name = 'userbasic'
ORDER BY ordinal_position;


-- 특정 테이블의 실제 데이터 조회 --
SELECT * FROM public.userbasic;

```


```sql
SHOW DATABASES;               -- MySQL / MariaDB: DB 목록
CREATE DATABASE school
    CHARACTER SET utf8mb4;
USE school;                   -- 현재 DB 선택
SELECT DATABASE();            -- 선택한 DB 확인

SHOW TABLES;                 -- 현재 DB의 테이블 목록
SHOW COLUMNS FROM student;   -- 컬럼 정보
DESCRIBE student;            -- 컬럼 정보(축약)
SHOW CREATE TABLE student;   -- 테이블 생성 SQL 보기
```

> 기존 Oracle 노트의 `SELECT * FROM tab;`은 **Oracle에서 주로 사용하는 테이블 목록 조회** 문법. MySQL에서는 `SHOW TABLES;` 사용.

### 테이블 생성: 기본키와 외래키

```sql
-- 참조되는 테이블(department)을 먼저 생성
CREATE TABLE department (
    dept_id VARCHAR(10) PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL,
    office VARCHAR(30)
);

CREATE TABLE student (
    stu_id VARCHAR(10) NOT NULL,
    resident_id VARCHAR(14),       -- 예시용. 실무에서는 민감정보 수집 최소화
    name VARCHAR(50) NOT NULL,
    school_year INT,
    address VARCHAR(100),
    dept_id VARCHAR(10),
    CONSTRAINT pk_student PRIMARY KEY (stu_id),
    CONSTRAINT fk_student_department FOREIGN KEY (dept_id)
        REFERENCES department(dept_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);

CREATE TABLE class (
    class_id VARCHAR(10) PRIMARY KEY,
    class_name VARCHAR(100) NOT NULL
);

CREATE TABLE takes (
    stu_id VARCHAR(10),
    class_id VARCHAR(10),
    grade CHAR(2),
    CONSTRAINT pk_takes PRIMARY KEY (stu_id, class_id),  -- 복합 기본키
    CONSTRAINT fk_takes_student FOREIGN KEY (stu_id)
        REFERENCES student(stu_id),
    CONSTRAINT fk_takes_class FOREIGN KEY (class_id)
        REFERENCES class(class_id)
);
```

- `PRIMARY KEY`: 중복 불가 + NULL 불가, 테이블당 하나(여러 컬럼으로 복합키 가능).
- `FOREIGN KEY`: 다른 테이블의 키를 참조하여 참조 무결성 관리. 보통 PK 또는 UNIQUE 키 참조 권장.
- `UNIQUE`: 중복을 막음. NULL의 취급은 DBMS에 따라 다를 수 있음.
- `NOT NULL`: 반드시 값 필요. 기본값이 없으면 해당 컬럼을 생략한 INSERT가 실패할 수 있음.
- `DEFAULT`: 값을 생략했을 때 사용할 기본값.
- `CHECK`: 값의 유효 범위 검증(MySQL 8.0.16 이상에서 적용).
- `ON DELETE CASCADE`: 부모 데이터 삭제 시 참조하는 자식 데이터도 삭제. **신중히 설정!**
- `ON DELETE SET NULL`: 부모 삭제 시 자식 외래키를 NULL로 변경(해당 컬럼이 NULL을 허용해야 함).
- `ON UPDATE CASCADE`: 부모 키 수정 시 자식 참조 값도 함께 갱신.
- 기존 메모의 `pk_department`라는 학생 테이블 PK 이름은 `pk_student`로 정정.

### 자동 증가 PK

```sql
CREATE TABLE member (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    nickname VARCHAR(50) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

- MySQL·MariaDB: `AUTO_INCREMENT`.
- PostgreSQL·Oracle: `GENERATED ... AS IDENTITY` 등을 사용(비교 항목 참고).

## 03. 자료형과 제약조건

| MySQL 자료형 | 용도 | 예시 |
|---|---|---|
| INT / BIGINT | 정수 | 나이, ID |
| DECIMAL(10,2) | 정확한 소수 | 가격 12345.67 |
| FLOAT / DOUBLE | 부동소수점 | 측정 데이터(정밀도 유의) |
| CHAR(n) | 고정 길이 문자열 | 코드 |
| VARCHAR(n) | 가변 길이 문자열 | 이름, 이메일 |
| TEXT | 긴 텍스트 | 본문 |
| DATE | 날짜 | 2026-11-05 |
| DATETIME | 날짜와 시각 | 2026-11-05 18:00:00 |
| TIMESTAMP | 타임존 변환 동작이 있는 시각 타입 | 기록 시각 |
| BOOLEAN | MySQL에서는 TINYINT(1)의 별칭 | true/false 관례 |
| JSON | JSON 문서 | 설정값 |
| BLOB | 바이너리 데이터 | 파일 내용 등 |

```sql
CREATE TABLE product (
    product_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    stock INT NOT NULL DEFAULT 0,
    CONSTRAINT chk_product_price CHECK (price >= 0),
    CONSTRAINT chk_product_stock CHECK (stock >= 0)
);
```

**주의:** 금액을 `FLOAT`로 다루면 부동소수점 오차가 발생할 수 있으므로 `DECIMAL`이 일반적으로 적합.

## 04. 테이블 수정·삭제

```sql
ALTER TABLE student ADD COLUMN age INT;            -- 컬럼 추가
ALTER TABLE student MODIFY COLUMN age SMALLINT;    -- MySQL: 컬럼 자료형 변경
ALTER TABLE student RENAME COLUMN age TO age_years; -- 컬럼명 변경
ALTER TABLE student DROP COLUMN age_years;         -- 컬럼 삭제

ALTER TABLE student ADD CONSTRAINT uq_student_name UNIQUE (name);
ALTER TABLE student DROP INDEX uq_student_name;    -- MySQL: UNIQUE 인덱스 제거

RENAME TABLE student TO students;                  -- 테이블명 변경
DROP TABLE IF EXISTS students;                     -- 테이블 자체 삭제(위험)
TRUNCATE TABLE takes;                              -- 모든 행 빠르게 제거(위험)
```

- `DROP TABLE`: 테이블 **구조와 데이터** 제거. 외래키로 참조되는 경우 제약 때문에 실패할 수 있음.
- `DELETE FROM table_name`: 행 삭제. `WHERE` 없으면 전 행 삭제.
- `TRUNCATE`: 전체 행 제거, MySQL에서는 DDL 성격으로 암묵적 COMMIT이 발생. 일반적인 ROLLBACK으로 복구 불가.
- MySQL의 다수 DDL은 **암묵적 COMMIT**을 일으키므로 트랜잭션 내부라도 주의.

## 05. INSERT / UPDATE / DELETE

```sql
-- 컬럼을 명시하는 방식 권장
INSERT INTO department (dept_id, dept_name, office)
VALUES ('920', '컴퓨터공학과', '201호');

INSERT INTO department (dept_id, dept_name, office)
VALUES ('921', '전자공학과', '202호'),
       ('922', '정보보호학과', '203호');

-- 컬럼 목록을 생략하면 테이블의 모든 컬럼 순서와 값 개수를 맞춰야 함: 비추천
-- INSERT INTO department VALUES ('923', '소프트웨어학과', '204호');
```

> 기존 노트의 “생략한 컬럼에는 무조건 NULL 입력”은 정확하지 않음. **DEFAULT 적용, NULL 삽입, 오류 발생** 중 스키마·설정에 따라 결정됨.

```sql
-- 수정: WHERE가 없으면 전체 행 갱신!
UPDATE student
SET school_year = school_year + 1;

UPDATE student
SET address = '서울', dept_id = '920'
WHERE stu_id = 'S001';

-- 삭제: WHERE가 없으면 전체 행 삭제!
DELETE FROM student WHERE stu_id = 'S001';
```

**안전한 순서:** 같은 `WHERE`로 `SELECT`하여 대상 확인 → 트랜잭션 시작 → `UPDATE`/`DELETE` → 결과 확인 → `COMMIT`.

### UPSERT: 있으면 수정, 없으면 삽입

```sql
-- UNIQUE(email) 또는 PRIMARY KEY 위반 시 UPDATE
INSERT INTO member (email, nickname)
VALUES ('a@example.com', 'A') AS incoming
ON DUPLICATE KEY UPDATE nickname = incoming.nickname;
```

- 위 별칭 기반 문법은 **MySQL 8.0.19+** 예시. MariaDB에서는 `VALUES(nickname)` 구문을 많이 사용.
- 고유키가 여러 개라면 어떤 충돌이 발생하는지 확인. 무분별한 UPSERT는 주의.

## 06. SELECT 기본

```sql
SELECT * FROM student;                        -- 전체 컬럼 조회
SELECT stu_id, name FROM student;            -- 특정 컬럼
SELECT name AS student_name FROM student;    -- 컬럼 별칭
SELECT DISTINCT dept_id FROM student;        -- 중복 제거
SELECT name, school_year + 1 AS next_year FROM student;
SELECT COUNT(*) AS total FROM student;       -- 전체 행 개수
```

- `*`는 실습에 편하지만 실무에서는 필요한 컬럼을 명시하는 편이 변경 대응·전송량·보안 면에서 유리.
- `DISTINCT`는 SELECT 결과 행에서 중복을 제거.

## 07. WHERE 조건

```sql
SELECT * FROM student WHERE school_year >= 3;
SELECT * FROM student WHERE dept_id = '920' AND school_year >= 2;
SELECT * FROM student WHERE dept_id = '920' OR dept_id = '921';
SELECT * FROM student WHERE NOT (school_year = 4);

SELECT * FROM student WHERE school_year BETWEEN 2 AND 4; -- 양 끝 포함
SELECT * FROM student WHERE dept_id IN ('920', '921');
SELECT * FROM student WHERE name LIKE '김%';             -- 김으로 시작
SELECT * FROM student WHERE name LIKE '%수';             -- 수로 끝남
SELECT * FROM student WHERE name LIKE '_영%';            -- 두 번째 글자가 영
SELECT * FROM student WHERE address IS NULL;           -- NULL 비교
SELECT * FROM student WHERE address IS NOT NULL;
```

| 연산자 | 뜻 |
|---|---|
| `=`, `<>` 또는 `!=` | 같음, 다름 |
| `>`, `<`, `>=`, `<=` | 비교 |
| `AND`, `OR`, `NOT` | 논리 |
| `IN (...)` | 목록 중 하나 |
| `BETWEEN a AND b` | a~b 포함 |
| `LIKE` | 패턴 검색(`%`: 여러 문자, `_`: 한 문자) |
| `IS NULL` | NULL 여부 확인 |

> `NULL = NULL`은 TRUE가 아님. NULL은 `IS NULL` / `IS NOT NULL`로 비교. `NOT IN`의 목록에 NULL이 있으면 예상 밖의 결과가 나올 수 있으므로 주의.

## 08. 정렬·중복·페이징

```sql
SELECT * FROM student ORDER BY school_year ASC;         -- 오름차순(기본)
SELECT * FROM student ORDER BY school_year DESC, name ASC;
SELECT DISTINCT school_year FROM student;
SELECT * FROM student ORDER BY stu_id LIMIT 10;          -- 상위 10개
SELECT * FROM student ORDER BY stu_id LIMIT 10 OFFSET 20; -- 21~30번째
```

- 페이징은 **일관된 정렬 기준**과 함께 사용해야 안정적.
- 큰 OFFSET은 성능이 나쁠 수 있어 커서/키셋 페이징을 고려.

## 09. 집계 함수와 GROUP BY

```sql
SELECT COUNT(*) AS total FROM student;
SELECT COUNT(address) AS with_address FROM student; -- NULL 제외
SELECT MIN(school_year), MAX(school_year), AVG(school_year) FROM student;
SELECT SUM(stock) FROM product;

SELECT dept_id, COUNT(*) AS cnt
FROM student
GROUP BY dept_id;

SELECT dept_id, COUNT(*) AS cnt
FROM student
WHERE school_year >= 2   -- 그룹화 전 행 필터
GROUP BY dept_id
HAVING COUNT(*) >= 3     -- 그룹화 후 필터
ORDER BY cnt DESC;
```

**WHERE vs HAVING**

- `WHERE`: 원본 행을 먼저 필터링.
- `HAVING`: 그룹 집계 결과를 필터링.
- MySQL의 `ONLY_FULL_GROUP_BY` 모드에서는 GROUP BY에 없는 비집계 컬럼 선택을 제한(기능적 종속성에 따른 예외 가능).

## 10. JOIN

다음처럼 **학생(student)**과 **학과(department)**를 연결한다고 가정.

```sql
-- INNER JOIN: 양쪽에 매칭되는 행만
SELECT s.stu_id, s.name, d.dept_name
FROM student AS s
INNER JOIN department AS d ON s.dept_id = d.dept_id;

-- LEFT JOIN: 왼쪽의 모든 학생 포함, 학과 없으면 NULL
SELECT s.name, d.dept_name
FROM student s
LEFT JOIN department d ON s.dept_id = d.dept_id;

-- 학과가 없는 학생
SELECT s.*
FROM student s
LEFT JOIN department d ON s.dept_id = d.dept_id
WHERE d.dept_id IS NULL;

-- 학생 + 수강 정보 + 강좌 정보
SELECT s.name, c.class_name, t.grade
FROM student s
JOIN takes t ON t.stu_id = s.stu_id
JOIN class c ON c.class_id = t.class_id;

-- CROSS JOIN: 모든 조합(행 수 급증 주의)
SELECT s.name, d.dept_name FROM student s CROSS JOIN department d;
```

**주의:** `LEFT JOIN` 이후 오른쪽 테이블의 조건을 `WHERE`로 거르면 의도치 않게 INNER JOIN처럼 동작할 수 있음. 포함 조건을 유지하려면 `ON`에 두는 게 적절한 경우가 많음.

## 11. 서브쿼리·EXISTS·CTE

```sql
-- 전체 평균 학년보다 높은 학생
SELECT * FROM student
WHERE school_year > (SELECT AVG(school_year) FROM student);

-- 학생이 하나 이상 있는 학과
SELECT * FROM department d
WHERE EXISTS (
    SELECT 1 FROM student s WHERE s.dept_id = d.dept_id
);

-- CTE: 임시 이름으로 결과 집합 정의
WITH dept_counts AS (
    SELECT dept_id, COUNT(*) AS student_count
    FROM student
    GROUP BY dept_id
)
SELECT * FROM dept_counts WHERE student_count >= 2;
```

- `IN (subquery)`: 여러 값 중 포함 여부.
- `EXISTS`: 서브쿼리가 한 행이라도 반환하는지 확인.
- CTE(`WITH`)는 복잡한 조회를 단계별로 읽기 좋게 만드는 데 유용.

## 12. 문자열·숫자·날짜 함수

```sql
-- 문자열: MySQL
SELECT CONCAT('Hello', ' ', 'SQL');
SELECT LENGTH('abc');            -- 바이트 길이
SELECT CHAR_LENGTH('가나다');     -- 문자 수(3)
SELECT UPPER('hello'), LOWER('HELLO');
SELECT SUBSTRING('abcdef', 2, 3); -- bcd, SQL 문자열 위치는 대개 1부터
SELECT REPLACE('Hello Java', 'Java', 'SQL');
SELECT TRIM('  abc  ');

-- 숫자
SELECT ABS(-5), ROUND(3.14159, 2), CEIL(3.2), FLOOR(3.8);
SELECT MOD(10, 3), POW(2, 3);

-- 날짜
SELECT CURRENT_DATE(), CURRENT_TIMESTAMP();
SELECT DATE_ADD(CURRENT_DATE(), INTERVAL 7 DAY);
SELECT DATEDIFF('2026-11-10', '2026-11-05'); -- 5일
SELECT DATE_FORMAT(CURRENT_TIMESTAMP(), '%Y-%m-%d');
```

- MySQL·MariaDB: `DATE_ADD`, `DATE_FORMAT` 사용.
- PostgreSQL: 날짜 + `INTERVAL '7 days'`, `TO_CHAR` 등 사용.
- Oracle: 날짜 연산, `TO_CHAR`, `ADD_MONTHS` 등을 사용.
- 날짜/시간 값은 **시간대와 타입(DATETIME/TIMESTAMP)**을 고려해서 저장.

## 13. CASE·NULL 처리

```sql
SELECT name,
       CASE
           WHEN school_year >= 4 THEN '졸업반'
           WHEN school_year >= 2 THEN '재학생'
           ELSE '신입생'
       END AS category
FROM student;

SELECT name, COALESCE(address, '주소 미등록') AS addr
FROM student;

SELECT NULLIF(10, 10);  -- NULL
```

- `COALESCE(a,b,...)`: 첫 번째 NULL이 아닌 값 반환(여러 DBMS 공통).
- `IFNULL(a,b)`: MySQL·MariaDB 편의 함수. 이식성을 고려하면 `COALESCE` 권장.
- Oracle은 빈 문자열 `''`을 NULL처럼 처리하는 경우가 있어 주의.

## 14. 집합 연산과 윈도 함수

```sql
-- MySQL 8.4: UNION, INTERSECT, EXCEPT 지원
SELECT dept_id FROM student
UNION
SELECT dept_id FROM department;

-- UNION ALL: 중복을 제거하지 않음
SELECT dept_id FROM student
UNION ALL
SELECT dept_id FROM department;

-- 윈도 함수: 집계값을 각 행과 함께 표시
SELECT stu_id, name, dept_id,
       ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY stu_id) AS seq
FROM student;

SELECT dept_id, name,
       COUNT(*) OVER (PARTITION BY dept_id) AS dept_students
FROM student;
```

- `ROW_NUMBER()`: 그룹마다 1, 2, 3... 순번.
- `RANK()`는 동점 시 다음 순위 건너뜀, `DENSE_RANK()`는 건너뛰지 않음.
- `UNION`은 중복 제거, `UNION ALL`은 유지(일반적으로 더 단순하고 빠름).

## 15. 인덱스·VIEW·EXPLAIN

```sql
CREATE INDEX idx_student_dept ON student(dept_id);
CREATE INDEX idx_student_dept_year ON student(dept_id, school_year);
SHOW INDEX FROM student;
DROP INDEX idx_student_dept ON student;

CREATE VIEW student_department AS
SELECT s.stu_id, s.name, d.dept_name
FROM student s LEFT JOIN department d ON s.dept_id = d.dept_id;

SELECT * FROM student_department;
DROP VIEW student_department;

EXPLAIN SELECT * FROM student WHERE dept_id = '920';
EXPLAIN ANALYZE SELECT * FROM student WHERE dept_id = '920';
```

- 인덱스: 검색·조인·정렬에 도움을 줄 수 있지만 추가 저장공간과 쓰기 비용 발생.
- 복합 인덱스 `(dept_id, school_year)`에서는 **왼쪽부터의 컬럼 순서**가 활용에 중요.
- `EXPLAIN`: 실행 계획 확인, `EXPLAIN ANALYZE`는 실제 실행이 수반될 수 있어 비용·부작용 주의.
- VIEW: 저장된 SELECT 정의(일반 VIEW는 물리적으로 결과를 저장하지 않음).

## 16. 트랜잭션·잠금

```sql
START TRANSACTION;

UPDATE product SET stock = stock - 1
WHERE product_id = 1 AND stock >= 1;

-- 실제 서비스에서는 변경된 행 수 검사, 주문 생성 등 추가 처리 필요
COMMIT;    -- 확정
-- ROLLBACK; -- 취소(확정 전에만)
```

```sql
START TRANSACTION;
SAVEPOINT before_change;
UPDATE product SET price = price + 100 WHERE product_id = 1;
ROLLBACK TO SAVEPOINT before_change;
COMMIT;
```

- ACID: Atomicity(원자성), Consistency(일관성), Isolation(격리성), Durability(지속성).
- MySQL InnoDB 기본적으로 **autocommit** 사용. 다중 명령을 묶으려면 트랜잭션을 명시.
- 동시 접근 문제에는 적절한 격리 수준·행 잠금·원자적 UPDATE 등이 필요.

```sql
START TRANSACTION;
SELECT * FROM product WHERE product_id = 1 FOR UPDATE;
-- 해당 행을 잠그고 작업(트랜잭션 종료 시 해제)
COMMIT;
```

> `FOR UPDATE`는 스토리지 엔진, 격리 수준, 인덱스 및 실행 계획의 영향을 받음. 무조건 행 하나만 잠긴다고 생각하지 말기.

## 17. 권한·계정·백업 기초

```sql
-- 관리 권한이 있는 계정에서 실행
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'change_this_password';
GRANT SELECT, INSERT, UPDATE, DELETE ON school.* TO 'app_user'@'localhost';
SHOW GRANTS FOR 'app_user'@'localhost';
REVOKE DELETE ON school.* FROM 'app_user'@'localhost';
```

- 계정과 비밀번호를 소스 저장소에 올리지 말 것.
- 애플리케이션 전용 계정에 **최소 권한**만 부여.
- 백업은 `mysqldump`와 서버별 백업 도구 등을 사용하고 **복원 테스트**가 중요.

```bash
# 예시: 쉘에서 실행(SQL 구문 아님)
mysqldump -u app_user -p school > school_backup.sql
mysql -u app_user -p school < school_backup.sql
```

> 백업·복원은 덤프 대상 객체, 권한, 문자셋, 트리거·루틴·이벤트, 대용량 DB의 일관성 등을 확인해야 함.

## 18. 실무에서 자주 쓰는 패턴

### 존재 여부 / 개수

```sql
SELECT EXISTS(SELECT 1 FROM member WHERE email = 'a@example.com') AS exists_email;
SELECT COUNT(*) FROM member WHERE email LIKE '%@example.com';
```

### 값이 없을 때만 기본값

```sql
SELECT nickname, COALESCE(nickname, '익명') FROM member;
```

### 날짜 범위 조회: 인덱스 사용 고려

```sql
-- 컬럼에 함수 적용 대신 반열린 구간을 활용하는 패턴
SELECT * FROM member
WHERE created_at >= '2026-11-01'
  AND created_at <  '2026-12-01';
```

### INSERT ... SELECT

```sql
-- 새로 만든 아카이브 테이블에 데이터를 복사한다고 가정
INSERT INTO member_archive (id, email, nickname)
SELECT id, email, nickname
FROM member
WHERE created_at < '2025-01-01';
```

### 조건부 업데이트(재고)

```sql
UPDATE product
SET stock = stock - 1
WHERE product_id = 1 AND stock > 0;
-- 애플리케이션에서 영향받은 행 수가 1인지 확인
```

## 19. SQL 보안·주의사항

### SQL 인젝션

```java
// Java JDBC: SQL 문자열 연결 대신 PreparedStatement 사용
String sql = "SELECT * FROM member WHERE email = ?";
PreparedStatement ps = conn.prepareStatement(sql);
ps.setString(1, email);
ResultSet rs = ps.executeQuery();
```

- 사용자 입력으로 `"... WHERE email = '" + input + "'"` 같이 SQL을 조립하지 말 것.
- 값은 **바인딩 파라미터** 사용. 테이블명·컬럼명·ORDER BY 방향 등 식별자에 대해서는 별도 허용 목록 검증 필요.
- 개인정보·인증정보는 최소 수집, 접근제어, 암호화, 로그 마스킹 등 적용.

### 수정·삭제 전 체크리스트

1. SELECT로 `WHERE`에 해당하는 행 확인
2. 트랜잭션 지원 여부 확인하고 START TRANSACTION
3. UPDATE / DELETE 실행
4. 영향받은 행 수와 변경 내용 확인
5. COMMIT 또는 ROLLBACK

## 20. MySQL·MariaDB·PostgreSQL·Oracle 비교

**기본 `SELECT`, `WHERE`, `JOIN`, `GROUP BY`, `INSERT`, `UPDATE`, `DELETE`는 대체로 공통**. 아래는 차이가 자주 나는 부분.

| 작업 | MySQL 8.4 | MariaDB | PostgreSQL | Oracle |
|---|---|---|---|---|
| 테이블 목록 | `SHOW TABLES` | `SHOW TABLES` | `\dt` (psql 명령) 또는 시스템 뷰 | `USER_TABLES` |
| 가변 문자열 | `VARCHAR(n)` | `VARCHAR(n)` | `VARCHAR(n)` | `VARCHAR2(n)` |
| 자동 증가 | `AUTO_INCREMENT` | `AUTO_INCREMENT` | `GENERATED ... AS IDENTITY` | `GENERATED ... AS IDENTITY` |
| 행 제한 | `LIMIT 10` | `LIMIT 10` | `LIMIT 10` | `FETCH FIRST 10 ROWS ONLY` |
| 문자열 연결 | `CONCAT(a,b)` | `CONCAT(a,b)` | `a || b` | `a || b` |
| NULL 치환 | `COALESCE` / `IFNULL` | `COALESCE` / `IFNULL` | `COALESCE` | `COALESCE` / `NVL` |
| 충돌 시 수정 | `ON DUPLICATE KEY UPDATE` | `ON DUPLICATE KEY UPDATE` | `ON CONFLICT DO UPDATE` | `MERGE` 등 |
| 새 행 반환 | `LAST_INSERT_ID()` 등 | `RETURNING` 지원 | `RETURNING` 지원 | `RETURNING ... INTO` 등 |
| 현재 시각 | `NOW()` | `NOW()` | `CURRENT_TIMESTAMP` | `SYSTIMESTAMP` 등 |
| 실행 계획 | `EXPLAIN` | `EXPLAIN` | `EXPLAIN` | `EXPLAIN PLAN` 등 |

### 표준별 실제 예제

**MySQL / MariaDB**

```sql
CREATE TABLE sample_user (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL
);
SELECT * FROM sample_user ORDER BY id LIMIT 5;
```

**PostgreSQL**

```sql
CREATE TABLE sample_user (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(50) NOT NULL
);
SELECT * FROM sample_user ORDER BY id LIMIT 5;
```

**Oracle**

```sql
CREATE TABLE sample_user (
    id NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR2(50) NOT NULL
);
SELECT * FROM sample_user ORDER BY id FETCH FIRST 5 ROWS ONLY;
```

### UPSERT 비교

**MySQL**

```sql
INSERT INTO member (email, nickname)
VALUES ('a@example.com', 'Alice') AS new_row
ON DUPLICATE KEY UPDATE nickname = new_row.nickname;
```

**MariaDB**

```sql
INSERT INTO member (email, nickname)
VALUES ('a@example.com', 'Alice')
ON DUPLICATE KEY UPDATE nickname = VALUES(nickname);
```

**PostgreSQL**

```sql
INSERT INTO member (email, nickname)
VALUES ('a@example.com', 'Alice')
ON CONFLICT (email) DO UPDATE SET nickname = EXCLUDED.nickname;
```

**Oracle**: 동일한 작업은 `MERGE INTO ... USING ... ON ... WHEN MATCHED ... WHEN NOT MATCHED ...` 형식으로 구현.

### MariaDB와 MySQL의 차이가 중요한 경우

1. **기본 CRUD·JOIN·집계:** 대부분 같은 문법으로 학습 가능.
2. **JSON:** MySQL은 네이티브 JSON 저장 방식, MariaDB의 `JSON`은 `LONGTEXT` 기반 별칭으로 저장·검증 특성이 다름.
3. **INSERT ... RETURNING:** MariaDB는 지원하지만 MySQL 8.4에서는 범용 INSERT RETURNING을 지원하지 않음.
4. **고급 DDL·함수·옵티마이저·복제·인증:** 차이가 계속 커지고 있으므로 **실제 설치 버전 공식 문서 확인**.
5. **서버 교체:** 최신 MySQL ↔ MariaDB를 무조건 드롭인 대체 가능하다고 가정하지 말 것.

> 요약: **학습은 MySQL 한 가지를 기준으로 해도 충분**, MariaDB는 차이 나는 기능만 따로 확인. PostgreSQL과 Oracle은 이식 시 데이터 타입·함수·DDL·페이징 문법을 중점 비교.

## 21. 자주 하는 실수

| 실수 | 올바른 이해 |
|---|---|
| `CREATE TABLE student;` | 일반적으로 컬럼 정의 등 필요: `CREATE TABLE student (id INT);` |
| `--주석` | MySQL·MariaDB는 `-- 주석`처럼 공백 사용 |
| Oracle의 `VARCHAR2`를 MySQL에 그대로 사용 | MySQL에서는 `VARCHAR` 권장 |
| `= NULL` | `IS NULL` |
| `DELETE FROM student;` | **모든 행 삭제**. 조건 먼저 확인 |
| `UPDATE student SET ...;` | **모든 행 수정**. 의도 여부 확인 |
| 생략한 INSERT 컬럼은 무조건 NULL | DEFAULT 적용 또는 오류 가능 |
| `COUNT(column)` = `COUNT(*)` | `COUNT(column)`은 NULL 제외 |
| 정렬 없는 `LIMIT`으로 첫 10행 보장 | 결과 순서는 보장되지 않음. `ORDER BY` 필요 |
| LEFT JOIN 뒤 WHERE 조건 | 오른쪽 조건으로 매칭 없는 행을 제거할 수 있음 |
| DDL도 항상 ROLLBACK 가능 | MySQL DDL은 암묵적 COMMIT이 흔함 |
| `FLOAT`로 금액 처리 | `DECIMAL` 사용 고려 |
| 인덱스는 많을수록 좋다 | 쓰기·저장 비용과 선택도 검토 |
| MySQL과 MariaDB는 완전히 동일 | 기초는 유사, 최신 고급 기능은 차이 |

## 22. 공식 문서

- MySQL 8.4 Reference Manual: https://dev.mysql.com/doc/refman/8.4/en/
- MariaDB Server Documentation: https://mariadb.com/docs/server/
- MariaDB vs MySQL Compatibility: https://mariadb.com/docs/release-notes/community-server/about/compatibility-and-differences/mariadb-vs-mysql-compatibility
- PostgreSQL Documentation: https://www.postgresql.org/docs/current/
- Oracle Database SQL Language Reference: https://docs.oracle.com/en/database/oracle/oracle-database/

---

**복습 추천 순서:** SELECT/WHERE → INSERT/UPDATE/DELETE → JOIN → GROUP BY/HAVING → 서브쿼리 → 제약조건/인덱스 → 트랜잭션.  
**주의:** 예제의 테이블·컬럼은 학습용이며, 실제 DB에서 실행하기 전 반드시 스키마·권한·데이터를 확인.
