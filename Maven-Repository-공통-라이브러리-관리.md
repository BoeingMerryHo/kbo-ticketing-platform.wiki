## 공통 모듈(Common Library) 분리 및 활용

### 🎯 목적

- 중복 코드를 줄이고 유지보수를 용이하게 하기 위해 공통 기능을 별도 Maven 라이브러리로 분리
- 버전 관리를 통해 팀원 간 협업 효율 극대화
- 비즈니스 도메인과 무관한 횡단 관심사(Cross-cutting concerns)만 모듈화

---

### 📦 공통 모듈 구성 (common-library)

- **Exception 클래스 및 Exception Handler 구성**
    
    > AOP 설정은 각 서비스에서 필요에 따라 다르게 구성될 수 있기 때문에 모듈화에서는 제외
    > 
- **공통 응답 포맷(ResponseDto, ResponseMessage Enum 등)**
- **BaseEntity (공통 JPA 필드: createdAt, updatedAt 등)**
- **Interceptor 기반 인증/로그 추적 등**
- **페이지네이션 유틸리티 (PageUtils)**

---

### ⛔ 제외한 항목: `@Bean`, `@Configuration`

> 왜 제외했는가?
> 
- **서비스마다 환경이나 설정이 다를 수 있음**
    
    → 예: Redis 설정, WebMvcConfigurer, Security 설정 등은 도메인이나 상황에 따라 커스터마이징 필요
    
- **빈 주입 시점이나 범위가 충돌할 수 있음**
    
    → 공통 모듈이 강제적으로 빈을 등록하면, 각 서비스의 설정을 유연하게 제어하기 어려움
    
- **예상치 못한 사이드 이펙트 방지**
    
    → 공통 모듈의 설정이 실제 서비스에 영향을 줄 수 있어, 명시적 설정을 권장
    

---

### 🪶 의존성 경량화

> 코드가 동작하기 위한 필수적인 의존성만을 추가해, 라이브러리의 최적화를 진행
> 
- `implementation 'org.springframework.boot:spring-boot-starter-web'`와 같은 의존성을 추가하는 것이 아닌, `HandlerInterceptor` 를 사용하기 위해 필요한 의존성만 다음과 같이 추가
- `implementation 'org.springframework:spring-web:6.1.12'`

### 📌 정리 포인트

✅ **공통 모듈은 순수 Java 코드 위주로 관리** (빈 등록은 최소화)  
✅ **서비스별 설정은 유연성을 위해 개별 서비스에 구성**  
✅ **공통 모듈은 AOP 대상이나 외부 환경에 의존하지 않는 순수 유틸리티/모델 위주로 설계**  
✅ **의존성 관리(버전 지정)를 통해 안정적으로 통합**  
![Image](https://github.com/user-attachments/assets/2407b2eb-f8f5-42a8-9e73-082ba52da1c3)