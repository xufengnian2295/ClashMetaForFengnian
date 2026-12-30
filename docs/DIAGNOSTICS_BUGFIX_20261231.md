# DragonRealm 诊断链路修复记录

日期：2026-12-31

## 修复内容

1. 将 IPv4 / IPv6 出口信息请求切换到 IPinfo 仍维护的 legacy JSON 接口：
   - IPv4: `https://ipinfo.io/json`
   - IPv6: `https://v6.ipinfo.io/json`
   原先把新版专用域名 `v4.api.ipinfo.io` / `v6.api.ipinfo.io` 与旧版 `/json` 路径组合，导致 404。新 API 的路径结构不同；新版 Lite / Lookup 接口还要求 token。当前 App 没有配置 IPinfo token，因此这里选择官方仍维护、支持 tokenless 的 legacy API。

2. 修复 DNS split 结果的完整性校验：
   - 原逻辑只对 `no_leak` 检查 `arrivalComplete`。
   - `split` 即使 `lookups=0` 或 `incomplete=true` 也会直接返回 Split。
   - 现在 Split 也必须满足 `!incomplete`、本地查询回调数完整、权威服务器 lookups 达到预期数量，否则返回 Inconclusive。

3. 增加两个回归测试：
   - 本地 12/12、权威 lookups=0、服务端 verdict=split -> Inconclusive。
   - 本地 12/12、权威 lookups=12、服务端 incomplete=true、verdict=split -> Inconclusive。

## 验证

- 补丁针对上传的 `DragonRealm-source-wip-20261231-023646.zip` 工作树生成。
- 在同一原始快照副本上执行 `patch -p1 --dry-run`：通过。
- `git diff --check`：通过。
- 中英文 strings XML 解析：通过（本次未修改资源）。
- Gradle 单元测试未能运行：Wrapper 下载 Gradle 8.10.2 时，执行环境无法解析 `services.gradle.org`（UnknownHostException）。因此不能宣称 Kotlin 单测或 APK 编译通过。
- 尚未真机验证 IPinfo 请求、DNS 服务器观测及一键加固流程。

## 应用

在与上述 zip 完全一致的工作树上，从项目根目录执行：

```bash
git apply patches/0004-fix-ipinfo-endpoints-and-dns-incomplete-split.patch
```

该补丁是基于该工作树快照的增量修复，不是面向干净上游仓库的独立补丁。
