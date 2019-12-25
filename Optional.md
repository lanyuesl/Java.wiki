# Optional使用技巧

[TOC]

## 为null则抛出异常

原始代码

```java
User user = Dome.getUser();
if(user == null) {
    throw new Exception("user is null");
}
```

Optional简化代码

```java
User user = Optional.ofNullable(Dome.getUser()).orElseThrow(() -> new Exception("user is null"));
```

或者

```java
User user = Optional.of(Dome.getUser());
```

## 非null则运行程序

原始代码

```java
if(user!=null){
    dosomething(user);
}
```

Optional简化代码

```java
 Optional.ofNullable(user).ifPresent(u->dosomething(u));
```

## 是null则新建对象

原始代码

```java
User user = Dome.getUser();
if (user = null) {
    user = new User("Tom");
}
```

```java
String userName = user.getUserName();
if (userName = null) {
    user = "Tom";
}
```

Optional简化代码

```java
User user = Optional.ofNullable(Dome.getUser()).orElse(new User("Tom"));
```

```java
String userName = Optional.ofNullable(user.getUserName()).orElse("Tom");
```

## 是null则运行代码新建对象

原始代码

```java
User user = Dome.getUser();
if (user = null) {
    user = new User();
    user.setUserName("Tom");
}
```

Optional简化代码

```java
User user = Optional
            .ofNullable(Dome.getUser())
            .orElseGet(() -> {
                User user = new User(); 
                user.setUserName("Tom"); 
                return user;
            });
```

> `orElseGet`可以完全替换`orElse`，`orElse`是特殊场景下`orElseGet`的简单形式。

## 过滤

原始代码

```java
User user = Dome.getUser();
if (user != null) {
    if (user.getAge() > 18) {
        return user;    
    }
}
return new User(18);
```

Optional简化代码

```java
return Optional.ofNullable(Dome.getUser())
               .filter(u -> u.getAge() > 18)
               .orElse(new User(18));
```

## 连续null判断（map用法）

原始代码
```java
public String getCity(User user)  throws Exception{
    if(user!=null){
        if(user.getAddress()!=null){
            Address address = user.getAddress();
            if(address.getCity()!=null){
                return address.getCity();
            }
        }
    }
    throw new Excpetion("取值错误"); 
}
```

Optional简化代码

```java
public String getCity(User user) throws Exception{
    return Optional.ofNullable(user)
                   .map(u-> u.getAddress())
                   .map(a->a.getCity())
                   .orElseThrow(()->new Exception("取指错误"));
}
```

## Optional全部接口

|方法|描述|
|---|---|
|`static<T> Optional<T> empty()`|返回空的 Optional 实例|
|`boolean equals(Object obj)`|判断其他对象是否等于Optional, 传入对象为Optional类型且值相等|
|`Optional<T> filter(Predicate<? super <T> predicate)`|如果值存在，并且这个值匹配给定的 predicate，返回一个Optional用以描述这个值，否则返回一个空的Optional。|参考<a href="#过滤">过滤</a>|
|`<U> Optional<U> flatMap(Function<? super T,Optional<U>> mapper)`|如果值存在，返回基于Optional包含的映射方法的值，否则返回一个空的Optional|
|`T get()`|如果在这个Optional中包含这个值，返回值，否则抛出异常：NoSuchElementException|
|`int hashCode()`|返回存在值的哈希码，如果值不存在 返回 0|
|`void ifPresent(Consumer<? super T> consumer)`|如果值存在则使用该值调用 consumer , 否则不做任何事情|
|`boolean isPresent()`|如果值存在则方法会返回true，否则返回 false|
|`<U>Optional<U> map(Function<? super T,? extends U> mapper)`|如果有值，则对其执行调用映射函数得到返回值。如果返回值不为 null，则创建包含映射返回值的Optional作为map方法返回值，否则返回空Optional|
|`static <T> Optional<T> of(T value)`|返回一个指定非null值的Optional|
|`static <T> Optional<T> ofNullable(T value)`|如果为非空，返回 Optional 描述的指定值，否则返回空的 Optional|
|`T orElse(T other)`|如果存在该值，返回值， 否则返回 other|
|`T orElseGet(Supplier<? extends T> other`)|如果存在该值，返回值， 否则触发 other，并返回 other 调用的结果|
|`<X extends Throwable> T orElseThrow(Supplier<? extends X> exceptionSupplier)`|如果存在该值，返回包含的值，否则抛出由 Supplier 继承的异常|
|`String toString()`|返回一个Optional的非空字符串，用来调试|
|`Optional<T> or(Supplier<? extends Optional<? extends T>> supplier)`|如果一个 Optional包含值，则返回自己；否则返回由参数 supplier 获得的 Optional|
|`void ifPresentOrElse(Consumer<? super T> action, Runnable emptyAction)`|如果一个 Optional包含值，则对其包含的值调用函数action，即 action.accept(value)；如果Optional不包含值，那么ifPresentOrElse便会调用 emptyAction，即emptyAction.run()|
|`Stream<T> stream()`|stream方法的作用就是将Optional转为一个Stream，如果该Optional中包含值，那么就返回包含这个值的Stream；否则返回一个空的 Stream(Stream.empty())|
