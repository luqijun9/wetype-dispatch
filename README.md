# wetype-dispatch

> 本仓库仅作为**构建机借用点**存在，不包含任何业务源码。

## 它做什么

`WeType-Swipe`（私有仓库）在 `main` 上收到 push 后，会通过 `repository_dispatch` 通知本仓库；
本仓库的 `构建私有项目` 工作流随后：

1. 用 `PRIVATE_REPO_TOKEN` 检出私有仓库指定提交
2. 在公开仓库的 4 vCPU / 16 GB runner 上执行单元测试与 `assembleRelease`
3. 用仓库 Secrets 中的永久证书签名，并校验证书指纹
4. 通过 `gh release` 把 APK、源码 ZIP、SHA256 校验文件发布回**私有仓库**

产物与源码都不会停留在本仓库。

## 安全边界

- 触发器只有 `repository_dispatch` 与手动 `workflow_dispatch`，**不接受 pull_request**，
  第三方无法让本仓库的 workflow 执行其代码，因此 Secrets 不会被读取
- `PRIVATE_REPO_TOKEN` 只对私有仓库有 `Contents: Read and write` 权限
- 构建日志是公开的：编译报错可能显示源码行，属已知取舍
