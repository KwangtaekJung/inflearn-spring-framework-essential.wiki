16. 데이터 바인딩 추상화: Converter와 Formatter  
#### [Converter](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/convert/converter/Converter.html)
- S 타입을 T 타입으로 변환할 수 있는 매우 일반적인 변환기.
- 상태 정보 없음 == Stateless == 쓰레드세이프
- [ConverterRegistry](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/convert/converter/ConverterRegistry.html)에 등록해서 사용
```java
 public class StringToEventConverter implements Converter<String, Event> {
 @Override
 public Event convert(String source) {
 Event event = new Event();
 event.setId(Integer.parseInt(source));
 return event;
 }
 }
```
#### [Formatter](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/format/Formatter.html)
- PropertyEditor 대체제
- Object와 String 간의 변환을 담당한다.
- 문자열을 Locale에 따라 다국화하는 기능도 제공한다. (optional)
- [FormatterRegistry](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/format/FormatterRegistry.html)에 등록해서 사용
```java
public class EventFormatter implements Formatter<Event> {
 @Override
 public Event parse(String text, Locale locale) throws ParseException {
 Event event = new Event();
 int id = Integer.parseInt(text);
 event.setId(id);
 return event;
 }
 @Override
 public String print(Event object, Locale locale) {
 return object.getId().toString();
 }
}
```
#### [ConversionService](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/convert/ConversionService.html)
- 실제 변환 작업은 이 인터페이스를 통해서 쓰레드-세이프하게 사용할 수 있음.
- 스프링 MVC, 빈 (value) 설정, SpEL에서 사용한다.
- DefaultFormattingConversionService
  - FormatterRegistry
  - ConversionService
  - 여러 기본 컴버터와 포매터 등록 해 줌.

![image](https://user-images.githubusercontent.com/78452555/129933489-46a77373-015d-4552-92fb-b473987df241.png)

#### 스프링 부트
- 웹 애플리케이션인 경우에 DefaultFormattingConversionSerivce를 상속하여 만든 WebConversionService를 빈으로 등록해 준다.
- Formatter와 Converter 빈을 찾아 자동으로 등록해 준다.
