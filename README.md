# GhostLock for haotian

面向 **haotian** 的 GhostLock ARM64 源码，默认使用 CVE-2026-98260 后端。目标内核：

```text
6.6.118-android15-8-gf72a02f47f4b-abogki551678766-4k
```

## 适配内容

* 使用 haotian `boot.img` 中的 ARM64 kernel Image 和 BTF/kallsyms 信息；
* 匹配 `k\_itimer=0x108`、`it.cpu=0x78`、`task\_struct.cred=0x820` 等布局；
* 匹配 timer trace 返回点 `0xffffffc080195d9c`；
* 匹配 task cache 分配大小 `0x14c0`；
* 匹配 `selinux\_state=0xffffffc08237a350` 及相关静态符号；
* KernelSU late-load 使用 `android15-6.6` KMI；
* 提供独立的 haotian payload 源码和构建脚本。

## 源码结构

```text
app/                         Android App
profile-core/                内核配置处理
src/                         Native 代码
third\_party/cve-2026-98260-haotian/
├── build.sh                 haotian payload 构建脚本
└── cve-2026-98260-haotian.c haotian payload 源码
tools/                       内核提取与分析工具
```

## 构建要求

* Android SDK；
* Android NDK（参考构建使用 28.2.13676358）；
* Gradle 9.7.1；
* ARM64 构建环境。

先构建 payload：

```sh
export ANDROID\_NDK\_HOME=/path/to/android-ndk
./third\_party/cve-2026-98260-haotian/build.sh
```

脚本会生成：

```text
app/src/main/assets/cve98260/cve-2026-98260-uid0
```

参考 payload SHA-256：

```text
1dc1ee16e30357cf8a0a14fe7641c55c0540c66db78fb27fe6a3a5322cde1f5c
```

然后构建 ARM64 release APK：

```sh
gradle :app:assembleRelease -PGHOSTLOCK\_ABIS=arm64-v8a
```

输出：

```text
build/app/outputs/apk/release/GhostLock-v1.7(93)-arm64-v8a-release.apk
```

`GHOSTLOCK\_ABIS=arm64-v8a` 必须保留；当前构建脚本未指定该属性时默认输出 ARM32，不适用于本目标。



## License

项目整体许可见 `LICENSE`。第三方 exploit 的来源和原始许可声明保留在对应源码中。

