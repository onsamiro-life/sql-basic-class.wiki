#### SYSTEM 계정으로 테스트가 가능하지만, 실습을 위한 새로운 계정을 만들고, 권한을 부여하도록 하겠습니다.
#### 여러 명령어가 나오지만 설명은 수업시간에 간략하게 해 줄께요. 궁금하면 구글링해 봐요~

## 1. 계정 생성
#### 유저명은 sqlgod로, 패스워드는 qwer1234로 해서 유저를 생성합니다.
```sql
CREATE USER sqlgod IDENTIFIED BY qwer1234;
           [유저명]              [패스워드]
            
```
* 오라클이 12C이후로는 계정 생성시 세션 설정을 변경하지 않으면 아래와 같은 오류가 발생합니다. 실행해 보세요(Ctrl + enter)
```sql
CREATE USER sqlgod IDENTIFIED BY qwer1234
오류 보고 -
ORA-65096: 공통 사용자 또는 롤 이름이 부적합합니다.
```
* 세션 설정을 변경해 줍니다.
```sql
ALTER SESSION SET "_ORACLE_SCRIPT"=true;
```
* 그리고 다시 계정 생성 스크립트를 실행합니다.

## 2. 권한부여
#### 우리는 방금 생성한 사용자에게 관리자 권한을 줄꺼에요.
```sql
GRANT RESOURCE, CONNECT, DBA   TO sqlgod;
      [Option]  [Option] [Option] [유저명)
```

|Option| 설명|
|---|---|
|RESOURCE|개체생성, 변경, 삭제할 수 있는 권한|
|CONNECT|데이터베이스에 연결할 수 있는 권한|
|DBA|관리자 권한|

## 3. 테이블 스페이스 생성 및 지정
#### 이 사용자가 사용할 저장공간 즉 테이블 스페이스를 지정합니다.
```sql
SELECT * FROM DBA_TABLESPACES; -- 전체 테이블 스페이스 조회
```
![image](https://user-images.githubusercontent.com/111207627/192173840-24ff81c9-1d97-474e-92ec-fe3789891861.png)

```sql
ALTER USER sqlgod DEFAULT TABLESPACE users;
          [유저명]                   [작업 테이블 스페이스]
ALTER USER sqlgod TEMPORARY TABLESPACE temp;
```

## 4. DB Connect
#### 새로 생성된 계정으로 SQL Developer에서 연결을 해 봅시다.
![image](https://user-images.githubusercontent.com/111207627/184622528-184f558a-a435-4878-97bb-c57298e81c39.png)<br>
* 자! 그럼 이제 대략 준비가 된 것 같습니다.

