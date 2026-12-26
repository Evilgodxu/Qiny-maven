# Qiny（轻音）公开 Maven 仓库

静态托管的远程 Maven 仓库，承载坐标 `io.github.qiny:qiny-*`，供第三方项目直接通过版本号引入。

仓库根地址：

推荐（GitHub Pages CDN，国内可达性更好）：

```
https://evilgodxu.github.io/Qiny-maven/
```

备用（raw 源，部分网络环境下可能较慢）：

```
https://raw.githubusercontent.com/Evilgodxu/Qiny-maven/main
```

## 使用方法

### 1. 添加仓库（`settings.gradle.kts`，一次即可）

```kotlin
dependencyResolutionManagement {
    repositories {
        maven { url = uri("https://evilgodxu.github.io/Qiny-maven/") }
        google()
        mavenCentral() // 协程、androidx.media 等外部传递依赖
    }
}
```

### 2. 在 `gradle/libs.versions.toml` 写版本号

```toml
[versions]
qiny = "0.0.3"

[libraries]
qiny-player = { module = "io.github.qiny:qiny-player", version.ref = "qiny" }
qiny-native = { module = "io.github.qiny:qiny-native", version.ref = "qiny" }
qiny-media  = { module = "io.github.qiny:qiny-media",  version.ref = "qiny" }
qiny-usb    = { module = "io.github.qiny:qiny-usb",    version.ref = "qiny" }
qiny-tag    = { module = "io.github.qiny:qiny-tag",    version.ref = "qiny" }
```

### 3. 模块依赖

```kotlin
dependencies {
    implementation(libs.qiny.player)
    implementation(libs.qiny.native) // 可选：自研无损核
    implementation(libs.qiny.media)  // 可选：媒体通知
    implementation(libs.qiny.usb)    // 可选：USB 独占
}
```

## 当前版本

- `0.0.3`：源码主仓 <https://github.com/Evilgodxu/Qiny/tree/v0.0.3>，发布说明与 Release 制品 <https://github.com/Evilgodxu/Qiny/releases/tag/v0.0.3>。
