# SQL Injection Attack, Listing the Database Contents on Non-Oracle Databases

| 항목 | 내용 |
| :--- | :--- |
| **Category** | SQL Injection |
| **Difficulty** | 🟠 Practitioner |
| **Date** | 2026-12-31 |
| **Lab** | [PortSwigger](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-listing-database-contents-non-oracle) |

---

## 1. 문제 개요

데이터베이스 타입이 명시되지 않은 Union Sql Injection 실습입니다.

> **목표**  
> 목표는 데이터베이스에서 관리자 인증 정보를 탈취하여 로그인에 성공하는 것입니다.

---

## 2. 분석 및 풀이 과정

### 2.1. 공격 포인트

| ![공격 포인트](./images/01.png) |
| :---: |
| **[그림 1] 카테고리 선택 시 HTTP 요청** |

카테고리 선택 시, 파라미터가 쿼리 스트링 형태로 전송됩니다.  
홑따움표 입력 시, 서버 에러가 발생하므로 **SQL Injection 공격 포인트**로 의심됩니다.

---

### 2.2. `order by` 구문을 이용한 컬럼 갯수 확인

| ![order by 구문](./images/02.png) |
| :---: |
| **[그림 2] 정상 응답 확인** |

| ![order by 구문](./images/03.png) |
| :---: |
| **[그림 3] 오류 응답 확인** |

`'ORDER BY 2 --` 입력 시 정상 응답이 반환되지만, `'ORDER BY 3 --` 입력 시, 오류가 출력됩니다.

> 따라서 컬럼 갯수는 **2개**입니다.

---

### 2.3. `union` 구문 출력 위치 확인

| ![출력 위치 확인](./images/04.png) |
| :---: |
| **[그림 4] 문자열 출력 위치 확인** |

Union 문을 통해 임의의 문자열을 결합하고, 결과가 응답에 포함되어 있는지 확인합니다.

`from dual` 문법을 사용하지 않아도 Union 구문이 성공적으로 동작하였으므로 Oracle database가 아닌 점도 확인됩니다.

---

### 2.4. 데이터베이스 종류 확인

| ![데이터베이스 종류 확인](./images/05.png) |
| :---: |
| **[그림 5] 데이터베이스 종류 확인** |

`current_database()` 함수만 정상적으로 동작합니다. 이는 Postgre db에서 사용하는 함수입니다.

> 따라서 해당 웹사이트는 **Postgre db**를 사용하는 것으로 확정됩니다.

---

### 2.5. 테이블명 확인

| ![테이블 명 확인](./images/06.png) |
| :---: |
| **[그림 6] 테이블 목록 확인** |

**구문**

```sql
'UNION SELECT table_name, NULL FROM information_schema.tables WHERE table_schema = 'public' --
```

테이블 관련 메타데이터를 제공하는 `information_schema.tables` 뷰에서 `public` 스키마에 속한 테이블 이름을 조회합니다.

Postgre db의 기본 설정에서는 사용자명과 동일한 스키마가 없는 경우, 스키마를 별도로 지정하지 않고 생성한 테이블은 `public` 스키마에 속합니다.

---

### 2.6. 컬럼명 확인

| ![컬럼명 확인](./images/07.png) |
| :---: |
| **[그림 7] 컬럼 목록 확인** |

**구문**

```sql
'UNION SELECT column_name, NULL FROM information_schema.tables WHERE table_name = 'users_bshgtq'
```

2.5에서 추출한 테이블 명을 토대로 해당 테이블에 속한 컬럼명들을 추출합니다.

---

### 2.7. 데이터 추출

**구문**

```sql
'UNION SELECT username_bdyutt, password_bhzgjn FROM users_bshgtq --
```

| ![데이터 추출](./images/08.png) |
| :---: |
| **[그림 8] 데이터 조회 결과** |

2.5, 2.6에서 얻은 테이블 명과 컬럼 명을 이용하여 `users_bshgtq`에 포함된 모든 데이터를 추출합니다.

> **공격 목표였던 관리자 인증 정보를 탈취하는 데 성공하였습니다.**

---

## 3. 대응 방안

### 3.1. Prepared Statement 적용

사용자 입력값을 SQL 쿼리에 직접 연결하지 않고 **파라미터 바인딩**을 사용합니다.

이를 통해 사용자 입력값이 SQL 구문의 일부로 해석되지 않고 데이터로만 처리되도록 합니다.

### 3.2. 최소 권한 원칙 적용

웹 애플리케이션에서 사용하는 DB 계정에는 서비스 운영에 필요한 **최소한의 권한**만 부여합니다.

상품 조회 기능에 사용되는 DB 계정은 회원 정보와 같은 민감한 데이터에 접근할 수 없도록 제한합니다.

### 3.3. 입력값 검증

상품 카테고리와 같이 허용 가능한 값이 정해진 경우 **화이트리스트 기반의 입력값 검증**을 적용하여 허용된 값만 처리하도록 합니다.