# 室内环境监测上位机 App

基于 Android 的室内环境监测客户端，通过巴法云 MQTT 接收终端上报的传感器数据，并支持阈值下发、设备切换与报警提示。

## 功能

- 双设备（设备一 / 设备二）数据展示与切换
- 温湿度、可燃气体、烟雾、PM2.5、火焰等数据显示
- 阈值设置与下发，报警信息按节点标注
- 下拉刷新、实时连接状态提示
- 巴法云连接信息（私钥、主题、主机、端口）在 App 内配置，保存在本地 `SharedPreferences`

## 技术栈

- Java
- Android SDK：`compileSdkVersion 29`、`minSdkVersion 27`、`targetSdkVersion 29`
- 界面：XML 布局 + ConstraintLayout
- 通信：手写 MQTT 3.1.1 客户端（零第三方 MQTT 依赖），默认连接 `mqtt.bemfa.com:9501`

## 目录结构

```
environment-app-github/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/administrator/helloworld/
│   │   │   │   ├── MainActivity.java      # 主界面、设备切换、阈值下发
│   │   │   │   ├── MqttClient.java        # MQTT 3.1.1 连接/订阅/发布/重连
│   │   │   │   ├── BemfaClient.java        # 巴法云 TCP 通信实现
│   │   │   │   ├── SensorClient.java      # 传感器数据接收
│   │   │   │   ├── SensorData.java         # 数据模型
│   │   │   │   └── PullRefreshLayout.java  # 下拉刷新控件
│   │   │   ├── res/                       # 布局、图标、颜色、样式等资源
│   │   │   └── AndroidManifest.xml
│   │   ├── test/                          # 单元测试
│   │   └── androidTest/                   # 仪器化测试
│   ├── build.gradle
│   └── proguard-rules.pro
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew / gradlew.bat
└── .gitignore
```

## 运行方式

1. 用 Android Studio 选择 **Open** 打开本文件夹。
2. 等待 Gradle 同步完成（如提示缺少 Gradle Wrapper，可让 Android Studio 自动生成，或在项目根目录执行 `gradle wrapper`）。
3. 连接真机或启动模拟器后运行。
4. 首次进入在设置中填写巴法云私钥（uid）、两个主题以及主机/端口。

> 说明：`local.properties`（本机 SDK 路径）和 `build/`、`.gradle/` 等缓存目录不会提交，Android Studio 打开后会自动生成。

## 安全说明

仓库中不包含巴法云私钥或任何账号密码。私钥仅在 App 运行时由用户输入并保存在本机 `SharedPreferences` 中。

## 提交到 GitHub

```bash
cd environment-app-github
git init
git add .
git commit -m "feat: 室内环境监测上位机 App"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```
