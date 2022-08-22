* DML(DATA DEFINITION LANGUAGE) 이란? 데이터베이스에 들어있는 데이터를 조회하거나, 삽입, 삭제, 수정 등 데이터에 변형을 가하는 종류의 명령어를 의미합니다.

## 1. 조회(SELECT)
#### 1.1 SELECT 문의 문장 구조

|SELECT 문|필수|실행순서|설명|
|---|---|---|---|
|SELECT|필수|5|칼럼 표현 |
|FROM|필수|1|해당 데이터가 있는 ENTITY(EX 테이블) |
|WHERE |옵션|2|조회할 데이터의 조건|
|GROUP BY|옵션|3|원하는 데이터의 가공을 위해 집계의 기준 칼럼|
|HAVING|옵션|4|GROUP BY 절의에 대한 추출 조건|
|ORDER BY|옵션|6|추출된 칼럼에서 정렬 처리|

```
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
#### 1.1 UPDATE 문의 문장 구조
|UPDATE 문|필수|설명|
|---|---|---|
|UPDATE|필수|갱신 대상이 되는 ENTITY|
|SET|필수|갱신할 칼럼과 갱신데이터 쌍 |
|WHERE|옵션|갱신 대상의 조건|

```
SELECT BIRTH_DAY               -- 조회된 생일 19810603, 성별 M
     , MW_FLG     
  FROM TB_CUSTOMER 
 WHERE CUSTOMER_CD ='2017042'; 

UPDATE TB_CUSTOMER             -- 갱신할 테이블
  SET BIRTH_DAY ='19900101'    -- 갱신할 데이터, N개인 경우 콤마(,)로 연결
    , MW_FLG    = 'W'
 WHERE CUSTOMER_CD ='2017042'; -- 갱신 대상의 조건
```
![image](https://user-images.githubusercontent.com/111207627/185938304-f6e0a1c2-b99e-4a77-b1c3-ddf4409bd036.png)
