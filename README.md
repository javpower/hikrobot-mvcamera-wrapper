# hikrobot-mvcamera-wrapper

海康机器人 MVS 工业相机 Java SDK（`MvCameraControlWrapper.jar`）的 JitPack 包装器。

将官方 SDK 的 JAR 发布到 JitPack，使其他项目可以通过标准 Maven 依赖引用，无需 `system` scope。

## 使用方式

### 1. 添加 JitPack 仓库

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

### 2. 添加依赖

```xml
<dependency>
    <groupId>com.github.javpower</groupId>
    <artifactId>hikrobot-mvcamera-wrapper</artifactId>
    <version>4.7.0</version>
</dependency>
```

### 3. Gradle

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.javpower:hikrobot-mvcamera-wrapper:4.7.0'
}
```

## 替代 system scope

之前需要这样引入：

```xml
<!-- 旧方式：无法发布到 Maven Central -->
<dependency>
    <groupId>com.hikrobot</groupId>
    <artifactId>mvcamera-control-wrapper</artifactId>
    <version>4.7.0</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/../libs/mvs/MvCameraControlWrapper.jar</systemPath>
</dependency>
```

现在改为：

```xml
<!-- 新方式：标准 Maven 依赖，可发布到 Maven Central -->
<dependency>
    <groupId>com.github.javpower</groupId>
    <artifactId>hikrobot-mvcamera-wrapper</artifactId>
    <version>4.7.0</version>
</dependency>
```

## 版本说明

| Wrapper 版本 | MVS SDK 版本 |
|-------------|-------------|
| 4.7.0 | MVS 4.7.0 |

## SDK 说明

`MvCameraControlWrapper.jar` 包含以下类：

- `MvCameraControl` — 相机控制核心（枚举、连接、采集等）
- `MvCameraControlDefines` — 所有结构体和枚举定义
- `CameraImageCallBack` — 图像回调接口
- `CameraEventCallBack` — 事件回调接口
- `CameraControlException` — 异常类

**注意：** 此项目仅发布 Java JAR 包。原生动态库（.dll / .so）需另行部署到运行环境。

## 原生库部署

MVS SDK 的原生库需要安装在运行环境的系统路径中，或通过项目资源打包：

| 平台 | 库路径 |
|------|--------|
| Windows | `C:\Program Files (x86)\MVS\Runtime\Win64_x64\` |
| Linux | `/opt/MVS/lib/` |

或从 [海康机器人官网](https://www.hikrobotics.com/) 下载 MVS 安装包。
