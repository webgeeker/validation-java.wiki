WebGeeker-Validation for Java

一个强大的 Java 参数验证器，用于对API接口的请求参数进行合法性检查。

在实现服务端的API接口时，对于每一个接口的每一个参数，都应该检测其取值是否合法，以免错误的数据输入到系统中。这个工作可以说是费时费力，但又不得不做。

本工具就是针对这个工作而设计的，能够有效地减少编码量，代码可读性好。

看看下面这段代码，可以对用法有个大概印象，应该不难看懂：
```java
HashMap<String, Object> params = Validation.getParameters(request);

// 验证（如果验证不通过，会抛出异常）
Validation.validate(params, new String[] {
    "offset", "Required|IntGe:0", null,  // 参数"offset"必须是大于等于0的整数
    "count", "Required|IntGtLe:0,1000", null,  // 参数"count"是必需的且取值在 1 - 200 之间
});
```

支持多种数据类型的校验：整型、浮点型、bool型、字符串、数组、List、Map，能够验证嵌套的数据结构中的参数，还支持带条件判断的验证。
