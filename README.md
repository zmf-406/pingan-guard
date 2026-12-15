# 苹安卫士 · 苹果树健康检测 APP（离线版）

v2.0.0 · 一个把**模型、数据库、推理引擎全部塞进安装包**的 Android 应用。装好即可识别，不需要服务器，也不需要联网。

## 下载

到 [Releases](https://github.com/zmf-406/pingan-guard/releases) 页面下载 `PingAnGuard_v2.0.0_offline.apk`，或直接点：

```
https://github.com/zmf-406/pingan-guard/releases/download/v2.0.0/PingAnGuard_v2.0.0_offline.apk
```

## 包里到底装了什么

| 组件 | 实现 | 说明 |
| --- | --- | --- |
| 识别模型 | MobileNetV3-Small（192×192，4 类） | `assets/model_prog.onnx`，6.1 MB，导出自 `model_prog.pth` |
| 推理引擎 | ONNX Runtime for Android 1.17.1 | 纯 CPU，单张 45–60 ms |
| 数据库 | SQLite（7 张表） | `pingan_guard.db`，与 MySQL 版同构 |
| 账号体系 | 本地 PBKDF2 + 会话 | 数据只在手机上 |
| AI 咨询 | DeepSeek 直连 | 需在设置里填自己的 API Key |

7 张表：`users`、`diseases`、`diagnoses`、`consult_sessions`、`consult_messages`、`api_usage`、`feedback`。

## 实测数据

- ONNX 与 PyTorch 在 30 张测试图上最大概率偏差 `2.8e-06`，分类一致 30/30。
- 模拟器实拍：苹果黑星病 96.64%，端侧推理 45 ms（飞行模式，无网络）。
- 断网状态下注册、识别、历史、百科、设置全部可用。

## 安装与使用

1. 下载 APK（约 21 MB），允许“未知来源”安装。
2. 注册任意手机号（≥6 位）+ 密码（≥6 位），数据只写本机。
3. 拍照或从相册选叶片图，3 秒内出结果，自动存历史。
4. 想用 AI 对话：`我的 - 设置` 填入 DeepSeek API Key（默认模型 `deepseek-4.1-flash`）。不填不影响识别、百科、历史。

## 说明

- 包名 `com.pingan.guard`，minSdk 26 / targetSdk 34，ABI：arm64-v8a、x86_64。
- 自签名证书，仅供学习与演示；上架应用商店需换正式证书。
- 识别仅覆盖苹果叶片 4 类，结果仅供参考。
