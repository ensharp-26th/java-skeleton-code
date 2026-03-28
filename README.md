# Ensharp OJ Gradle Skeleton (Generic)

이 프로젝트는 Ensharp OJ 시스템의 모든 자바 과제에서 사용할 수 있는 표준 Gradle 스켈레톤입니다. 
서버의 자동 패키지 정규화(Normalization) 과정에서 발생할 수 있는 오류를 방지하고, 표준 JVM 환경을 보장합니다.

## 프로젝트 구조
```
.
├── build.gradle          # 의존성 및 빌드 설정 (JUnit 5.10.0)
├── settings.gradle       # 프로젝트 이름 설정
├── gradle.properties     # JVM 및 Daemon 설정 (메모리 최적화)
└── src
    ├── main
    │   └── java
    │       └── gs
    │           └── submission
    │               └── Main.java       # 학생 코드가 시작되는 메인 클래스
    └── test
        └── java
            └── gs
                └── submission
                    └── IntegratedIOTest.java  # 검제자 테스트 코드 위치
```

## 사용 방법
1.  이 구조를 ZIP 파일로 압축하여 학생들에게 제공합니다.
2.  학생은 `src/main/java/gs/submission/Main.java` 파일의 `main` 메서드 안에 코드를 작성합니다.
3.  **중요:** 모든 자바 파일 상단에는 `package gs.submission;` 선언이 유지되어야 합니다.
4.  검제자는 `src/test/java/gs/submission`에 테스트 코드를 작성하여 배포합니다.

## 주요 설정
- **Java Version:** 17
- **JUnit Version:** 5.10.0 (junit-jupiter)
- **Gradle Version:** Server Default (8.7 권장)
- **JVM Args:** -Xmx256m (서버 OOM 방지)
