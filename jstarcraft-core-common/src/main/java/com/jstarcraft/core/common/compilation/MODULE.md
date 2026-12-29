# com.jstarcraft.core.common.compilation 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

在内存中把 Java 源码编译为字节码并加载为 Class：javax.tools 的系统 JavaCompiler 加自定义 FileManager 加 URLClassLoader。依赖 JDK tools.jar（根 pom 中 jdk.tools 为 system 范围，指向 `JAVA_HOME/lib/tools.jar`）。
不负责：脚本引擎执行（script 子项目）与字节码增强。

## 2. 核心接口与核心类

**MemoryCompiler**
- 角色：内存编译入口。
- 职责：compile(file, code) 把单个源文件编译为 Map<类名, 字节码>，编译失败抛 RuntimeException。
- 相关：内部创建 MemoryJavaFileManager 收集输出。

**MemoryClassLoader**
- 角色：内存类加载器，继承 URLClassLoader，实现 AutoCloseable。
- 职责：findClass 先走父加载器，失败则从字节码 Map defineClass；getBytes 取回字节码。
- 相关：utility 的 ClassUtility.bytes2Classes 用它装载。

**MemoryJavaFileManager**
- 角色：包级私有的 ForwardingJavaFileManager。
- 职责：makeStringSource 把源码字符串包装为 JavaFileObject；getJavaFileForOutput 把 class 输出截留到内存 Map。
- 相关：仅被 MemoryCompiler 使用。

## 3. 协作关系

典型过程：MemoryCompiler.compile("X.java", code) 得到 Map<String, byte[]>，交给 new MemoryClassLoader(bytes) 后 loadClass 得到 Class。utility.ClassUtility.classes2Bytes/bytes2Classes 封装字节码与 Class 的双向转换。MemoryCompilerTestCase 演示动态编译实现 Counter 接口的类并反射调用其方法。

## 4. 设计决策

- 编译与加载分离为两个类，中间以 Map<String, byte[]> 为交换格式；依据：MemoryCompiler、MemoryClassLoader 与 ClassUtility 的方法签名；理由：代码与笔记中未说明（compilation 包笔记仅为 ANTLR/JavaCC 参考链接）。
