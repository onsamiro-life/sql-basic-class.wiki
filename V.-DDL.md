* DDL(DATA DEFINITION LANGUAGE)이란 ? 테이블과 같은 데이터 구조를 정의하는데 사용되는 명령어들. 구조를 생성, 변경, 삭제하는 명령어들을 DDL 이라고함
  DDL 명령어를 사용하려면 주요 데이터 형식을 이해할 필요가 있습니다.

## 1. 주요 데이터 형식
#### 1.1 문자형 데이터 타입

|데이터타입|설명|예|
|---|---|---|
|CHAR(n)|고정길이 문자 / 최대 2000byte / 디폴트 값은 1byte|GENDER CHAR(1) DEFAULT 'F'|
|VARCHAR2(n)| 가변길이 문자 / 최대 4000BYTE / 디폴트 값은 1byte |NAME VARCHAR2(10) |
|CLOB|대용량 텍스트 데이터 타입(최대 4Gbyte)|

#### 1.2 숫자형 데이터 타입

|데이터 타입|설명|예|
|---|---|---|
|NUMBER(P,S)|가변숫자 / P (1 ~ 38, 디폴트 : 38) / S (-84 ~ 127, 디폴트 값 : 0)  / 최대 22byte|AMT NUMBER(12, 2)|

#### 1.3 날짜 데이터 타입

|데이터 타입|설명|예|
|---|---|---|
|DATE|BC 4712년 1월 1일부터 9999년 12월 31일, 연, 월, 일, 시, 분, 초 까지 입력 가능|BIRTHDAY DATE()|
|TIMESTAMP|연도, 월, 일, 시, 분, 초 + 밀리초까지 입력가능|CREATE_DT TIMESTAMP()|

#### 1.4 LOB 데이터 타입

|데이터 타입|설명|예|
|---|---|---|
|CLOB |문자형 대용량 객체 고정길이와 가변길이 문자집합 지원|CONTENTS CLOB|
|BLOB |이진형 대용량 객체|PICTURE BLOB|

## 2. DDL 명령어
#### 2.1 CREATE TABLE : 테이블 생성
```sql
--------------------------------------------------
-- 고객 테이블
--------------------------------------------------

CREATE TABLE TB_CUSTOMER
(
  CUSTOMER_CD      CHAR(7 BYTE)                 NOT NULL,   -- 고객코드
  CUSTOMER_NM      VARCHAR2(10 BYTE)            NOT NULL    -- 고객명
);
```
* 제약조건(CONSTRAINT)

|구분|설명|
|---|---|
|PRIMARY KEY(기본키)|테이블 저장시 각 행을 고유하게 식별하기 위한 기본키(중복 불가)(NULL 입력불가)|
|UNIQUE KEY(고유키)|테이블에 저장된 행 데이터를 고유하게 식별하기 위한 고유키(NULL은 중복 허용)|
|NOT NULL|NULL값 입력 금지|
|CHECK|입력할 수 있는 값의 범위등을 제한  EX) GENDER 'F'OR 'M'|
|FOREIGN KEY(외래키)|관계형 데이터베이스에서 테이블간의 관계를 정의하기 위해 기본키를 다른 테이블의 외래키로 복사하는 경우|

#### 2.2 ALTER TABLE : 테이블 수정
```sql
ALTER TABLE TB_CUSTOMER ADD (CONSTRAINT PK_TB_CUSTOMER PRIMARY KEY (CUSTOMER_CD));
ALTER TABLE 테이블명 ADD 추가할 칼럼명 데이터유형;
ALTER TABLE 테이블명 DROP COLUNM 삭제할 칼럼명; 
ALTER TABLE 테이블명 MODITY(대상칼럼명 데이터유형); 
ALTER TABLE 테이블명 RENAME COLUMN 변경해야할 칼럼명 TO 새로운 칼럼명; 
ALTER TABLE 테이블명 DROP CONSTRAINT 삭제할 제약조건명
```

#### 2.3 RENAME TABLE : 테이블명 변경
```sql
RENAME 변경전 테이블 명 TO 변경후 테이블명
```

#### 2.4 DROP TABLE : 테이블 삭제
```sql
DROP TABLE 테이블명 [CASCADE]
```
* CASCADE CONSTRAINT옵션은 해당 테이블과 관계가 있었던 참조되는 제약조건에 대해서도 삭제한다는 의미

#### 2.5 TRUNCATE TABLE : 테이블 데이터 삭제
```sql
TRUNCATE TABLE 테이블명;
```
* 테이블의 데이터를 삭제하고, 저장 공간을 재사용 가능하도록 해제
* 트리거나 무결성 제약에 영향을 주지 않음
* ROLLBACK 정보를 만들지 않으므로 ROLLBACK 불가능, 대신 빠름