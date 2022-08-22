* 제어언어로는 TCL(Transaction Control Language)와 DCL(Data Control Language)가 있습니다.

## 1. TCL(트랜잭션 제어 언어)
#### 1.1 트랜젝션의 개념
* 데이터베이스의 논리적 연산단위로, 하나의 트랜잭션에는 하나 이상의 SQL문장이 포함됨
* 논리적으로 연관된 작업을 그룹핑하여 처리.
* 트랜잭션은 분할할 수 없는 최소단위
* 전부 적용하거나 전부 취소하거나, 이를 All or Nothing 이라고 함.
```
트랜잭션의 예시)
송금 프로세스인 경우 A 계좌에서의 출금과 B 계좌로의 입금이 모두 성공해야 완료(ALL)
송금 프로세스 중 A 계좌의 출금과 B 계좌의 입금 중 하나라도 오류가 발생하면 모두 원래상태로 복구(Nothing)
```

#### 1.2 TCL 명령어 종류
|명령어|설명|사용법|
|---|---|---|
|COMMIT|데이터 변경사항의 완성. INSERT, UPDATE, DELETE 후에 사용|COMMIT;|
|ROLLBACK|데이터 변경사항이 취소되어 데이터의 이전상태로 복구|ROLLBACK;|


## 2. DCL(데이터 제어 언어)
#### 2.1 DCL의 용도
* 유저를 생성하고 권한을 제어할 수 윘는 명령어

#### 2.2 DCL 명령어 종류
|명령어|설명|사용법|
|---|---|---|
|GRANT|권한 부여|GRANT [부여할 권한] TO [권한 부여 받을 사용자]|
|REVOKE|권한의 회수|GRANT [회수할 권한] FROM [권한 부여 받을 사용자]|

```
GRANT CREATE TABLE TO sqlgod;    --sqlgod 사용자에게 테이블 생성권한 부여
REVOKE CREATE TABLE FROM sqlgod; --sqlgod 사용자에게 테이블 생성권한 제거
```

<html>
<body>
<!--StartFragment-->

데이터 제어 언어(DCL, Data Control Language) | 데이터베이스를 관리한다. | GRANT, REVOKE
-- | -- | --
트랜잭션 제어 언어(TCL, Transaction Control Language) | 트랜잭션을 관리한다. | COMMIT, ROLLBACK

<!--EndFragment-->
</body>
</html>