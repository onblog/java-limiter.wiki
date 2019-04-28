如果你是第一次使用CurrentLimiting限流器，建议你先做一个Demo去熟悉它。

1.Maven
```xml
        <dependency>
            <groupId>cn.yueshutong</groupId>
            <artifactId>spring-boot-starter-current-limiting</artifactId>
            <version>0.0.7.RELEASE</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.jsoup</groupId>
            <artifactId>jsoup</artifactId>
            <version>1.11.3</version>
        </dependency>
```

2.配置application文件
```properties
current.limiting.enabled=true
current.limiting.rule.qps=2
current.limiting.rule.fail-fast=true
current.limiting.rule.initial-delay=0
current.limiting.rule.overflow=false
#current.limiting.cloud-enabled=true
server.port=8080
```

3.DemoApplication.java

```java
@SpringBootApplication
@EnableScheduling
@RestController
public class DemoApplication {

    @Value("${server.port}")
    private String port;

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
    private Logger logger = LoggerFactory.getLogger(getClass());

    @RequestMapping("/**")
    public String demo(){
        logger.warn("hello");
        return "hello";
    }

    @Scheduled(fixedRate = 1)
    public void task(){
        try {
            Jsoup.connect("http://127.0.0.1:"+port+"/hello").get();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    @Scheduled(fixedRate = 1)
    public void task2(){
        try {
            Jsoup.connect("http://127.0.0.1:"+port+"/hello").get();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    @Scheduled(fixedRate = 1)
    public void task3(){
        try {
            Jsoup.connect("http://127.0.0.1:"+port+"/hello").get();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

}
```
![](https://github.com/yueshutong/spring-boot-starter-current-limiting/blob/master/picture/yulan.png)