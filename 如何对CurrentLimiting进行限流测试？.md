配置application文件
```properties
current.limiting.enabled=true
current.limiting.rule.qps=3
current.limiting.rule.fail-fast=true
current.limiting.rule.initial-delay=0
current.limiting.rule.overflow=false
#current.limiting.cloud-enabled=true
server.port=8080
```
App.java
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
Maven
```xml
        <dependency>
            <groupId>cn.yueshutong</groupId>
            <artifactId>spring-boot-starter-current-limiting</artifactId>
            <version>0.0.6.RELEASE</version>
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