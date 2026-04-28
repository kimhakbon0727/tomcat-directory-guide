# 📂 Tomcat 설치 디렉토리 구조 완전 가이드

> 설치 후 각 디렉토리가 무슨 역할인지 빠르게 파악하기 위한 실무 레퍼런스

---

## 🗂️ 전체 디렉토리 구조

```
$CATALINA_HOME/
├── bin/
├── conf/
├── lib/
├── logs/
├── temp/
├── webapps/
│   ├── ROOT/
│   ├── docs/
│   ├── examples/
│   ├── host-manager/
│   └── manager/
└── work/
```

---

## 🔍 디렉토리별 상세 설명

### 📁 `bin/` — 실행 파일 모음

**= Tomcat을 시작/종료하는 스크립트들이 있는 곳**

| 파일 | 역할 |
|---|---|
| `startup.sh` / `startup.bat` | Tomcat 시작 |
| `shutdown.sh` / `shutdown.bat` | Tomcat 종료 |
| `catalina.sh` / `catalina.bat` | Tomcat 핵심 실행 스크립트 (startup/shutdown이 내부적으로 호출) |
| `version.sh` | Tomcat 버전 확인 |
| `digest.sh` | 비밀번호 암호화 유틸리티 |

```bash
# 실무에서 자주 쓰는 명령어
./bin/startup.sh       # 시작
./bin/shutdown.sh      # 종료
./bin/catalina.sh run  # 포그라운드 실행 (로그 바로 보면서 디버깅할 때)
```

---

### 📁 `conf/` — 설정 파일 모음

**= Tomcat의 모든 설정이 담긴 곳 — 가장 중요한 디렉토리**

| 파일 | 역할 |
|---|---|
| `server.xml` | **핵심 설정** — 포트, Connector, Host, Valve 등 |
| `context.xml` | 모든 앱에 공통 적용되는 Context 설정 (DB 커넥션풀 등) |
| `web.xml` | 모든 앱에 공통 적용되는 서블릿/필터 기본 설정 |
| `tomcat-users.xml` | Manager/Host-Manager 접근 계정 설정 |
| `logging.properties` | 로그 레벨, 로그 파일 경로 설정 |
| `catalina.policy` | Java 보안 정책 |
| `catalina.properties` | Tomcat 클래스로더 및 시스템 속성 |

#### `server.xml` 주요 구조
```xml
<Server port="8005">               <!-- Tomcat 관리 포트 -->
  <Service name="Catalina">
    <Connector port="8080"/>       <!-- HTTP 포트 -->
    <Connector port="8443"/>       <!-- HTTPS 포트 -->
    <Connector port="8009"         <!-- AJP 포트 (Apache 연동용) -->
               protocol="AJP/1.3"/>
    <Engine>
      <Host name="localhost"
            appBase="webapps">    <!-- 웹앱 배포 경로 -->
        <Valve className="...AccessLogValve"/> <!-- access_log 설정 -->
      </Host>
    </Engine>
  </Service>
</Server>
```

---

### 📁 `lib/` — 공통 라이브러리

**= 모든 웹 애플리케이션이 공유하는 JAR 파일들**

- Tomcat 자체 구동에 필요한 JAR (서블릿 API, JSP API 등)
- 모든 앱에서 공통으로 쓸 라이브러리를 여기에 두면 각 앱마다 넣을 필요 없음
- 예: JDBC 드라이버, 공통 유틸 JAR

```
⚠️ 주의: 앱별로 다른 버전의 라이브러리가 필요하면
         lib/가 아닌 각 앱의 WEB-INF/lib/ 에 넣어야 함
```

---

### 📁 `logs/` — 로그 파일 모음

**= Tomcat이 생성하는 모든 로그 파일**

| 파일 | 역할 |
|---|---|
| `catalina.out` | 전체 콘솔 출력 누적 파일 (로테이션 없음) |
| `catalina.{date}.log` | Tomcat 서버 자체 로그 (날짜별) |
| `localhost.{date}.log` | 웹 애플리케이션 예외 로그 (날짜별) |
| `localhost_access_log.{date}.txt` | HTTP 요청/응답 기록 (날짜별) |
| `host-manager.{date}.log` | Host Manager 앱 로그 |
| `manager.{date}.log` | Manager 앱 로그 |

> 📖 로그별 자세한 설명 → [tomcat-log-guide.md](./tomcat-log-guide.md) 참고

---

### 📁 `temp/` — 임시 파일

**= Tomcat이 실행 중에 생성하는 임시 파일 저장소**

- 파일 업로드 처리 중 생성되는 임시 파일
- JVM이 임시로 사용하는 파일
- Tomcat 재시작 시 자동으로 정리됨
- 평소엔 신경 쓸 일 거의 없음

---

### 📁 `webapps/` — 웹 애플리케이션 배포 경로

**= WAR 파일을 여기에 넣으면 자동으로 배포됨**

```
webapps/
├── ROOT/          ← http://localhost:8080/ 로 접근되는 기본 앱
├── myapp/         ← http://localhost:8080/myapp/ 으로 접근
├── myapp.war      ← WAR 파일 넣으면 자동 압축 해제 후 배포
├── docs/          ← Tomcat 공식 문서 (운영 시 삭제 권장)
├── examples/      ← 예제 앱 (운영 시 삭제 권장)
├── host-manager/  ← 가상 호스트 관리 UI
└── manager/       ← 웹 기반 앱 배포/관리 UI
```

#### 배포 방식
```bash
# 방법 1: WAR 파일 복사 (자동 배포)
cp myapp.war /tomcat/webapps/

# 방법 2: 디렉토리째 복사
cp -r myapp/ /tomcat/webapps/

# 방법 3: 배포 취소 (파일 삭제)
rm -rf /tomcat/webapps/myapp /tomcat/webapps/myapp.war
```

#### ⚠️ 운영 서버 배포 전 삭제 권장 항목
```bash
rm -rf /tomcat/webapps/docs
rm -rf /tomcat/webapps/examples
# manager, host-manager는 필요 시 tomcat-users.xml 계정 설정 후 사용
```

---

### 📁 `work/` — 컴파일 캐시

**= JSP → Servlet 변환된 컴파일 결과물이 저장되는 곳**

- `.jsp` 파일이 최초 요청 시 Java 파일로 변환되고 컴파일된 결과가 저장됨
- 이후 동일 JSP 요청 시 여기서 바로 불러와서 빠르게 응답
- JSP 수정 후 변경이 안 되는 것 같을 때 → **work/ 삭제 후 재시작**으로 해결

```bash
# JSP 캐시 초기화 (배포 후 반영 안 될 때)
rm -rf /tomcat/work/*
./bin/shutdown.sh && ./bin/startup.sh
```

---

## 🚦 상황별 디렉토리 가이드

```
작업 목적
    │
    ├─ Tomcat 시작/종료
    │       └─→ bin/
    │
    ├─ 포트 변경, Apache 연동 설정, 로그 설정
    │       └─→ conf/server.xml
    │
    ├─ DB 커넥션풀 설정
    │       └─→ conf/context.xml
    │
    ├─ 공통 라이브러리(JAR) 추가
    │       └─→ lib/
    │
    ├─ 앱 배포 / WAR 올리기
    │       └─→ webapps/
    │
    ├─ 오류 원인 파악
    │       └─→ logs/
    │
    └─ JSP 수정 후 반영 안 될 때
            └─→ work/ 삭제 후 재시작
```

---

## 💡 실무 팁

### CATALINA_HOME vs CATALINA_BASE
| 변수 | 의미 | 멀티 인스턴스 시 |
|---|---|---|
| `CATALINA_HOME` | Tomcat 설치 경로 (바이너리) | 공유 |
| `CATALINA_BASE` | Tomcat 인스턴스 경로 (설정/로그) | 인스턴스별 별도 |

```bash
# 현재 설정된 경로 확인
echo $CATALINA_HOME
echo $CATALINA_BASE
```

### 멀티 인스턴스 구성 시 디렉토리 구조
```
/tomcat/
├── apache-tomcat-9.0.x/    ← CATALINA_HOME (바이너리 공유)
│   └── bin/
│   └── lib/
│
├── tomcat-instance1/        ← CATALINA_BASE (인스턴스1 전용)
│   ├── conf/
│   ├── logs/
│   ├── webapps/
│   └── work/
│
└── tomcat-instance2/        ← CATALINA_BASE (인스턴스2 전용)
    ├── conf/
    ├── logs/
    ├── webapps/
    └── work/
```

---

## 📌 요약 한 줄 정리

| 디렉토리 | 한 줄 요약 |
|---|---|
| `bin/` | 시작/종료 스크립트 |
| `conf/` | 모든 설정 파일 (가장 중요) |
| `lib/` | 공통 JAR 라이브러리 |
| `logs/` | 모든 로그 파일 |
| `temp/` | 임시 파일 (신경 쓸 일 없음) |
| `webapps/` | WAR 배포 경로 |
| `work/` | JSP 컴파일 캐시 (반영 안 될 때 삭제) |

---

*마지막 업데이트: 2025-07*
