## 简介
> 单例模式，属于创建类型的一种常用的软件设计模式。通过单例模式的方法创建的类在当前进程中只有一个实例（根据需要，也有可能一个线程中属于单例，如：仅线程上下文内使用同一个实例）
## 使用场景
> 对于系统中的某些类来说，只有一个实例很重要，例如，一个系统中可以存在多个打印任务，但是只能有一个正在工作的任务；一个系统只能有一个窗口管理器或文件系统；一个系统只能有一个计时工具或ID(序号)生成器。如在Windows中就只能打开一个任务管理器。
## 实现方式
com.johnny.pattern.build.singlton包有具体实现

| 实现方式 | 线程安全 | 懒加载 |
|---------|---------|--------|
|  饿汉式 |    √     |       |
|  懒汉式 |          |    √   |
|  双重检验锁 |   √    |    √   |
|  静态内部类 |   √    |    √   |
|  枚举方式 |   √    |       |
## 为什么推荐枚举方式
> 使用枚举实现单例的方法虽然还没有广泛采用，但是单元素的枚举类型已经成为实现Singleton的最佳方法。  --《Effective Java》 by Josh Bloch<br/>
在com.johnny.pattern.build.singlton.HungrySingletonTest中有两个测试分别指出单例模式要注意的问题
1. 构造器私有并不能完全阻止外部创建对象  --反射
```java
    @Test
    public void test2() throws NoSuchMethodException, IllegalAccessException, InvocationTargetException, InstantiationException {
        Class<HungrySingleton> clazz = HungrySingleton.class;
        Constructor<HungrySingleton> constructor = clazz.getDeclaredConstructor();
        constructor.setAccessible(true);
        HungrySingleton hungrySingleton1 = constructor.newInstance();
        HungrySingleton hungrySingleton2 = constructor.newInstance();
        Assert.assertTrue(hungrySingleton1 == hungrySingleton2);
    }
```

2. 反序列化会生成一个新的对象
```java
    @Test
    public void test3() {
        HungrySingleton instance = HungrySingleton.getInstance();
        String filePath = System.getProperty("user.dir") + File.separator + "target" + File.separator + "instance.obj";
        try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(filePath));
             ObjectInputStream ois = new ObjectInputStream(new FileInputStream(filePath))) {
            oos.writeObject(instance);
            oos.flush();
            Object obj = ois.readObject();
            Assert.assertTrue(instance == obj);
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
```
**`枚举不能通过反射创建实例`**\
以下是java.lang.reflect.Constructor#newInstance
```java
    @CallerSensitive
    public T newInstance(Object ... initargs)
        throws InstantiationException, IllegalAccessException,
               IllegalArgumentException, InvocationTargetException
    {
        if (!override) {
            if (!Reflection.quickCheckMemberAccess(clazz, modifiers)) {
                Class<?> caller = Reflection.getCallerClass();
                checkAccess(caller, clazz, null, modifiers);
            }
        }
        // 看这里!!!!!!!!!!!!!!!!!!!
        // 文档也提到了IllegalArgumentException if this constructor pertains to an enum type.
        if ((clazz.getModifiers() & Modifier.ENUM) != 0)
            throw new IllegalArgumentException("Cannot reflectively create enum objects");
        ConstructorAccessor ca = constructorAccessor;   // read volatile
        if (ca == null) {
            ca = acquireConstructorAccessor();
        }
        @SuppressWarnings("unchecked")
        T inst = (T) ca.newInstance(initargs);
        return inst;
    }
```
关于java.lang.reflect.Modifier不过多介绍,看表\
EnumSingleton.class.getModifiers() 值为0x4001 对应修饰符public final enum

| 修饰符 | 值(hex) | 修饰符 | 值(hex) |
|---------|------|--------|---------|
| PUBLIC | 0x00000001 |INTERFACE| 0x00000200|
| PRIVATE| 0x00000002 | ABSTRACT | 0x00000400|
|PROTECTED| 0x00000004|STRICT | 0x00000800 |
| STATIC | 0x00000008 |BRIDGE|0x00000040|
|FINAL | 0x00000010  |VARARGS|0x00000080|
|SYNCHRONIZED | 0x00000020|SYNTHETIC|0x00001000
|VOLATILE |0x00000040 |ANNOTATION|0x00002000|
|TRANSIENT| 0x00000080|ENUM|0x00004000|
|NATIVE | 0x00000100|MANDATED|0x00008000|

**`枚举反序列化时得到原单一实例,不会产生新对象`**\
最后通过java.lang.Enum#valueOf(Class<T> enumType,String name)获得枚举实例\
细节阅读java.io.ObjectInputStream#readObject

## singleton in JDK
```java
package java.lang;
/**
 * 标准的懒汉式singleton
 **/
public class Runtime {
    private static Runtime currentRuntime = new Runtime();

    /**
     * Returns the runtime object associated with the current Java application.
     * Most of the methods of class <code>Runtime</code> are instance
     * methods and must be invoked with respect to the current runtime object.
     *
     * @return  the <code>Runtime</code> object associated with the current
     *          Java application.
     */
    public static Runtime getRuntime() {
        return currentRuntime;
    }

    /** Don't let anyone else instantiate this class */
    private Runtime() {}
        public static Runtime getRuntime() {
        return currentRuntime;
    }
    
    ...other methods...
}
```

## singleton in spring
spring 中 bean 的scope默认就是singleton的\
但是与我们上面直接设计单例类不同,spring的单例指的是我们从spring容器`retrieve`实例时,每次都得到同一个对象.\
其实现是使用的注册表的方式,将对象放入map缓存起来
```java
package org.springframework.beans.factory.support;
public class DefaultSingletonBeanRegistry extends SimpleAliasRegistry implements SingletonBeanRegistry {
    /** Cache of singleton objects created by FactoryBeans: FactoryBean name --> object */
    private final Map<String, Object> singletonObjects = new ConcurrentHashMap<>(256);
......
}
```



