# PDCache

![JDK 14](https://img.shields.io/badge/JDK-14-green.svg "SDK") ![Apache 2](https://img.shields.io/badge/license-Apache%202-blue.svg "License")

-------------------------------------------------------------------------------

## 简介

轻量级数据缓存工具，用于在程序内部缓存可丢失型的数据。

该工具目前仅用于保存类似 数据生成的 json 字符串 之类的可丢失的数据

## 使用方法
请导入其 `jar` 文件,文件在 **发行版** 或项目的 **jar** 文件夹下可以找到

**发行版中可以看到全部版本<br/>项目下的 jar 文件夹是当前最新的每夜版**

> PDCache.jar 是不带依赖的包，PDCache_bin.jar 是内置了依赖的包

接着根据自己的环境进行导入
> 具体导入方法请 百度 或者 Google

## 开始

根据需要在此处寻找自己需要的缓存工具。

- 缓存工具
  - [Cache](Cache?sort_id=2073053)
  - [MapCache](MapCache?sort_id=2073067)
  - 自填充变种
    - [SCache](Cache?sort_id=2073053#自填充变种-scache)
    - [SMapCache](MapCache?sort_id=2073067#自填充变种-smapcache)
    - [TimeMapCache](TimeMapCache?sort_id=3147217)

> 所有工具都可以在索引类 `PDCache` 类中找到对应的快速构造方法

### 示例
```java
Cache ca = PDCache.Cache()
                  // 指定缓存数据的类型
                  .build(Object.class);
```

## 你需要知道的

### 可清理对象 `CanClean` 接口

缓存的内容可以是这个接口的实例，接口中的 `getclean()` 方法要求返回一个 `Runnable` 接口实例。

返回的 `Runnable` 作用于 `Cleanable.register()` 方法的第二个参数，既对象被 **jvm** 回收时运行的销毁用回调。

获取到接口后工具在注册缓存前会调用 `Cleaner.create().register([ CanClean ], [ Runnable ]);` 方法，并且记录返回的控制对象。

在手动清除数据或者关闭缓存工具的时候会进行调用。获取数据时会等待对应的缓存位置释放完成再进行获取

### 示例
```java
// 使用 CanClean 作为缓存内容
cache.set(new CanClean() {
    public @NotNull
    Runnable getclean() { return () -> System.out.println("爷被回收了！"); }
});
```

### 自填充缓存

该类缓存没有 `put` 类型的方法

该类缓存不可手动放入数据，需要在构造的时候注册填充方法。在获取时如果没有对应的缓存则会调用填充方法生成数据并加入缓存中。

根据工具的不同，使用的填充接口也不同

该类缓存为对应缓存工具的变种实现，与原工具的区别为名字前多了个 **S** 。比如 **Cache** 的自填充变种则为 **SCache**