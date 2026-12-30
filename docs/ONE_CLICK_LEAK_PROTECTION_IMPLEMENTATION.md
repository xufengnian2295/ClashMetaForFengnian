# DragonRealm 一键防泄漏加固实现记录

## 补丁定位

- 补丁：`patches/0003-one-click-leak-protection.patch`
- 源码基线：`MetaCubeX/ClashMetaForAndroid` commit `1ab81ff2d57b75358ce18c8eaa179afbbf6428fc`
- 工作分支：`feature/fengnian-expiry-tun-diagnostics`
- Mihomo 子模块基线：`d3dadabf36a8bc9b957f3b023e2b41d47cc17cd0`
- 补丁基于 2026-12-31 提供的 DragonRealm 工作树快照，包含当时尚未提交的诊断页、订阅提醒和品牌改动。它是该工作树上的增量补丁，不是面向干净上游源码的独立补丁。

## 实现内容

1. 在 ServiceStore 增加持久化防泄漏开关，以及 VPN、DNS 劫持和 IPv6 原始值备份。
2. 通过 Kotlin → JNI → Go 设置 DNS 加固状态；Go 层使用 atomic.Bool 保存开关。
3. `patchDns` 仅在开关开启时执行 `hardenDnsLeakProtection`。关闭时重新从原始配置读取并按原逻辑处理，不修改订阅配置文件。
4. 配置加载和订阅导入/更新前同步该开关，避免重启或更新配置后状态失效。
5. 服务启停时清空旧的 TUN 状态和当前配置名，避免重启期间误把上一次的状态当成本次加载成功。\n6. 诊断页增加一键加固和恢复入口；先请求系统 VPN 授权，再保存原设置、启用 TUN/DNS 劫持/IPv6，停止旧服务后重启正确的服务类型。
7. 等待当前配置重新加载且 TUN 确认建立后执行 IPv4、IPv6、DNS 复检。失败时回滚本次写入的设置；成功时保留备份，供用户稍后恢复。
8. DNS Split 显示为分流结果，并提示 CN 域名可能按预期使用国内解析；IPv6 出口无法验证时明确提示，不伪装成 IPv6 检测成功。

## 验证记录

已完成：
- `gofmt` 检查。
- `git diff --check`（本次涉及文件）无空白错误。
- 诊断页布局和中英文 strings XML 解析通过。
- `git apply --check` 在提供的原始工作树快照上通过。

尚未完成：
- Gradle 编译未能启动：当前环境无法访问 `services.gradle.org` 下载项目所需 Gradle Wrapper。
- Go 单测未能完成：依赖下载在网络超时后中止。
- 未执行 Android NDK/CGo/JNI 完整构建。
- 未进行真机验证；尤其尚未验证 VPN 授权、服务切换、TUN 建立、真实 DNS 分流和恢复流程。

## 重要边界

- 没有修改 Mihomo 子模块。
- 没有包含或上传 `release.keystore`、签名文件、缓存和 IDE 文件。
- 没有向 MetaCubeX 官方仓库推送。
- 现有 `Failed to authenticate with proxy` 属于独立代理认证缺陷。本功能不会把该错误当作检测成功；若复检失败，会进入失败回滚流程。
- 编译、单测和真机验证状态必须分别记录，不能互相替代。
