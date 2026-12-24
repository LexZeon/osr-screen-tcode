# CUDA verification diagnostic prerelease (2.1.2rc1)

This is a diagnostic build, not a confirmed fix for the RTX 4070 report.
The stable v2.1.1 release is unchanged.

- Failed verification now reports the candidate ONNX Runtime/CUDA version, reason and bounded loader error text when available. The previously active runtime is preserved.
- Extract the entire Windows ZIP to a separate folder and start with Start.cmd. Open GPU setup and run the CUDA installer once. If verification fails, copy the exact error text, redacting any local usernames or personal paths. Include Windows version and whether failure occurs during the download or verification stage. Do not share full logs or private configuration.
- A successful synthetic CUDA check does not establish model-specific readiness. Original v2.1.1 installation passed on RTX 4090 Laptop GPU, driver 621.40; RTX 4070 failure remains unverified. This build does not bundle additional GPU libraries or require a driver downgrade.

## 中文

本版仅用于诊断 CUDA 验证失败，不代表已修复 RTX 4070 的实际故障。正式版 v2.1.1 保持不变。
完整解压 Windows ZIP 至独立目录，双击 Start.cmd，打开 GPU 设置并执行一次 CUDA 安装。
若失败，请提供具体报错、Windows 版本，以及失败发生在下载还是验证阶段；提交前请遮盖本机用户名和私人路径。无需提供完整日志或个人配置。
