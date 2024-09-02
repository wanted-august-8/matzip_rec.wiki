# 트러블슈팅 목록

<details>
	<summary>[ISSUE]_#(이슈번호)_이슈명</summary>
	<div markdown="1"> 트러블 슈팅 관련 설명</div>
</details>
<details>
	<summary>RedisTemplate 객체 주입 문제 해결하기</summary>
	<div markdown="1">

### TIL: RedisTemplate 객체 주입 문제 해결하기

### 1. 상황

Redis를 사용하여 데이터를 캐싱하려고 `RedisTemplate`을 사용하던 중, Spring Boot 애플리케이션에서 `RedisTemplate` 객체를 주입받지 못하는 문제가 발생했습니다. 시군구 `Service` 클래스에서 `RedisTemplate`을 주입받기 위해 다음과 같이 필드를 선언했지만, 애플리케이션 실행 시 `RedisTemplate` 빈이 주입되지 않아 오류가 발생했습니다.

`SggService required a bean of type 'org.springframework.data.redis.core.RedisTemplate' that could not be found.`

```java
private final RedisTemplate<String, Object> redisTemplate;
```

### 2. 원인

- **Bean 타입 불일치 문제**:
`RedisTemplate` 빈을 등록할 때 제네릭 타입으로 `<String, Object>`를 사용했지만, 선언한 객체는 `<String, List<SggResponseDto>>` 타입이어서 이를 인식하지 못했습니다.
    
    ```sql
    @Configuration
    public class RedisConfig {
        @Bean
        public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
            RedisTemplate<String, Object> template = new RedisTemplate<>();
            template.setConnectionFactory(connectionFactory);
            template.setKeySerializer(new StringRedisSerializer());
            template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
            return template;
        }
    }
    ```
    

### 3. 해결 방법

문제를 해결하기 위해 RedisTemplate Bean 객체를 그대로 사용하되, 형변환 문제에 안전할 수 있도록 구현했습니다.

1. **RedisTemplate 타입을 `Object`로 명확하게 지정**:
`RedisTemplate<String, Object>` 타입으로 주입받아, 스프링이 올바른 빈을 인식하도록 했습니다.
2. **`ObjectMapper`를 이용한 안전한 데이터 변환**:
캐시된 데이터를 안전하게 변환하기 위해, 명시적 형변환이 아닌 `ObjectMapper`를 사용하여 Redis에서 가져온 데이터 `Object`를 원하는 타입(`List<SggResponseDto>`)으로 변환했습니다.
3. **예외 처리 추가**:
`ObjectMapper` 변환 과정에서 발생할 수 있는 예외(`IllegalArgumentException`)를 처리하여, 변환 실패 시 경고 로그를 남기고 캐시 미스 처리하도록 했습니다.

수정된 코드:

```java
private final ObjectMapper objectMapper;
private final RedisTemplate<String, Object> redisTemplate;
private static final String SGG_LIST_CACHE_KEY = "sggList";

public List<SggResponseDto> getSggList() {
    Object cachedData = redisTemplate.opsForValue().get(SGG_LIST_CACHE_KEY);
    List<SggResponseDto> sggList = null;

    if (cachedData != null) {
        try {
            sggList = objectMapper.convertValue(cachedData, new TypeReference<List<SggResponseDto>>() {});
        } catch (IllegalArgumentException e) {
            log.warn("캐시 데이터를 List<SggResponseDto>로 변환하는데 실패했습니다.", e);
        }
    }

    if (sggList == null) {
        List<String> dosiList = sggRepository.findDistinctDosi();
        if (dosiList.isEmpty()) {
            throw new CustomException(SGG_DATA_ISEMPTY);
        }

        sggList = dosiList.stream()
            .map(dosi -> {
                List<Sgg> sggs = sggRepository.findByDoSi(dosi);
                List<SggDetailDto> detailDtos = sggs.stream()
                    .map(sgg -> new SggDetailDto(sgg.getSsg(), sgg.getLogt(), sgg.getLat()))
                    .collect(Collectors.toList());
                return new SggResponseDto(dosi, detailDtos);
            })
            .collect(Collectors.toList());

        redisTemplate.opsForValue().set(SGG_LIST_CACHE_KEY, sggList);
    }

    return sggList;
}

```

### 4. 결과

- `RedisTemplate` 빈이 정상적으로 주입되었으며, 캐시된 데이터를 안전하게 조회하고 변환할 수 있게 되었습니다.
- **타입 안정성**이 보장되었으며, Redis에서 데이터를 안전하게 직렬화/역직렬화할 수 있게 되었습니다.
- 캐싱을 적용하면서 **시군구 데이터 조회 성능이 향상**되었습니다.**(40ms → 10ms)**
</div>
</details>