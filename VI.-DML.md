* DML(DATA DEFINITION LANGUAGE) 이란? 데이터베이스에 들어있는 데이터를 조회하거나, 삽입, 삭제, 수정 등 데이터에 변형을 가하는 종류의 명령어를 의미합니다.

## 1. 조회(SELECT)
#### 1.1 SELECT 문의 문장 구조

|SELECT 문|필수|실행순서|설명|
|---|---|---|---|
|SELECT|필수|5|칼럼 표현, 각각의 칼럼명을 기술하거나, '*'는 대상 테이블의 모든 칼럼을 의미 |
|FROM|필수|1|해당 데이터가 있는 ENTITY(EX 테이블) |
|WHERE |옵션|2|조회할 데이터의 조건, N개의 조건인 경우 AND 연산자로 이어서 작성|
|GROUP BY|옵션|3|원하는 데이터의 가공을 위해 집계의 기준 칼럼|
|HAVING|옵션|4|GROUP BY 절의에 대한 추출 조건|
|ORDER BY|옵션|6|추출된 칼럼에서 정렬 처리|

* '*'는 Wildcard라고 함.

#### 1.2 예시
```sql
SELECT CUSTOMER_CD                -- 고객코드
     , SUM(POINT) AS TOT_POINT    -- 포인트 총합
  FROM TB_POINT                   -- 포인트 테이블
 WHERE REG_DTTM> '20180101000000' -- 포인트 조회 조건
GROUP BY CUSTOMER_CD              -- 고객코드 기준으로 집계
HAVING SUM(POINT)> 30             -- 고객코드 기준의 포인트 총합 중 30보다 큰 데이터
ORDER BY SUM(POINT)               -- 포인트 총합 순으로 정렬해서 출력
```
![image](https://user-images.githubusercontent.com/111207627/185935896-78fc7ec1-1de6-41ca-82d2-d4cba75fe327.png)


## 2. 갱신(UPDATE)
#### 2.1 UPDATE 문의 문장 구조
|UPDATE 문|필수|설명|
|---|---|---|
|UPDATE|필수|갱신 대상이 되는 ENTITY|
|SET|필수|갱신할 칼럼과 갱신데이터 쌍 |
|WHERE|옵션|갱신 대상의 조건|

#### 2.2 예시
```sql
SELECT BIRTH_DAY               -- 조회된 생일 19810603, 성별 M
     , MW_FLG     
  FROM TB_CUSTOMER 
 WHERE CUSTOMER_CD ='2017042'; 

UPDATE TB_CUSTOMER             -- 갱신할 테이블
  SET BIRTH_DAY ='19900101'    -- 갱신할 데이터, N개인 경우 콤마(,)로 연결
    , MW_FLG    = 'W'
 WHERE CUSTOMER_CD ='2017042'; -- 갱신 대상의 조건

COMMIT;                        -- 변동사항 적용
```
![image](https://user-images.githubusercontent.com/111207627/185938304-f6e0a1c2-b99e-4a77-b1c3-ddf4409bd036.png)

## 3. 추가(INSERT)
#### 3.1 INSERT 문의 문장 구조
|INSERT 문|필수|설명|
|---|---|---|
|INSERT INTO|필수|갱신 대상이 되는 ENTITY|
|(칼럼명)|옵션|갱신할 칼럼과 갱신데이터 쌍으로 모든 칼럼이 대상인 경우 생략가능 |
|VALUES|필수|(칼럼명)에 대응되는 데이터를 기술|

#### 3.2 예시
```sql
-- 고객코드 2017042의 포인트는 총 4건 존재했고, INSERT 후 5건이 됨.
SELECT *                       -- '*'는 TB_POINT의 모든 칼럼 
  FROM TB_POINT
 WHERE CUSTOMER_CD ='2017042';

INSERT INTO TB_POINT VALUES ('2017042',5,'세탁기 포인트 적립',50000,'20201221160803');
COMMIT;                        -- 변동사항 적용
```
![image](https://user-images.githubusercontent.com/111207627/185943037-3f5a0d32-fea7-443e-9166-b87799d53f24.png)


## 4. 삭제(DELETE)
#### 4.1 DELETE 문의 문장 구조
|DELETE 문|필수|설명|
|---|---|---|
|DELETE FROM|필수|삭제이 되는 ENTITY|
|(칼럼명)|옵션|갱신할 칼럼과 갱신데이터 쌍으로 모든 칼럼이 대상인 경우 생략가능 |
|VALUES|필수|(칼럼명)에 대응되는 데이터를 기술|

#### 4.2 예시
```sql
-- 고객코드 2017042의 포인트는 총 5건 존재했고, DELETE 후 4건이 됨.
SELECT *                       -- '*'는 TB_POINT의 모든 칼럼 
  FROM TB_POINT
 WHERE CUSTOMER_CD ='2017042';

DELETE FROM TB_POINT
 WHERE CUSTOMER_CD ='2017042'
   AND SEQ_NO      =5;

COMMIT;                       -- 변동사항 반영
```
![image](https://user-images.githubusercontent.com/111207627/185943813-74727d65-b052-4eba-a177-9f9ec3a1b791.png)
