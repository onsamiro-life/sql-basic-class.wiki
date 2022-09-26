앞서 설명한 대로 교육용 버전인 오라클 XE를 설치합니다. 
오라클 Client로는 SQL Developer를 사용할 생각입니다.

---

## 1. 오라클 사이트 계정 생성
#### 먼저 소프트웨어 다운로드 위한 오라클 사이트 계정 생성합니다.
* [오라클 사이트](https://www.oracle.com/kr/index.html) 접속합니다.
* 우측 상단에 "계정보기"를 클릭하여 계정을 만들고 생성된 계정으로 로그인합니다.<br>
![image](https://user-images.githubusercontent.com/111207627/186466642-6e3d71b6-a53e-4baa-bfb3-3d97cae3be72.png)


## 2. 소프트웨어 다운로드
### 2.1 오라클 XE 
#### 오라클 XE를 다운로드 받습니다.
* [오라클 XE 다운로드](https://www.oracle.com/database/technologies/xe-downloads.html)
* 각 개발PC 환경에 맞는 버전을 다운로드 받습니다. 저는 Window 64bit입니다.<br>[Oracle Database 21c Express Edition for Windows x64](https://download.oracle.com/otn-pub/otn_software/db-express/OracleXE213_Win64.zip)

### 2.2 SQL Developer 다운로드
#### 오라클 클라이언트로는 SQL developer를 사용하겠습니다. SQL Plus, Toad, Orange 등 가지고 계신 SW가 있다면 그걸 사용하면 됩니다.

* [SQL Developer 다운로드](https://www.oracle.com/database/sqldeveloper/technologies/download)
* Windows 32-bit/64-bit

### 2.3 JDK 다운로드
#### JDK를 다운 받습니다. SQL Developer 설치시 필요해요. SQL Devloper 버전에 따라 요구되는 JDK 버전을 설치해야합니다.

* [JDK 다운로드](https://www.oracle.com/java/technologies/downloads/#java11-windows)
* windows / x64 Installer : jdk-11.0.16_windows-x64_bin.exe
![image](https://user-images.githubusercontent.com/111207627/186461681-0f213766-9dbd-4aaf-9528-450a87450438.png)

---

## 3. 소프트웨어 설치
### 3.1 오라클 XE 설치
#### 1) 다운 받은 zip파일 압축을 풀어 주세요.
* OracleXE213_Win64\setup.exe를 "관리자 권한으로 실행"을 합니다.
* 설치중 SYSTEM 계정의 비밀번호를 입력하게 되어 있어요. 비밀번호를 잘 기억해 두세요!
* 설치하다 보면 다시 롤백을 하고 설치 오류를 발생시키는 경우가 있습니다.<br> 크게 3가지 문제가 있었어요.
```
* setup.exe를 관리자 권한으로 실행해야 합니다.<br>
* jdk가 설치되어 있지 않으면 먼저 설치를 해야 합니다.<br>
* 윈도우즈의 로그인 사용자계정이 한글명인 경우는 영문명으로 계정을 생성하고 관리자 권한을 줍니다.<br>
```
#### 2) 대상폴더(Oracle이 설치될 위치)를 확인하고, 다음을 눌러 데이터베이스 시스템 계정(sys, system, PDBADMIN)의 비밀번호를 입력합니다.
![image](https://user-images.githubusercontent.com/111207627/192172239-df4dc9e1-8943-42d3-b493-5081035cc64e.png)
```
Oracle 홈 정보는 주의깊게 봐둡니다.
```
#### 3) 설치 버튼을 클릭하여 오라클 설치를 진행합니다.
* 오라클이 잘 설치되었는지 먼저 확인해 봅니다.
* Windows 검색창에 SQL PLUS를 입력해서 실행해 봐요.<br>
![image](https://user-images.githubusercontent.com/111207627/186466958-b91656c0-0735-4364-8701-b276ca9cd73d.png)
* SQL PLUS 프롬프트가 뜨면 사용자명과 앞서 오라클 설치시 입력했던 비밀번호를 입력해 봅니다.<br>
![image](https://user-images.githubusercontent.com/111207627/184584888-1516bb91-70a9-470a-8ac6-d80b5e520d6f.png)
* 쿼리 한번 실행해 봅니다. 아래와 같이 쿼리 결과가 나오면 완료된 것입니다.
```
select 'X' from dual;
```
![image](https://user-images.githubusercontent.com/111207627/184586103-61a2d6f9-8009-4061-a6a0-01ccd77c80f6.png)

### 3.2 JDK 설치
#### 다운 받은 파일을 더블 클릭하여 JDK를 설치합니다.
* Next~를 클릭하며 설치를 완료합니다.<br>
 ![image](https://user-images.githubusercontent.com/111207627/184583627-8354757e-7090-4c33-aa60-5ddae25a424b.png)

### 3.3 SQL Developer 설치
#### SQL Developer를 설치합니다.
* 오라클 설치가 정상적으로 되었다면 SQL Developer의 압축을 풀고 sqldeveloper 폴더를 c:\로 복사합니다.
* sqldeveloper는 설치가 필요없으므로 sqldeveloper.exe 실행합니다.
* 처음 실행파일 실행시 jdk 경로를 입력하게 되어 있는데, 이때 앞서 설치한 jdk 위치를 선택해 줍니다.
* 설치가 완료되면 +를 클릭해서 데이터베이스 접속을 해 봅니다.
![image](https://user-images.githubusercontent.com/111207627/184586452-9e64ab3a-6c0e-47eb-b2be-1c0b5ca5116d.png)

#### SQL Developer 설정
* 도구>환경설정 창을 열어 날짜 형식을 변경합니다.<br>
![image](https://user-images.githubusercontent.com/111207627/184616253-c963e3dd-face-4957-9d48-d6aae8715f7b.png)<BR>

| 항목 | 변경형식 |
|----|------------------|
| 날짜형식 | YYYY/MM/DD HH24:MI:SS |
| 시간기록형식 | YYYY/MM/DD HH24:MI:SSXFF |
| 시간기록 TZ형식 | YYYY/MM/DD HH24:MI:SSXFF TZR |


---
## 4. 오라클 환경에 대한 설명
### 4.1 오라클 XE의 ORACLE_HOME
* SQL Developer를 실행하면 자동으로 ORACLE_HOME을 감지하여 데이터베이스를 찾습니다. 궁극적으로는 tnsnames.ora 파일을 찾는 것입니다.
![image](https://user-images.githubusercontent.com/111207627/189237784-56f1cdaf-ffe4-43f7-89cf-8a9d013b5068.png)
- 오라클 홈 위치 C:\app\[로그인사용자]\product\21c\dbhomeXE\network\admin

`여기서 잠깐`
1) ORACLE_HOME에  tnsnames.ora 파일이 없다면 다음 위치의 파일을 복사하여 ORACLE_HOME에 복사합니다.
-  C:\app\[로그인사용자]\product\21c\homes\OraDB21Home1\network\admin 이하에 있는 tnsnames.ora를
-  C:\app\[로그인사용자]\product\21c\dbhomeXE\network\admin 에 복사

2) 또는 SQL Developer 실행시 tns 위치를 자동으로 스캔하게 되는데,  내 시스템의 tnsnames 위치와 달라 그럴 수 있습니다. <br> 설정에서 위치를 맞춰주세요
- 도구>환경설정>데이터베이스>고급> Tnsnames 디렉토리에 위치를 설정합니다.
![image](https://user-images.githubusercontent.com/111207627/189120261-04f0e2ad-5fa8-4b9d-b3ea-bec152982873.png)

3) 오라클을 여러번 설치하다 보면 포트정보가 1521이 아닐 수 있어요.
- 그럴 땐 오라클 설치 폴더에 있는 tnsnames.ora에서 포트번호를 확인해 보세요.

### 4.2 tnsnames.ora와 Listner.ora

|파일명|설명|
|---|---|
|tnsnames.ora|- 오라클 클라이언트에서 서버로 접속할 때 필요한 프로토콜, 포트번호, 서버주소, 인스턴스 등을 설정해 주는 파일<br>- 클라이언트에 위치<br>- 오라클 설치경로의 \network\admin 폴더안에 존재|
|Listener.ora|- 오라클 서버에서 클라이언트의 요청을 듣고, 클라이언트와의 통신환경을 설정하는 파일.<br>- 오라클 클라이언트에서 서버로 접속할 때 필요한 프로토콜 및 포트 정보 등을 설정<br>- 오라클 서버에 존재 |

### 4.3 tnsnames.ora 파일을 살펴봅시다.(메모장으로 열어보세요.)
```
XE =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = DESKTOP-55HR556)(PORT = `1521`))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = XE)
    )
  )
```

|요소|설명|
|---|---|
|HOST = DESKTOP-55HR556|오라클을 설치한 PC 장치명|
|PORT = `1521`|오라클 접속 포트|
|SERVICE_NAME = XE|여러개의 인스턴스를 묶어서 하나로 제공하는 명칭, 개발환경에서는 SID와 동일|

```sql
-- SID 확인방법
SELECT instance FROM v$thread;
-- SERVICE_NAME 확인방법
SELECT NAME, DB_UNIQUE_NAME FROM v$database;
```





