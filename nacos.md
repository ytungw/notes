# nacos

## 将微服务注册到nacos

导入依赖

```xml
<!--注册中心-->
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
```

需要在配置文件中配置nacos的地址

```properties
spring.cloud.nacos.server-addr: 127.0.0.1:8848
```

需要在启动类上注解服务发现

```java
@EnableDiscoveryClient
@SpringBootApplication
public class OrderMainApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderMainApplication.class);
    }
}
```

## DIscoveryClient

springboot提供了DiscoveryClient来提供服务发现的api

```java
@SpringBootTest
public class DiscoveryTest {

    @Autowired
    private DiscoveryClient discoveryClient;

    @Test
    void test(){
        List<String> services = discoveryClient.getServices();
        for (String service : services) {
            List<ServiceInstance> instances = discoveryClient.getInstances(service);
            for (ServiceInstance instance : instances) {
                System.out.println(service+":"+instance.getHost()+":"+instance.getPort());
            }
        }
    }
}
```

## 负载均衡

依赖

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-loadbalancer</artifactId>
</dependency>
```



1.通过注入LoadBalancerClient实现

```java
public class OrderServiceImpl implements OrderService {
    @Autowired
    private LoadBalancerClient loadBalancerClient;
    
    @Autowired
    private RestTemplate restTemplate;
    
    privet Product getProductByIdWithBalancer(long productId){
        ServiceInstance choose = loadBalancerClient.choose("service-product");
        String url= "http://"+choose.getHost()+":"+choose.getPort()+"/product/"+productId;
        Product productById = restTemplate.getForObject(url, Product.class);
        return productById;
    }
}
```

2.通过在远程调用客户端@LoadBalanced

```java
@Configuration
public class ProductConfig {

    @Bean
    @LoadBalanced
    RestTemplate restTemplate(){
        return new RestTemplate();
    }
}
```

随后url中http://service-product/product/ 的服务名会自动替换host+port

```java
private Product getProductFromRemoteBalancedAnnotation(long productId) {
    String url = "http://service-product/product/" + productId;
    Product productById = restTemplate.getForObject(url, Product.class);
    return productById;
}
```



## 项目中使用nacos远程配置

namespace区分场景，group区分服务，DataId是配置

导入依赖

```xml
<!--配置中心-->
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
```

在配置文件中配置

```yml
server:
  port: 8000
spring:
  profiles:
    active: dev
  application:
    name: service-order
  cloud:
    nacos:
      server-addr: 127.0.0.1:8848
      config:
        namespace: ${spring.profiles.active}

---
spring:
  config:
    import:
      - nacos:common.properties?group=order
      - nacos:database.properties?group=order
    activate:
      on-profile: dev
```

## 在项目中获取配置

1.通过@Value("${}")的方式，搭配@RefreshScope来实现配置自动刷新

```java
@RestController
@RefreshScope
public OrderController(){
    @Value("${order.timeout}")
    String orderTimeOut;
    
	@Value("${order.auto-confirm}")
	String orderAutoConfirm;

	@GetMapping("/config")
	public String config(){
		return orderTimeOut+"-"+orderAutoConfirm;
	}
}
```



2.通过创建一个配置类的方式，在该类上添加@ConfigurationProperties，同时需要指定前缀

```java
@Data
@Component
@ConfigurationProperties(prefix = "order")
public class OrderProperties {
    String timeOut;

    String autoConfirm;
}
```

随后在Controller中自动注入并调用即可

```java
@RestController
public class OrderController {
    @Autowired
    private OrderProperties orderProperties;

    @GetMapping("/config")
    public String config(){
        return orderProperties.getTimeOut()+"-"+orderProperties.getAutoConfirm();
    }
}
```

## 监听配置变化

修改启动类搭配NacosConfigManager实现

```java
@EnableFeignClients
@EnableDiscoveryClient
@SpringBootApplication
public class OrderMainApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderMainApplication.class);
    }

    @Bean
    ApplicationRunner applicationRunner(NacosConfigManager nacosConfigManager){
        return args -> {
            System.out.println("==========");
            ConfigService configService = nacosConfigManager.getConfigService();
            configService.addListener("common.properties", "order", new Listener() {
                @Override
                public Executor getExecutor() {
                    return Executors.newFixedThreadPool(4);
                }

                @Override
                public void receiveConfigInfo(String s) {
                    System.out.println(s);
                }
            });
        };
    }
}
```

