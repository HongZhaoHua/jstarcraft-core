# com.jstarcraft.core.common.security 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。
> 所在子项目的整体定位与依赖见 [PROJECT.md](../../../../../../../../PROJECT.md)。

## 1. 定位与边界

本模块负责两类安全能力：`SecurityUtility` 提供编码转换、对称/非对称加解密与消息摘要的静态工具；`captcha` 子包提供图形验证码，由 `CodeGenerator` 实现类生成验证码文本、`Captcha` 实现类把文本绘制成图片。本模块不负责密钥与证书管理、权限控制或登录会话。

## 2. 核心接口与核心类

`com.jstarcraft.core.common.security` 包只有 `SecurityUtility` 一个类，能力按类别列表：

| 能力类别 | 方法 |
| --- | --- |
| 进制与编码 | `byte2Hex`/`hex2Byte`、`byte2Radix`/`radix2Byte`、`encodeBase64`/`decodeBase64` |
| 对称加密 | `getAes`/`encryptAes`/`decryptAes`、`encryptBlowfish`/`decryptBlowfish`、`encryptDes`/`decryptDes` |
| 非对称加密 | `getRsa(size)` 返回公私钥 `KeyValue`、`encryptRsa`/`decryptRsa` |
| 消息摘要 | `signatureMd5`、`signatureSha1`、`signatureSha224`、`signatureSha256`、`signatureSha384`、`signatureSha512` |

`captcha` 子包：

**Captcha**
- 角色：验证码图片接口。
- 职责：`generateImage(String content)` 把指定内容绘制成 `BufferedImage`；定义 bmp/gif/jpg/png/psd 图像格式常量。
- 相关：`AbstractCaptcha` 的父接口。

**AbstractCaptcha**
- 角色：三种验证码的公共基类。
- 职责：持有宽、高、干扰元素个数、背景色、字体与文字透明度，默认字体高度为高度的 0.75 倍；绘制风格留给子类实现。
- 相关：子类 `LineCaptcha`、`CircleCaptcha`、`ShearCaptcha`。

**CodeGenerator**
- 角色：验证码文本接口。
- 职责：`generate()` 返回 `KeyValue<String, String>`——key 是绘制到图片上的内容，value 是用于校验的答案。
- 相关：`AbstractGenerator` 的父接口。

**AbstractGenerator**
- 角色：随机字符类生成器的公共基类。
- 职责：持有基础字符集（默认数字+小写字母）与验证码长度。
- 相关：子类 `RandomGenerator`；`MathGenerator` 直接实现 `CodeGenerator`，不经过它。

其余类一览：

| 类名 | 职责 |
| --- | --- |
| RandomGenerator | 从基础字符集随机取字符，题目与答案相同。 |
| MathGenerator | 生成两位数加/减算式（减法保证左操作数不小于右操作数），题目为算式、答案为计算结果。 |
| LineCaptcha | 随机干扰线加彩色字符串。 |
| CircleCaptcha | 随机干扰圈加彩色字符串。 |
| ShearCaptcha | 字符串 X/Y 双向扭曲加干扰线。 |
| GraphicsUtility | AWT 绘图静态工具：创建画笔、居中绘制彩色字符串、随机颜色、设置透明度等。 |

## 3. 协作关系

一次典型验证码流程（见 CaptchaTestCase）：

1. 使用方选择生成器（如 `new MathGenerator(2)`），调用 `generate()` 得到 `KeyValue`（key 为算式文本，value 为答案）。
2. 使用方构造验证码（如 `new CircleCaptcha(300, 100, 5)`），把 key 传入 `generateImage(key)`。
3. 实现类经 `GraphicsUtility.createGraphics` 建画布与画笔，先画干扰元素再调 `drawStringColourful` 写内容，返回 `BufferedImage`。
4. 使用方保存 value，在用户提交后比对。

生成器与验证码是两个独立维度：`CodeGenerator` 决定"出什么题"，`Captcha` 决定"怎么画"，通过字符串内容组合。随机数统一来自 utility 包的 `RandomUtility`。

## 4. 设计决策

1. 文本生成与图片绘制拆成 `CodeGenerator` 与 `Captcha` 两个独立接口，通过字符串内容组合。（依据：Captcha.java 与 CodeGenerator.java 的接口定义、CaptchaTestCase.java 的组合用法；理由：代码与笔记中未说明。日期：未记录（2026-12-14 扫描确认仍生效）。）
2. `generate()` 返回 `KeyValue<String, String>` 区分展示内容与校验答案，以支持算式验证码。（依据：MathGenerator.java 的 `generate` 实现。日期：未记录（2026-12-14 扫描确认仍生效）。）
