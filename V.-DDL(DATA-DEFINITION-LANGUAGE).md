* 테이블과 같은 데이터 구조를 정의하는 데 사용되는 명령어들. 구조를 생성, 변경, 삭제하는 명령어들을 DDL 이라고함
  DDL 명령어를 사용하려면 주요 데이터 형식을 이해할 필요가 있습니다.

## 1. 주요 데이터 형식
#### 문자형 데이터 타입

|데이터타입|설명|예|
|---|---|---|
|CHAR(n)|고정길이 문자 / 최대 2000byte / 디폴트 값은 1byte|GENDER CHAR(1) DEFAULT 'F'|
|VARCHAR2(n)| 가변길이 문자 / 최대 4000BYTE / 디폴트 값은 1byte |NAME VARCHAR2(10) |
|CLOB|대용량 텍스트 데이터 타입(최대 4Gbyte)|

#### 숫자형 데이터 타입

|데이터 타입|설명|예|
|---|---|---|
|NUMBER(P,S)|가변숫자 / P (1 ~ 38, 디폴트 : 38) / S (-84 ~ 127, 디폴트 값 : 0)  / 최대 22byte|AMT NUMBER(12, 2)|

#### 날짜 데이터 타입

|데이터 타입|설명|예|
|---|---|---|
|DATE|BC 4712년 1월 1일부터 9999년 12월 31일, 연, 월, 일, 시, 분, 초 까지 입력 가능|BIRTHDAY DATE()|
|TIMESTAMP|연도, 월, 일, 시, 분, 초 + 밀리초까지 입력가능|CREATE_DT TIMESTAMP()|

#### LOB 데이터 타입

|데이터 타입|설명|예|
|---|---|---|
|CLOB |문자형 대용량 객체 고정길이와 가변길이 문자집합 지원|CONTENTS CLOB|
|BLOB |이진형 대용량 객체|PICTURE BLOB|

## 2. DDL 명령어
#### CREATE TABLE : 테이블 생성
```
--------------------------------------------------
-- 고객 테이블
--------------------------------------------------

CREATE TABLE TB_CUSTOMER
(
  CUSTOMER_CD      CHAR(7 BYTE)                 NOT NULL,   -- 고객코드
  CUSTOMER_NM      VARCHAR2(10 BYTE)            NOT NULL,   -- 고객명
  MW_FLG           CHAR(1 BYTE)                 NOT NULL,   -- 성별구분
  BIRTH_DAY        CHAR(8 BYTE)                 NOT NULL,   -- 생일
  PHONE_NUMBER     VARCHAR2(16 BYTE),                       -- 전화번호
  EMAIL            VARCHAR2(30 BYTE),                       -- EMAIL
  TOTAL_POINT      NUMBER(10),                              -- 누적포인트
  REG_DTTM         CHAR(14 BYTE)                            -- 등록일
);
```
#### ALTER TABLE : 테이블 수정
```
CREATE UNIQUE INDEX PK_TB_CUSTOMER ON TB_CUSTOMER (CUSTOMER_CD);
ALTER TABLE TB_CUSTOMER ADD (CONSTRAINT PK_TB_CUSTOMER PRIMARY KEY (CUSTOMER_CD));
```
#### DROP TABLE : 테이블 삭제
#### TRUNCCATE TABLE : 테이블 데이터 삭제
