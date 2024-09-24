# 트러블슈팅 목록

<details>
	<summary>RedisTemplate 객체 주입 문제 해결하기</summary>
	<div markdown="1">

### TIL: RedisTemplate 객체 주입 문제 해결하기

### 1. 상황

Redis를 사용하여 데이터를 캐싱하려고 `RedisTemplate`을 사용하던 중, Spring Boot 애플리케이션에서 `RedisTemplate` 객체를 주입받지 못하는 문제가 발생했습니다. 시군구 `Service` 클래스에서 `RedisTemplate`을 주입받기 위해 다음과 같이 필드를 선언했지만, 애플리케이션 실행 시 `RedisTemplate` 빈이 주입되지 않아 오류가 발생했습니다.

`SggService required a bean of type 'org.springframework.data.redis.core.RedisTemplate' that could not be found.`

```java
private final RedisTemplate<String, List<SggResponseDto>> redisTemplate;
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

-------------
<details>
	<summary>객체 직렬화 관련 에러</summary>
	<div markdown="1">

### TIL: 객체 직렬화 시 InvalidDefinitionException 에러

### 1. 상황
application 실행 시 SggResponseDto 객체 직렬화 시 `InvalidDefinitionException` 에러 발생

### 2. 원인
Jackson은 기본적으로 객체의 필드에 접근할 때, getter 메서드를 사용
만약 클래스에 getter 메서드가 없거나, Jackson이 해당 필드에 접근할 수 없는 경우, InvalidDefinitionException이 발생할 수 있습니다.
```
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class SggResponseDto {
    private String doSi; //시/도

    private List<SggDetailDto> ssg;
}
```

### 3. 해결 방법
1. @Getter 추가하여 Jackson이 객체의 필드에 접근 할 수 있도록 함
```
@Getter // 추가
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class SggResponseDto {
    private String doSi; //시/도

    private List<SggDetailDto> ssg;
}
```

2. @JsonProperty 어노테이션을 사용 -> Jackson에게 해당 필드에 어떻게 접근해야 하는지 지시
```
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class SggResponseDto {

    @JsonProperty("doSi")
    private String doSi; // 시/도

    @JsonProperty("ssg")
    private List<SggDetailDto> ssg;
}
```


### 4. 결과
- InvalidDefinitionException 예외 해결
- InvalidDefinitionException 발생은 주로 Jackson이 객체의 정의에서 문제 발견 시 발생함

</div>
</details>

-------------
<details>
	<summary>csv파일 DB업로드 시 실행속도 향상</summary>
	<div markdown="1">

### TIL: csv파일 DB업로드 시 실행속도 15s->3s로 줄임

### 1. 상황
CSV 파일을 업로드할 때 약 15초가 소요됩니다. 문제는 CSV 파일의 각 행(row)마다 insert 문이 실행되는 방식입니다. 따라서 256개의 행이 있는 파일의 경우 256번의 insert 문이 실행됩니다.

### 2. 원인
csv파일의 row 수 만큼 insert문이 실행됨 -> 256번 insert문 실행됨
```
try (CSVParser csvParser = new CSVParser(reader,CSVFormat.Builder.create().setHeader().setSkipHeaderRecord(true).build())) {
    for (CSVRecord csvRecord : csvParser) {
         ...
        Sgg sgg = new Sgg(doSi, csvSgg, lon, lat);
        sggRepository.save(sgg); // 파일의 row 수만큼 실행
    }
}
```

### 3. 해결 방법
배치 인서트 방식으로 성능을 개선
batchArgs 리스트에 데이터 레코드를 모아서 jdbcTemplate.batchUpdate를 사용해 일괄적으로 삽입 -> 속도 약 3s 줄임
```
try (CSVParser csvParser = new CSVParser(reader,CSVFormat.Builder.create().setHeader().setSkipHeaderRecord(true).build())) {
    for (CSVRecord csvRecord : csvParser) {
         ...
         batchArgs.add(new Object[]{doSi, csvSgg, lon, lat});
         if (batchArgs.size()%10000 == 0){ // batchArgs 리스트의 크기가 10,000이면 sql 실행
            jdbcTemplate.batchUpdate(sql,batchArgs);
            batchArgs.clear();
         }
     }
     if (!batchArgs.isEmpty()) jdbcTemplate.batchUpdate(sql,batchArgs); //남아 있는 batchArgs 리스트 sql 실행 
}
```

### 4. 결과
- 이전에는 파일의 각 행마다 개별 insert 문이 실행되어 256번의 insert 문이 실행되었습니다. 이로 인해 업로드 시간이 약 15초가 소요되었습니다.
   배치 인서트를 통해 데이터 레코드를 10,000개 단위로 묶어서 jdbcTemplate.batchUpdate를 호출하였습니다. 이로 인해 전체 업로드 시간이 약 3초로 줄어들었습니다.
- 개별 insert 문 대신 일괄 삽입(batch insert)을 사용하여 데이터베이스와의 통신 횟수를 줄였기 때문에 성능이 크게 향상되었습니다.

</div>
</details>

***
<div>
<details>
	<summary>LocalDateTime 직렬화 역직렬화 오류 해결 방법</summary>
	<div markdown="1">

### TIL: LocalDateTime 직렬화 역직렬화 오류 해결 방법

### 1. 상황
> Java 8 date/time type java.time.LocalDateTime not supported by default: add Module “com.fasterxml.jackson.datatype:jackson-datatype-jsr310”…
> 

LocalDateTime 타입의 변수 직렬화, 역직렬화 하지 못해 `InvalidDefinitionException` 예외가 발생했습니다.

### 2. 원인
레디스 캐싱처리를 할 때 직렬화, 역직렬화를 통해 데이터 저장과 조회를 합니다. 이때, LocalDateTime 타입의 `createdAt` 변수를 직렬화, 역직렬화 하지 못해 문제가 발생했습니다.

```java
@Getter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ReviewResponseDto {
    private Long id;
    private int score;
    private String content;
    private String account;
    private LocalDateTime createdAt; // ****여기서 문제 발생****
}
```

### 3. 해결 방법
1. jackson-datatype-jsr310 종속성을 추가합니다.

```java
// jackson-datatype-jsr310
implementation 'com.fasterxml.jackson.datatype:jackson-datatype-jsr310'
```

2.  **LocalDateTime** 타입의 값에 **@JsonSerialize**, **@JsonDeserialize** 어노테이션을 기입합니다.

```java
@Getter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ReviewResponseDto {
    private Long id;
    private int score;
    private String content;
    private String account;

    @JsonSerialize(using = LocalDateTimeSerializer.class)
    @JsonDeserialize(using = LocalDateTimeDeserializer.class)
    private LocalDateTime createdAt;
}
```

### 4. 결과
- InvalidDefinitionException 예외가 해결되었습니다.
- 레디스에 캐싱이 가능해졌습니다.

</div>
</details>

---
<details>
<summary> AWS Free Tier 메모리 부족 </summary>
	<div markdown="1">

## 1. 상황

AWS Free Tier를 사용하면서 t2.micro EC-2인스턴스의 RAM이 1GB로 제한되어 Spring Boot 애플리케이션, MySQL, Redis로 구성한 서버 운영시 메모리 부족 문제가 발생했습니다. 특히 Spring Boot 애플리케이션을 실행 시 CPU 사용량 증가하여 서버 응답 요청 time-out 발생

<img width="1336" alt="AWS-ec2 cpu " src="https://github.com/user-attachments/assets/8987c9d1-7794-4515-84b8-9fcf2e9f937a">

## 2. 문제 원인

- **메모리 한계**: t2.micro 인스턴스는 1GB의 RAM만 제공하므로 여러 애플리케이션을 동시에 실행하는 데 어려움이 있습니다.
- **CPU 사용량 증가**: RAM 부족으로 인해 시스템이 과부하 상태에 빠지면서 CPU 사용량이 급증하게 되었습니다.

## 3. 해결 방법

AWS Free Tier에서 RAM을 보완하기 위해 스왑 메모리를 설정 
- **스왑 메모리**: RAM이 부족할 때 HDD의 일부를 RAM처럼 사용하는 기능입니다. 이를 통해 시스템의 안정성을 향상시킬 수 있습니다.

### 스왑 메모리 설정 절차

1. **스왑 파일 생성**:
   ```bash 
   sudo dd if=/dev/zero of=/swapfile bs=128M count=16 ```
   
여기서 `count=16`은 2GB의 스왑 공간을 생성합니다.

2.  **권한 수정**:
   ```bash 
   sudo chmod 600 /swapfile
   ```

3.  **스왑 영역 설정**:

  ```bash  
  sudo mkswap /swapfile
```

4.  **스왑 파일 활성화**:
  ```bash
  sudo swapon /swapfile
  ```
  
5.  **상태 확인**:
   ```bash
    sudo swapon -s
```

6.  **부팅 시 스왑 파일 자동 활성화 설정**:  
    `/etc/fstab` 파일을 열어 아래 내용을 추가합니다.
    
   ```bash 
   /swapfile swap swap defaults 0 0
```

7.  **적용 확인**:
    
   ```bash 
   free -h 
   ```
        

## 4. 결과

스왑 메모리를 설정함으로써 시스템의 안정성을 높일 수 있었고, RAM 부족으로 인한 서비스 중단을 예방할 수 있었습니다. 비록 HDD를 사용하는 스왑 메모리는 RAM보다 속도가 느리지만, 최소한의 서비스 가용성을 유지할 수 있었습니다. 이 방법을 통해 AWS Free Tier의 한계를 극복하고 서비스를 원활하게 운영할 수 있습니다.

<img width="1331" alt="스크린샷 2024-09-24 오후 7 08 51" src="https://github.com/user-attachments/assets/df884add-168a-4839-981f-59530cd829a6">

</details>
