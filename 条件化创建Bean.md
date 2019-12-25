>  spring 4.x才有的新功能

#  执行某一段函数，返回true则创建Bean

```java
// 判断是否是windows操作系统
public class WindowsCondition implements Condition {
    public boolean matches(ConditionContext context,AnnotatedTypeMetadata metadata) {
        return context.getEnvironment().getProperty("os.name").contains("Windows");
    }
}
```
```java
// 判断是否是linux操作系统
public class LinuxCondition implements Condition {
    public boolean matches(ConditionContext context,AnnotatedTypeMetadata metadata) {
        return context.getEnvironment().getProperty("os.name").contains("Linux");
    }
}
```
```java
@Configuration
public class MyConifg {
    @Bean
    @Conditional(WindowsCondition.class) //①
    public void windowsListService() {
        doSomething();
    }

    @Bean
    @Conditional(LinuxCondition.class) //②
    public void linuxListService() {
        doSomething();
    }
}
```

# 根据配置项判断是否创建bean

application.properties

```
myconfig=true
```

```java
@Configuration
public class MyConifg {
    @Bean
    @ConditionalOnProperty(value = "${myconfig}",havingValue = "true", matchIfMissing = true)
    public void myBean() {
        doSomething();
    }
}
```

# 其他Bean条件创建方式
- ConditionalOnBean
- ConditionalOnClass
- ConditionalOnMissBean
- ConditionalOnMissClass
- ConditionalOnNotWebApplication
- ……


