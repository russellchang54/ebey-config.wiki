统一消息总线

![消息总线](https://github.com/russellchang54/PM/blob/master/%E7%BB%9F%E4%B8%80%E6%B6%88%E6%81%AF%E6%80%BB%E7%BA%BF.png)


通过eureka.client.serviceUrl.defaultZone参数指定服务注册中心，用于服务的注册与发现，再将spring.cloud.config.discovery.enabled参数设置为true，开启通过服务来访问Config Server的功能，最后利用spring.cloud.config.discovery.serviceId参数来指定Config Server注册的服务名

在config-clinet的pom.xml中新增spring-boot-starter-actuator监控模块，其中包含了/refresh刷新API
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

除了在每个应用里，引入spring cloud bus，在Config Server中也引入Spring Cloud Bus
RabbitMQ
pom.xml文件里加入：
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bus-amqp</artifactId>
</dependency>

配置文件里加入：
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
spring.rabbitmq.username=springcloud
spring.rabbitmq.password=123456

应用多出/bus/refresh请求

通过触发Spring Cloud Bus的/bus/refresh接口，从而触发总线上其他服务实例的/refresh
为了支持灰度发布，/bus/refresh接口还提供了destination参数，如：
/bus/refresh?destination=customers:9000，
/bus/refresh?destination=customers:**