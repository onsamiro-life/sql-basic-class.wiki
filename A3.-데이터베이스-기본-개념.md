조금은 지루하지만, 그래도 데이터베이스란 무엇인가, 데이터베이스는 무엇으로 구성되는가 살펴볼 필요가 있어요.
[데이터베이스](https://www.oracle.com/kr/database/what-is-database/) 이 사이트에도 정의가 되어 있으니, 참고.

## 1. 개념
#### 1.1 데이터베이스의 개념
* 여러 사람이 공유하여 사용할 목적으로 체계화해 통합, 관리하는 데이터의 집합이다.(출처 : [데이터베이스](https://ko.wikipedia.org/wiki/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4))

#### 1.2. 데이터의 정의
*  데이터(자료)는 문자, 숫자, 소리, 그림, 영상, 단어 등의 형태로 된 의미 단위이다.(출처 : [자료](https://ko.wikipedia.org/wiki/%EC%9E%90%EB%A3%8C))

* 1.3. 데이터의 구성

|구성|설명|
|---|---|
|FIELD, ITEM, COLUMN, 속성(attribute)|사물의 성질, 특징 또는 본질적인 성질,의미적으로 분리되지 않는 최소 단위| 
|ROW, RECORD|연관된 필드의 모음|
|TABLE, Entity|연관된 레코드의 모음|

![image](https://user-images.githubusercontent.com/111207627/184758359-f6a316b6-9fa7-4d4c-ad3a-e05a8f42db8e.png)

#### 1.3 데이터베이스(Database)의 정의
* 연관된 테이블의 모음
* 여러 사람이 공유하고 사용할 목적으로 관리되는 정보들의 집합

#### 1.4 DBMS(Database Management System)의 정의
* 데이터베이스를 조작하는 소프트웨어
* 역할
- 데이터베이스를 관리하여 응용프로그램들이 데이터베이스를 공유하여 사용할 수 있는 환경을 제공
- 데이터베이스를 검색, 저장하는 기능 제공
- 응용 프로그램들이 데이터베이스에 접근할 수 있는 인터페이스 제공
- 복구기능과 보안성 기능 제공
* 종류
- Oracle, Tibero, Informix, MS SQLServer, MySQL, MariaDB 등 다양

#### 1.5 ERD(Entity Relationship Diagram)의 정의
* 데이블 구조와 연관관계를 보여주는 도표
![image](https://user-images.githubusercontent.com/111207627/184758932-0da7448a-b529-40db-b12f-9aae6d69082c.png)


## 2. SQL(Structured Query Language)
#### 2.1 SQL의 정의
* 데이터베이스를 관리하고 조작하는 질의 언어이다.
* 데이터베이스 조작이란? 데이터를 삽입(Create), 조회(Read), 갱신(Update), 삭제(Delete)하거나 사용자, 테이블, 인덱스 등을 CRUD하거나 등의 작업
#### 2.2 SQL 명령의 종류

|명령|설명|예|
|---|---|---|
|데이터 정의 언어(DDL,Data Defined Language)|테이블 구조를 정의한다.|CREATE, ALTER, DROP|
|데이터 조작언어(DML, Data Manipulation Language)|테이블 내용을 삽입, 조회, 갱신, 삭제한다|SELECT, INSERT, UPDATE, DELETE|
|데이터 제어 언어(DCL, Data Control Language)|데이터베이스를 관리한다.|GRANT, REVOKE|
|트랜잭션 제어 언어(TCL, Transaction Control Language)|트랜잭션을 관리한다.|COMMIT, ROLLBACK|

```sql
-- 고객테이블에서 남성인 고객명을 조회하시오
SELECT CUSTOMER_NM  --고객명
  FROM TB_CUSTOMER  --고객
 WHERE MV_FLG='M';  --남성
```
