# DragonRealm 诊断链路修复记录

日期：2026-12-31

## 修复内容

1. 将 IPv4 / IPv6 出口信息请求切换到 IPinfo 仍维护的 legacy API：
   - IPv4: `https://ipinfo.io/json`
   - IPv6: `https://v6.ipinfo.io`
   旧代码把新版专用域名与旧版 `/json` 路径组合，导致 404。IPinfo 官方说明 legacy endpoints 仍可用且支持 tokenless 请求。

2. 修复 DNS split 结果的完整性校验：
   - 原逻辑只对 `no_leak` 检查 `arrivalComplete`。
   - `split` 即使 `lookups=0` 或 `incomplete=true` 也会直接返回 Split。
   - 现在 Split 也必须满足本地查询完成、服务端 `incomplete=false`、权威服务器 lookups 达到预期数量，否则返回 Inconclusive。

3. 修正本地 DNS 查询计数：
   - Android `DnsResolver.Callback.onAnswer` 即使返回非零 RCODE，旧代码也标记为成功。
   - 现在只有 `rcode == 0` 才计为成功，其他 RCODE 会保留错误码，避免把失败响应显示为成功查询。

4. 增加两个 DNS 回归测试：
   - 本地 12/12、权威 lookups=0、服务端 verdict=split -> Inconclusive。
   - 本地 12/12、权威 lookups=12、服务端 incomplete=true、verdict=split -> Inconclusive。

## 验证状态

- 在上传源码快照副本上，使用 `patch -p1 --dry-run` 检查四处改动：通过。
- `git diff --check`：通过。
- Gradle 单元测试未能运行：Wrapper 下载 Gradle 8.10.2 时，执行环境无法解析 `services.gradle.org`（UnknownHostException）。
- 未完成 Kotlin 编译、APK 构建和真机验证。不能将本次修复称为已通过完整验收。

## 应用

在与上传的 `DragonRealm-source-wip-20261231-023646.zip` 完全一致的工作树上，从项目根目录执行：

```bash
patch -p1 < patches/0004-fix-ipinfo-endpoints-and-dns-incomplete-split.patch
```

这是针对该工作树快照的增量修复，不是面向干净上游仓库的独立补丁。
