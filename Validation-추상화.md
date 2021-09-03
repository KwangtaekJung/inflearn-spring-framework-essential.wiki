[org.springframework.validation.Validator](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/validation/Validator.html)  

애플리케이션에서 사용하는 객체 검증용 인터페이스.  

#### 특징
- 어떤한 계층과도 관계가 없다. => 모든 계층(웹, 서비스, 데이터)에서 사용해도 좋다.
- 구현체 중 하나로, JSR-303(Bean Validation 1.0)과 JSR-349(Bean Validation 1.1)을
지원한다. ( [LocalValidatorFactoryBean](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/validation/beanvalidation/LocalValidatorFactoryBean.html) )
- DataBinder에 들어가 바인딩 할 때 같이 사용되기도 한다.

#### Validator 인터페이스 (spring에 있는 Validation인지 확인, 다른 패키지 것을 사용하지 않도록 주의 필요함.)
- boolean supports(Class clazz): 어떤 타입의 객체를 검증할 때 사용할 것인지 결정함
- void validate(Object obj, Errors e): 실제 검증 로직을 이 안에서 구현
  - 구현할 때 ValidationUtils 사용하며 편리 함.

#### 스프링 부트 2.0.5 이상 버전을 사용할 때
- LocalValidatorFactoryBean 빈으로 자동 등록 <= 이거 자체는 Spring에서 제공
  > Spring이 제공하는 Validator을 그냥 가져다 쓰면 됨. (@Autowired)
  > 검증 로직을 직접 작성하지 않고 @NotEmpty 등의 constraints annotation을 붙여주면 검증이 이루어진다.
  ```xml
        <dependency>
            <groupId>jakarta.validation</groupId>
            <artifactId>jakarta.validation-api</artifactId>
            <version>2.0.2</version>
        </dependency>
  ```
- JSR-380(Bean Validation 2.0.1) 구현체로 hibernate-validator 사용.
- https://beanvalidation.org/
  > Jave EE 표준 스펙 중 하나

#### 스프링 부트 2.3 이상 버전을 사용할 때
> starter-validation을 의존성에 추가해주어야 한다.  
> jakarta.validation도 포함되어 있으므로 별도로 의존성 설정해주지 않아도 됨.  
  ```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
  ```