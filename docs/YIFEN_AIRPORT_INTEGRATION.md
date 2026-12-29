# 一分机场适配调查

调查日期：2026-12-29

## 已确认的用户侧信息

- 用户使用的服务商为“一分机场”。
- 2026-12-04 的历史对话中，用户提供过旧订阅地址形式：`https://www.yfjc.xyz/api/v1/client/subscribe?token=…`。此处只保留不含 token 的 URL 模式；禁止将完整 token 写入仓库、构建日志、截图或 issue。
- 历史订阅测试曾显示 Hysteria2/VLESS 节点和约 4.69 TB 剩余流量；这是当时订阅状态，不代表当前套餐数据。
- 当时面板类型没有确认，不能直接认定为 Xboard 或 V2Board。

## 官方公开信息

一分机场通知频道公开页面（https://telegram.me/s/yfjcpindao）将官网链接指向 `https://一分机场.com`，并提供官方客服账号。其公开公告曾说明：
- 不同套餐设置同时在线设备数量上限；
- 超出上限时，系统可能自动重置订阅链接，用户需要回官网重新导入；
- 官方提醒用户不要把订阅链接输入不可信的转换网站或节点提取工具。

该公告在历史公开消息中可见，具体套餐上限和当前执行规则应以用户当前账户面板为准。不能将在线设备上限误读为“当前在线设备数 API”。

公开通知还指出，用户可在官网个人中心重置订阅链接。由此可见，订阅 URL/token 属于高敏感凭据；本项目不得把它上传到 GitHub Actions、第三方检测 API 或任何外部日志。

## 当前技术判断

1. **流量与到期时间**：优先使用 Clash/Mihomo 已有的 `subscription-userinfo` 响应头及上游 Profile 元数据。历史订阅能够显示剩余流量，说明这条路径很可能适用；实际字段仍以当前有效订阅响应为准。
2. **设备数量**：机场公告证明存在服务端同时在线设备限制，但尚未找到对外公开、稳定、文档化的用户设备查询 API。不能根据节点连接数或本机 VPN 状态伪造“在线设备数”。
3. **面板识别**：旧 URL 的 `/api/v1/client/subscribe?token=...` 路径与多种面板/自定义实现兼容，单靠路径不能识别 Xboard。后续应通过官网页面公开静态资源、登录页前端代码或用户自行提供的非敏感面板截图确认；不要试探用户 token 或绕过登录。
4. **集成策略**：先完成无需机场账号登录的客户端能力（订阅余量、到期、出口 IP、DNS 检测）。只有确认面板和官方 API 后，才考虑设备统计适配。

## 安全要求

- 不把订阅 URL/token、账号密码、Cookie、Authorization header 写入代码、GitHub 仓库、Actions 日志或 bug report。
- 订阅流量和到期信息只从客户端原有订阅拉取流程读取。
- 对外 IP/DNS 检测应明确告知第三方服务会看到查询 IP/域名；不静默上传订阅内容。
- 如果订阅链接曾被公开，应建议用户在机场个人中心重置链接；当前仓库没有保存该链接。
## 2026-12-30 public-site cross-check

The current public site at https://yfen.com.cn/zh_cn lists several plan cards with a quota of five simultaneous online devices. The linked official notification channel also publishes plan-specific concurrent-device caps, with different tiers showing different limits. These are **plan limits**, not a live count of devices currently using an account. The public pages do not document an authenticated endpoint for querying current online devices or registered device slots. Keep the in-app device-count row hidden until a supported API or user-provided non-secret panel documentation is available.
