application.properties配置如下

```
#activeMQ配置
spring.activemq.broker-url=tcp://192.168.1.101:61616  
spring.activemq.in-memory=true  
spring.activemq.pool.enabled=false
```

pom文件中添加依赖如下

```
<!-- activeMQ工具组件 -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-activemq</artifactId>
</dependency>
```

消息生产者demo

```
@Service("producer")  
public class Producer {
    @Autowired
    private JmsMessagingTemplate jmsTemplate;

    // 发送消息，destination是发送到的队列，message是待发送的消息
    public void sendMessage(Destination destination, final String message) {
        jmsTemplate.convertAndSend(destination, message);
    }
}
```
消息消费者

```
@Component
public class Consumer {
    // 使用JmsListener配置消费者监听的队列，其中text是接收到的消息
    @JmsListener(destination = "mytest.queue")
    public void receiveQueue(String text) {
        System.out.println("Consumer收到的消息为:" + text);
    }
}
```

测试用例

```
@RunWith(SpringRunner.class)
@SpringBootTest
public class SpringbootJmsApplicationTests {
	
	@Autowired
	private Producer producer;
	
	@Test
	public void contextLoads() throws InterruptedException {

		Destination destination = new ActiveMQQueue("mytest.queue");
		
		for(int i=0; i<100; i++){
			producer.sendMessage(destination, "发送了第" + i + "条消息");
		}
	}
}
```
