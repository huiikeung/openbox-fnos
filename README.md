<div align="center">

# Open-Box for fnOS

**Open-Box（sing-box 内核 + Web 面板的一体化透明代理方案）的 fnOS 原生应用版**

基于 [liandu2024/Open-Box](https://github.com/liandu2024/Open-Box) 官方发布包打包，适配 fnOS 应用生命周期（`.fpk`），
订阅、节点组、链式代理、目标分流、DNS、TUN 等全部在面板内完成，浏览器打开即用。

</div>

## ✨ 这是什么

把上游面向 OpenWrt / Debian 的 Open-Box 路由器端打包成 fnOS 原生应用：

- **sing-box 魔改内核**（`1.14.4-openbox-43`，随包，按架构 x64 / arm64；上游 v0.1.392 起内核基线升到 sing-box 1.14.4、命名方案由 `tcpNN` 改为纯序号，以随包实测为准）
- **Node 24 运行时**（glibc 官方构建，随包）
- **完整 GeoSite / GeoIP 数据**（随包，首次启动即用）
- **Web 管理面板**（默认端口 `3036`，首次访问设置管理密码）

内核服务不依赖 systemd：由 `debian/bin/openbox-ctl` 直管 sing-box 进程（含 nftables 表、策略路由、
IP 转发等系统层动作，与上游 Debian 版逐函数一致）；面板由 `openbox-supervise` 监管，作为 fnOS
应用服务的单行命令运行。

## 📦 安装

### 方式一：fnOS 应用中心（推荐）

1. 下载 `dist/fnnas.openbox-<版本>-x64.fpk`（x86_64）或 `-arm64.fpk`（aarch64）
2.  fnOS「应用中心」→「手动安装」→ 选择 fpk
3. 安装向导只需确认面板端口（默认 **3036**）
4. 安装完成后从应用中心打开，或浏览器访问 `http://<NAS IP>:3036`，**首次访问设置面板密码**

### 方式二：命令行（本机验证过）

```bash
appcenter-cli install-fpk /path/to/fnnas.openbox-0.1.335-x64.fpk
appcenter-cli start fnnas.openbox
appcenter-cli status fnnas.openbox
```

> **升级注意**：`appcenter-cli install-fpk` 对**已安装**的应用不会替换文件（只提示
> "is installed"）。升级路径是：`appcenter-cli uninstall fnnas.openbox`（默认保留
> `/vol1/@appdata/fnnas.openbox` 数据）→ 再 `install-fpk` 新包 → `start`。
> 内核停机期间局域网走直连；`core-autostart` 存在时重装后内核自动恢复。

## 🔧 构建

```bash
# 构建两个架构（缺省版本号取 fnpack/manifest）
./scripts/build_fpk.sh

# 指定版本 / 只构建一个架构 / 换上游版本
./scripts/build_fpk.sh 0.1.303 x64
OPENBOX_TAG=v0.1.529 ./scripts/build_fpk.sh 0.1.335
```

构建流程：下载上游发布包（SHA256 校验）→ 用 nodejs.org 官方 glibc Node 替换包内 musl 版
（校验 SHASUMS256.txt）→ 打 fnOS 补丁 → `fnpack build` 产出 `dist/*.fpk`。
第三方资产缓存在 `resources/`（不入库），GitHub 直连不通时自动依次尝试
ghfast.top / gh-proxy.com / gh.llkk.cc 镜像。

## 🗂 目录结构

```
openbox/
├── fnpack/                    # fnOS 打包源
│   ├── manifest               # 应用清单（appname=fnnas.openbox, service_port=3036）
│   ├── cmd/                   # fnOS 生命周期（安装/升级/卸载/启停）
│   │   ├── service-setup      # 单行 SERVICE_COMMAND + 数据目录 symlink 策略
│   │   └── ...
│   ├── config/                # privilege(root) / resource / openbox.sc(端口声明)
│   ├── wizard/install         # 安装向导（仅面板端口）
│   ├── ui/                    # fnOS 桌面入口（iframe → 3036，端口随动）
│   └── app/                   # 覆盖上游的脚本（构建时覆盖进发布包）
│       ├── debian/bin/        # openbox-ctl / openbox-panel-ctl / panel-run / supervise
│       │                      # / openbox-cf-tunnel.mjs（Cloudflare 隧道助手，API :3999）
│       ├── openwrt/bin/open-box   # CLI（ROOT 可重定位）
│       └── update.sh / uninstall.sh  # 占位 stub
├── scripts/build_fpk.sh       # 构建脚本
├── resources/                 # 第三方资产缓存（不入库）
└── dist/                      # 构建产物（不入库）
```

安装后的布局：

| 路径 | 内容 |
|---|---|
| `/var/apps/fnnas.openbox/target/` | 应用目录（bin/node/panel/debian/openwrt/meta.json，fpk 升级时整体替换） |
| `/vol1/@appdata/fnnas.openbox/data/` | 面板 sqlite（密码/订阅/设置）、规则集、panel-port、内核 PID、日志 |
| `/vol1/@appdata/fnnas.openbox/etc/` | 生成的 sing-box `config.json`、entry-bypass.nft、证书 |
| `/vol1/@appdata/fnnas.openbox/geodata/` | GeoIP/GeoSite .srs（随 fpk 更新） |

`target/data`、`target/etc`、`target/panel/server/resources/geodata` 是指向 appdata 的
symlink——**升级 fpk 不会动你的订阅、规则和面板密码**。

## 🖥 使用

| 功能 | 位置 |
|---|---|
| 面板 | `http://<NAS IP>:3036`（fnOS 桌面图标同址） |
| 首次使用 | 打开面板 → 设置管理密码 → 「订阅管理」导入订阅 |
| 启动内核 | 面板内「启动」（会完整部署：规则集 → 校验 → 落盘 → DNS 接管 → 防火墙 → 启动 → 验证） |
| 开机自启 | 面板内内核卡片「自启」开关（= 上游 systemd enable 语义） |
| SSH 命令行 | `/var/apps/fnnas.openbox/target/openwrt/bin/open-box`（`password` / `port` / `check` / `restart`） |

面板会用到的固定端口：`3036`（面板）、`9095`（内核 Clash API，本机）、`7853`（内核 DNS）、
`7854`（DNS 重写，本机）、`7891`（回环入站）、`53`（DNS 劫持模式，需系统无其他 DNS 服务）。

## ⚠️ 与上游的差异 / 已知限制

0. **已移除概览页顶部推广横幅**（安格超市 / SUPERDOOR / OPENDOOR）：构建时往
   `index.html` 注入一段运行时脚本——**不碰 minified bundle**。脚本在 DOM 里
   出现指向 angeworld/superdoor/opendoor 的链接时，把其最近一级 `.ctrls-bar`
   容器（推广栏；其他工具栏不含这些链接）整体移除，MutationObserver 覆盖异步
   渲染/路由切换。选这个方案因为：① 面板对 `index.html` 下发 `no-store`（永远
   最新），无论浏览器手里是哪份 immutable chunk 缓存都生效；② 不依赖上游
   bundle 的 minified 锚点；③ 曾按组件改写 chunk，`node --check` 的 CJS 模式
   抓不到 ESM strict 模式语法错误，导致 chunk 解析失败、整页白屏（v0.1.305 的
   教训），注入脚本本身按 ESM 模式做语法校验。
1. **图标圆角为构建时烘焙**：以上游面板 PWA 图标为源加 squircle 圆角（r≈22.4%，
   4x 超采样抗锯齿），生成 ICON.PNG / ICON_256.PNG 与 ui/images 各尺寸。fnOS
   不做服务端圆角遮罩，直传方图会在应用中心里显得是直角。
2. **侧栏 logo 与菜单图标左缘对齐**：daisyUI 菜单项有 12px 内边距，菜单图标比
   sidebar 左缘缩进 12px，而 logo 顶在左缘——注入 `img.app-logo{margin-left:
   .75rem}` 把 logo 左边缘拉到与下方菜单图标对齐（实测 delta=0；折叠时 logo 不
   渲染，无副作用）。logo 图片本身保持上游原样。
3. **fnOS 同源网关（应用中心打开方式）**：ui/config 声明 `gatewaySocket:
   openbox.sock` + `gatewayPrefix: /app/fnnas.openbox`，fnOS 把
   `https://<nas>/app/fnnas.openbox/` 转发到应用目录下的 Unix socket，由
   `debian/bin/openbox-gateway.mjs`（Node 代理，HTTP+WebSocket、剥前缀）转到
   本地面板。没有它，HTTPS 的 fnOS 页面嵌 `http://<ip>:3036` 会被浏览器判为
   混合内容拦截，应用中心打开后白屏。为此 SPA 的 API 路径已改为相对
   （`/api/...` → `api/...`，构建时统一替换）：直接访问 `http://<ip>:3036/`
   与网关访问两种方式都通（路由扁平，相对解析安全）。已知限制：面板的
   WebSocket 通道硬编码 `ws://127.0.0.1:9095`（内核 Clash API），经网关或
   远程访问时日志/流量实时通道不可用（直连本机浏览器不受影响）。
4. **面板内升级已禁用**：上游 `update.sh` 面向 `/opt/open-box` + systemd，与 fnOS 应用目录
   不兼容。升级请走 fnOS 应用中心（数据目录保留）；GeoSite/GeoIP 也随 fpk 更新。
   面板「检查更新」仍可查版本（走镜像），点击升级会提示走应用中心。
5. **卸载走 fnOS 应用中心**：`uninstall.sh` 为占位；卸载时可选保留 appdata（订阅/规则/密码）。
6. **与其他代理应用互斥**：面板内置冲突检测（已增加 fnSoar/Mihomo 识别）。本机若跑着
   fnsoar 等其他代理内核，Open-Box 会拒绝启动内核——需先在那边停掉。两个代理同时运行会
   互抢防火墙/DNS/路由。
7. **端口**：`53` 被其他 DNS 服务占用时，DNS 劫持模式不可用（面板「后端设置」可换模式）。
8. **「模拟 LAN 终端」（真实路由调试）** 依赖 veth/ip netns，fnOS 默认内核可用；不可用时
   面板会自动退回内核诊断。
9. **分发合规**：上游仓库只开源了安装/升级/卸载脚本，**面板与 sing-box 内核是 Release 里的
   闭源资产**（许可证随安装包提供）。本仓库的 fnOS 打包代码可自由使用；**再分发打完的 fpk
   或上架应用中心前，请先获得上游作者同意**。
10. **侧栏菜单项之间增加间距**（v0.1.315 起，本地改动）：上游侧栏菜单项是 36px 高、
    全圆角（radius 19.5px）的 pill，项与项 0 间距紧贴，观感拥挤。构建时注入
    `.sidebar .menu>li+li{margin-top:.5rem}`（与面板其他卡片/分区的 gap-2 一致）
    使各项分离；折叠态（w-13 纯图标）同样生效。作用域限定 `.sidebar` 内的 `.menu`，
    设置页等页面内的其他菜单（如横向 settings-menu）不受影响。
11. **Cloudflare 隧道**（v0.1.317 起，本地新增）：「设置 → 后端设置」页里「导出与导入」模块上方有
     一张 Cloudflare 隧道卡片，两种模式：**快捷隧道**（无需账户，随机
     trycloudflare.com 地址，重启即变）和**命名隧道**（CF 账户+域名，dashboard
     建隧道拿 Token，地址固定，适合订阅分享）。组成：随包 `bin/cloudflared`
     （2026.10.0，按架构，SHA256 校验）+ `debian/bin/openbox-cf-tunnel.mjs`
     （常驻助手，随 supervise 启停，API 监听 `0.0.0.0:3999`）+ index.html 注入的
     卡片 UI。卡片经**同源相对路径** `api/fnoscf/*` 调助手，转发分两层：
     ① **前置代理**（v0.1.319 起，主力）：面板进程只听内网端口 `3037`，
     `openbox-front.mjs` 守对外端口（`panel-port`），`/api/fnoscf/*` 重写成
     `/api/*` 转助手、其余转面板——覆盖局域网 IP、fnOS 应用中心(:5667)、
     fnos.net 域名三条路径（实测后两者的 `/api/*` 请求直达面板服务端口、
     不过网关 socket，纯网关方案覆盖不到，这是 v0.1.319 修复「连不上隧道助手」
     的原因）；② 网关层：`openbox-gateway.mjs` 也保留 fnoscf 分流并直连内网
     面板，应用中心路径不依赖前置代理存活。卡片在旧版面板（无这些路由）时
     自动退回直连助手（同 HTTP 无混合内容问题）。
     **用途仅限面板远程访问与订阅分享**（订阅分享的「Domain or IP」填隧道地址
     即可外网同步）——Cloudflare 隧道只代理 HTTP(S)，Shadowsocks 端口不过
     Cloudflare，手机代理仍需局域网直连或路由器端口转发。其他：本机到 CF 边缘
     QUIC(UDP 7844) 不通时已固定 `--protocol http2`；快捷隧道地址生成后最多约
     30 秒边缘注册生效；命名隧道 Token 存 appdata（与 SS 密码同信任级别）；
     停应用会连带停隧道。

12. **上游 v0.1.326 硬化版的结构变化与补丁调整**：这版起 `panel/server` 打成
     minified ESM bundle + `hardening-manifest.json`（Go 核心 `native/openbox-core`
     `校验 index.mjs / cli/deploy.mjs / system/* 等入口完整性），`api/` 与
     `system/conflicts.mjs` 等单文件全部消失。由此：① fnSoar 冲突检测补丁跳过
     （冲突检测逻辑本身仍在 bundle 内，仅失去 fnSoar 专条）；② 订阅分享 host
     自动清洗补丁跳过（请用卡片「复制主机名」按钮获取不带协议的主机名）；
     ③ Cloudflare 隧道 API 转发改走本机网关（见上条）。`open-box` CLI 这版起
     原生支持可重定位 ROOT，我们的重定位补丁自动跳过；`openbox-ctl` 补了
     `running` 动作（新版部署流程的内核在跑检查会调它）。

## 🛠 故障排查

```bash
# 应用状态 / 启停
appcenter-cli status fnnas.openbox
appcenter-cli start|stop fnnas.openbox

# 日志
tail -f /vol1/@appdata/fnnas.openbox/data/supervise.log   # 监管器 + 面板 stdout
tail -f /vol1/@appdata/fnnas.openbox/data/kernel.log      # sing-box 内核日志
cat   /vol1/@appdata/fnnas.openbox/openbox.log            # fnOS 安装/服务日志

# 内核紧急停止（恢复直连）：停掉内核服务即可，post-stop 会清理 nft 表/策略路由/转发
/var/apps/fnnas.openbox/target/debian/bin/openbox-ctl stop
```

## ✅ 真机验证记录（fnOS x86_64 / Debian 12）

- [x] 升级至上游 v0.1.529（fpk 0.1.334→0.1.335，`OPENBOX_TAG=v0.1.529`）：uninstall 保留数据 + 重装
      后数据原样保留（app_storage 125 行，+2 行为新版配置；旧密码可直接登录）；meta.json=v0.1.529、
      **sing-box 1.14.11-openbox-78 + Mihomo v1.19.36-openbox.37**（装机实测确认，双内核大版本
      升级）、panelRuntime=go-static、releaseVerifier=ed25519-v1、Geo 快照 3140c6bc（2026-12-30，
      2064 GeoSite / 261 GeoIP）。上游变更（519–529，v0.1.519 release 已被上游删除；源码 10 个
      scripts/docs 提交、资产为主）：修复故障转移手动页签切换（#1115、#1121）、WireGuard 分享
      链接解析与非本机私网 CIDR 分流（#1116）、旁路由 UDP/ICMP 重定向；修复面板高 CPU 与磁盘
      写放大（多 WAN Netlink 死循环、延迟历史异步防抖、SQLite 页缓存 8MiB+WAL、WS 广播复用）
      与 DNS 缓存残留；选节点稳定性与低内存优化；统一圆角；ChatGPT 解锁检测修复；停用订阅隐藏；
      「改分流」连通性测试；**v0.1.527 起启用官方 Ed25519 发布签名校验**（`releaseVerifier=ed25519-v1`，
      面向上游更新脚本，fnOS 走应用中心整包安装不受影响）、新增「实测浏览器 (AnGe-Chrome)」工作台、
      密码框真实位数密文显示；v0.1.529 移动端检测浮窗/协议胶囊等。**fnOS 测试适配要点**：
      ①`openbox-panel password` 不再显示旧密码（v0.1.527 起安全加固）——`open-box password` 输出
      提示文本，面板 API 登录无法再用脚本取密码；②面板 API 新增同源 CSRF 校验（无 Origin 头
      登录返回 403 INVALID_REQUEST「跨源请求已被拒绝」）；③触发部署改用 Go 面板 CLI
      `openbox-panel deploy sing-box`（须带真实 ROOT：`OPENBOX_ROOT=/vol1/@appcenter/fnnas.openbox`，
      经 `/var/apps/fnnas.openbox/target` 符号链接路径调用会被新版「第三方 sing-box 冲突检测」把
      本包内核误判为第三方并拒绝启动）。实测：`openbox-panel deploy sing-box` ok:true 12.9s；SS
      局域网代理 https 204/http 200；fnoscf API 经前置代理 200；ctl running、TUN up、autostart 在位；
      数据原样保留（未签名包延续，安装无碍）
- [x] 升级至上游 v0.1.518（fpk 0.1.333→0.1.334，`OPENBOX_TAG=v0.1.518`）：uninstall 保留数据 + 重装
      后数据原样保留（app_storage 123 行，旧密码可直接登录；+2 行为新版多 WAN/API 密钥配置）；
      meta.json=v0.1.518、**sing-box 1.14.4-openbox-71 + Mihomo v1.19.34-openbox.31**（装机实测
      确认）、panelRuntime=go-static、Geo 快照 d1d2d9e3（2026-12-17，2039 GeoSite / 261 GeoIP）。
      上游变更（510–518，源码 11 个 scripts/docs 提交、资产为主）：新建/编辑订阅弹窗实时进度展示与
      过期预览自动取消；多地址订阅容错（部分失败保留可用节点）；修复关闭 IPv6 时节点域名不可达
      （prefer_ipv4 回退）；TLS server_name 尾部 :端口 自动清洗（SNI 校验失败修复）；部署/跨内核
      切换后自动刷新 DNS 缓存；**多 WAN 出口管理**（候选出口/自动故障切换/策略路由归属隔离）；
      订阅刷新串行化与多 WAN 测速排队；目标分流解锁能力匹配（Fail-Closed）；修复 514 目标分流页面
      空白（#1107、#1110）与双内核 nftables userdata 崩溃隐患；热应用/节点选择/原子回滚可靠性加固
      （杜绝 Fail-Open）；**全新「API 密钥与权限组」管理**（16 模块细粒度权限矩阵、审计日志、SSRF
      强化与敏感接口隔离）；策略穿透默认收起；**放宽内网/局域网地址访问限制**（订阅拉取/内容过滤/
      测速/URL 诊断不再拦截私有 IP——局域网自建订阅可直接接入）。实测：面板 API 部署 ok:true；
      fnoscf API 经前置代理 200；SS 局域网代理 https 204/http 200；ctl running、TUN up、autostart
      在位；数据原样保留（未签名包延续，安装无碍）。排障记录：首次构建因 Harness 重启中断留下半截
      下载缓存（11MB vs 60MB+），SHA256 校验失败拦截——删缓存重下后通过（校验机制起到应有作用）
- [x] 升级至上游 v0.1.509（fpk 0.1.332→0.1.333，`OPENBOX_TAG=v0.1.509`）：uninstall 保留数据 + 重装
      后数据原样保留（app_storage 121 行，旧密码可直接登录）；meta.json=v0.1.509、**sing-box
      1.14.4-openbox-67 + Mihomo v1.19.34-openbox.28**（装机实测确认）、panelRuntime=go-static、
      Geo 快照 1b667388（2030 GeoSite / 260 GeoIP）。上游变更（仅 508/509 两版，源码 1 个 scripts
      提交、资产为主）：**大幅降低高 CPU 占用与 GC 抖动**——修复 DNS 过滤+dnsmasq 查询日志长期
      运行的内存切片累积泄漏与日志转发高频子进程；config.meta.json/进程检测/网卡中断分流/nut-bridge/
      看门狗/服务状态接口补齐缓存与负缓存；放宽各内存档位面板与双内核 GOMEMLIMIT/GOGC 阈值；前端
      拆分高频实时流、后台标签页自动暂停 WebSocket 与图表重绘、日志流按需建立。内核：sing-box 优化
      自动优选/业务优选建连扫描与锁竞争、修复负载均衡 UDP 失败标记未过期导致的高频 5 秒探测、DNS
      规则读锁并发与直连应答放行缓存优化；mihomo 恢复策略组 TCP 零拷贝路径、消除逐包堆分配、DNS
      过滤无锁读取、终端 MAC 无锁快照。v0.1.508：图标库新增 Iconify（iconify 页签，英文关键词/
      prefix:name 检索、SVG 下载复用、引用置灰防删、批量预热/429 限流冷却/LRU 缓存）；订阅新增
      「官网直连」独立开关（双内核实时生效）；节点组预览小点点击直接展开。实测：面板 API 部署
      ok:true；fnoscf API 经前置代理 200；SS 局域网代理 https 204/http 200；ctl running、TUN up、
      autostart 在位；数据原样保留。fpk 为未签名包（fnpack 1.3.3 无证书环境自动回退，与历届一致，
      本机安装与对外分发实测均无碍）
- [x] 升级至上游 v0.1.507（fpk 0.1.331→0.1.332，`OPENBOX_TAG=v0.1.507`）：uninstall 保留数据 + 重装
      后数据原样保留（app_storage 121 行，旧密码可直接登录）；meta.json=v0.1.507、**sing-box
      1.14.4-openbox-66 + Mihomo v1.19.34-openbox.27**（装机实测确认）、Geo 2026-11-30（快照
      92c963c4）。上游 v0.1.488–497 发布说明已被清理（源码期间几乎无变化，为资产迭代）。
      上游主要变更（498–507）：节点评分与业务优选持久化落盘 SQLite（重启保留、自动合并增量）；
      节点浮层新增「解锁」检测页签（6 项流媒体 + 6 项 AI 及区域，506/507）；订阅「登录」模式兼容
      Bearer 令牌（#504）与 nut-bridge 协议桥接托管（506）；默认内容过滤更新为 YouTube/今日头条/
      知乎三份离线快照（503）；修复负载均衡多活业务优选与冷启动防劫持（#1018）、「测速跟不上」
      误报（500）、直连节点误判超时（505）；手动策略组测速只测当前选中节点（505）；自定义 FakeIP
      之后多项交互与表格优化。**签名事件**：fnpack 升级 1.3.3 后强制开发者签名，本机证书存储被清
      空（cert status missing，系统无留档）——build_fpk.sh 新增 FPK_NOSIGN=1 回退（自动检测证书缺
      失时 nosign 并警告）；本批 fpk 为未签名包（仅本机调试用，对外分发待证书补签）。实测：面板
      API 部署 ok:true；fnoscf API 经前置代理 200；SS 局域网代理 https 204/http 200；ctl running、
      TUN up、autostart 在位；数据原样保留
- [x] 升级至上游 v0.1.487（fpk 0.1.330→0.1.331，`OPENBOX_TAG=v0.1.487`，**纯 Go 面板时代**）：
      uninstall 保留数据 + 重装后数据原样保留（app_storage 118 行，旧密码可直接登录）；meta.json=v0.1.487
      （panelRuntime=go-static）、**sing-box 1.14.4-openbox-60 + Mihomo v1.19.34-openbox.22**（装机实测
      确认）、Geo 2026-11-25（快照 324ef6b9）。**上游 v0.1.463/464 起面板改纯 Go**（bin/openbox-panel
      静态二进制，最低 256MB 内存/存储，发布包不再带 node/ 与 panel/server；v0.1.446–477 发布说明已被
      上游清理，变更脉络据 git 提交与现存 release 485–487 重建）。fnOS 适配：面板换 Go 二进制启动
      （openbox-panel-run 重写，PORT/HOST/ZASHBOARD_DB_PATH 环境变量与 Node 版一致，内网 3037 不变）；
      随包保留 helper 专用 Node 24.18.0 供前置代理/网关/Cloudflare 隧道助手运行；面板密码读取改走
      Go 面板子命令（`openbox-panel password`，open-box CLI 上游已自带双兼容）；service-setup 停止
      逻辑加 pkill openbox-panel/mihomo。上游主要变更（478–487）：指定域名 DNS（精确/后缀指定独立
      直连上游 UDP/TCP/DoT/DoH，绕过 FakeIP #907）；登录模式定期更新加密保存凭据、自动登录刷新
      订阅链接/流量/倍率并热更新内核，失败两级降级（484）；订阅自动同步节点专用 DNS；Debian 平台
      新增「监听 DNS 53 端口」开关（#999，485）；启动预检第三方代理进程与 7891/7853/9095 端口占用
      （#1002，486）；修复 Mihomo 分流归属识别与残留 inet mihomo 表清理（#996，487）；mihomo 新增
      snell/mieru 协议（#967）；域名过滤名单按内存动态校验（#969）、Go RE2 不兼容正则修复；
      自定义 FakeIP 网段；GOMEMLIMIT 自适应；订阅 UA 序列升级（#988）。实测：面板 API 部署 ok:true
      19.0s（Go 面板时代较 Node 时代 11s 略慢）；fnoscf API 经前置代理 200；SS 局域网代理 https 204/
      http 200；ctl running、TUN up；数据原样保留
- [x] 升级至上游 v0.1.445（fpk 0.1.329→0.1.330，`OPENBOX_TAG=v0.1.445`，**双内核时代首个版本**）：
      uninstall 保留数据 + 重装后数据原样保留（app_storage 115 行，旧密码可直接登录）；meta.json=v0.1.445
      （新增 mihomoVersion 字段）、**sing-box 1.14.4-openbox-55（45→55）+ Mihomo v1.19.34-openbox.10
      双内核随包**（装机各自 `sing-box version`/`mihomo -v` 实测确认）、Node 24.18.0、Geo 2026-11-15。
      上游 v0.1.423–445 期间源码几乎无变化（git 标签核对：423–431 与 413 同提交、436→445 零提交，
      均为同源重发布）——变更几乎全部在发布资产：双内核（面板可切换 Sing-Box / Mihomo，热切换出站
      无需重启内核）+ sing-box 内核资产持续迭代至 openbox-55；面板功能：连接/日志表格细横线与分组
      展开、日志分组标题就地重命名/改目标分流、切换内核弹窗逐项检查、侧栏资源卡显示当前内核、
      修复 Clash 订阅 VMess HTTP 节点丢 Host/请求方法（#快蹦测速失败）、修复关闭 IPv6 时 Mihomo
      直连/代理切换失败致 TUN 不可用、流式转发降低内存峰值、前端资源预压缩 .gz（v0.1.442）。
      **构建脚本适配**：前端大 chunk 变为 .js.gz 预压缩（服务端按 Accept-Encoding 提供、无 hash 校验），
      API 路径相对化补丁改为 gunzip→替换→重压缩，语法校验覆盖 js.gz；payload 检查加 bin/mihomo。
      **auto_redirect 复测**：内核 openbox-55 在 fnOS 6.18.18 上仍不兼容 nftables（FATAL 与 openbox-45
      相同），已退回纯 tun 兼容模式。实测：面板 API 完整部署 ok:true（compat）；SS 局域网代理
      https 204 / http 200；`openbox-ctl status` running、TUN up、autostart 在位；数据原样保留
- [x] 升级至上游 v0.1.422（fpk 0.1.328→0.1.329，`OPENBOX_TAG=v0.1.422`）+ **修复内核停机故障**：
      uninstall 保留数据 + 重装后数据原样保留（app_storage 115 行，旧密码可直接登录）；meta.json=v0.1.422、
      sing-box **1.14.4-openbox-45**（openbox-43→45，装机实测确认）、Node 24.18.0、Geo 2026-11-08。
      **故障与修复**：11-06 起（fnOS 系统内核更新至 6.18.18.c1186-trim 后）内核启动即退——auto_redirect
      的 nftables 初始化 FATAL（`flush nftables: conn.Receive: netlink receive: no such file or directory` +
      `nfqueue register: invalid argument`），面板部署失败并移除 core-autostart；升级内核 openbox-43→45、
      手动 `modprobe nfnetlink_queue` 均不能解决（新内核 6.18 的 nftables 行为与 sing-box auto-redirect
      不兼容）。修复：面板 API PUT `/api/openbox/profile` 将 `tun.autoRedirect` 置 false（纯 tun 兼容
      模式），部署 ok:true 9.5s，内核恢复 running、TUN up、全端口就绪、SS 局域网代理 https 204/http 200/
      ip.sb 200（compat 模式下直连应答放行关闭、入口直连 IP 旁路改走系统路由表，属上游文档预期行为）。
      上游变更（v0.1.401–412 经 git 标签核对为同源重发布，源码无变化；代码变更自 v0.1.413 起）：修复节点
      较多时面板因节点质量初始化启动超时（#827、#809）、隐藏不可用节点误隐藏可用代理组（#823、#835、
      #838）、负载均衡无当前出口时代理 DNS 误走直连（#840）、时钟回拨覆盖测速结果（#766）；连接页按
      终端/目标汇总、组内分组、终端重命名、目标分流、JSON 视图、展开固定一级顺序；节点信息新增
      「直连／中转」标签与入出口 IPv4 国旗地区；**DNS 上游支持 DoT**（直连/代理/备用，#793，订阅节点
      域名解析同样支持）；带宽择优与节点质量评分综合延时/带宽/抖动、移除负载均衡 64 节点上限
- [x] 升级至上游 v0.1.400（fpk 0.1.327→0.1.328，`OPENBOX_TAG=v0.1.400`）：uninstall 保留数据 +
      重装后数据原样保留（app_storage 115 行、订阅/节点/组/规则/面板密码/端口原样保留，旧密码可直接
      登录；较此前多 4 行为新版节点质量/带宽检测配置）；meta.json=v0.1.400、sing-box
      1.14.4-openbox-43（与 v0.1.392 持平未变，装机 `sing-box version` 实测确认）、Node 24.18.0、
      Geo 2026-11-04。上游变更（v0.1.393–v0.1.400，发布说明完整）：修复内核/面板重启及无关配置变化
      后带宽检测历史无法复用、关闭定期检测后保留有效结果；节点详情新增延时/带宽重测及信息刷新操作，
      节点信息与风险评估永久保留成功结果优先读缓存；统一面板卡片/弹窗/侧栏/导航/页签/工具栏 12px
      间距，对齐概览与代理页顶栏高度，修复窄屏连接工具栏溢出；统一浅色主题按钮/胶囊/顶栏配色，优化
      概览布局与首次渲染；直连 DNS、代理 DNS 新增 DoH，支持选择上游或手动指定 UDP/TCP 解析器；
      优化登录模式 API 自动识别（手动/定期刷新重新获取 API 与订阅链接、跟进站点接口配置），密码输入框
      增加显示/隐藏按钮，更新新订阅特征与过滤关键词默认值；统一延时数字/圆点/图表配色（橙黄色系）；
      v0.1.400 修复部分机场登录识别及订阅刷新兼容性、修复故障节点较多时已到期正常节点长期无法执行
      带宽定期检测。实测：面板 API 触发完整部署 ok:true 11.0s；SS 局域网代理（sing-box 客户端实测
      16663）https 204、http 200；`openbox-ctl status` running rc=0；面板 3036 200、TUN/nft 表/
      9 端口全部就绪
- [x] 升级至上游 v0.1.392（fpk 0.1.326→0.1.327，`OPENBOX_TAG=v0.1.392`）：uninstall 保留数据 +
      重装后数据原样保留（app_storage 111 行、订阅/节点/组/规则/面板密码/端口原样保留，旧密码可直接
      登录；较此前多 3 行为新版带宽检测/节点质量配置）；meta.json=v0.1.392、**sing-box
      1.14.4-openbox-43（内核基线 1.14.1→1.14.4 大版本升级，命名方案 tcpNN→纯序号，发布说明完全未提，
      装机后 `sing-box version` 实测确认）**、Node 24.18.0、Geo 2026-11-03。上游变更
      （v0.1.371 之后 21 个版本；v0.1.372–381 经 git 标签核对与 v0.1.371 同提交、为同源重发布）：
      修复一批 DNS/订阅下载/网络监听/Docker 转发问题（#715、#658、#640、#714、#359、#478、#366、
      #549、#605、#513、#649、#337、#731、#383、#613、#698、#639、#769 部分）；新增负载均衡分组
      （按连接分配节点、已有连接保持原出口）、带宽择优（按组启用）与概览节点质量（可用率/延时/带宽/
      风险，缓存 24h）；后台检测超时统一 5s、负载均衡默认间隔 120s；HY2/TUIC 带宽检测误报修复、
      节点专用 DNS 支持 DoH/UDP/TCP。实测：面板 API 触发完整部署 ok:true 11.0s；nativeBypass
      （geoip-cn/geoip-private）启用；SS 局域网代理（sing-box 客户端实测 16663）https 204、http 200；
      `openbox-ctl status` running rc=0；面板 3036 200、Clash API/DNS/TUN/nft 表全部就绪
- [x] 升级至上游 v0.1.371（fpk 0.1.325→0.1.326，`OPENBOX_TAG=v0.1.371`）：uninstall 保留数据 +
      重装后数据原样保留（app_storage 108 行、订阅/节点/组/规则/面板密码/端口原样保留，旧密码可直接
      登录；较此前多 1 行为新版面板设置迁移）；meta.json=v0.1.371、sing-box 1.14.1-openbox-tcp31
      （与 v0.1.364 持平未变，装机后 `sing-box version` 实测确认）、Node 24.18.0、Geo 2026-10-28。
      上游变更（v0.1.364 之后 7 个版本）：连接/日志/运行规则合并为「连接」页签切换并记住页签；移动端
      文字页签、连接状态移至右上角；修复订阅分享 Clash 格式 Trojan 等协议 SNI 丢失（#743）；修复手机端
      面板设置（圆角等）后台重启后丢失并统一保存恢复全部设置（#611）；深色主题统一深蓝配色；代理组分列
      拆分 PC（三列）/移动端（两列）独立设置；修复手机端设置页顶部被菜单遮挡；加强本机 DNS 上游防循环
      保护（#736）、修复旧版 Lua LuCI 入口面板启动问题；测速区分解析失败/资源不足/普通超时减少误判；
      客户端托盘图标黑白/彩色。实测：面板 API 触发完整部署（`POST /api/openbox/deploy`）ok:true 10.6s；
      nativeBypass（geoip-cn/geoip-private 直连 IP 入口旁路）启用；SS 局域网代理（sing-box 客户端实测
      16663）https 204、http 200；`openbox-ctl status`/`running` 均 running rc=0（本次会话沙箱策略为
      danger-full-access、无 PID namespace 隔离，ctl 可直接验证宿主内核）；面板 3036 200、Clash API
      9095/DNS/TUN/nft 表全部就绪、数据原样保留
- [x] 升级至上游 v0.1.364（fpk 0.1.324→0.1.325，`OPENBOX_TAG=v0.1.364`）：uninstall 保留数据 +
      重装后数据原样保留（app_storage 107 行、订阅/节点/组/规则/面板密码/端口原样保留，旧密码可直接
      登录）；meta.json=v0.1.364、**sing-box 1.14.1-openbox-tcp31（tcp28→tcp31，发布说明未提及内核
      变动，装机后 `sing-box version` 实测确认）**、Node 24.18.0、Geo 2026-10-25。上游变更
      （v0.1.341 之后 23 个版本，v0.1.342–v0.1.354 发布说明已被上游清理、据提交记录）：终端 IPv6
      修复、FakeIP 独立升级下载、客户端配对码、升级下载修复；v0.1.355 起：修复节点分流同步后仍用
      默认测速网站、编辑订阅保存旧入口问题、订阅「登录」页（Xboard/V2Board）、共享网络指定出口
      （#615）、动态组订阅范围（#377）、前置自定义分流按出口页签管理、DNS 泛域名重写保留子域名
      前缀、代理策略页卡顿优化（#721、#722）、TUIC/Hysteria2 证书指纹与 WireGuard 预共享密钥/MTU
      修复、iOS VPN 路由查询修复、移动端底部导航悬浮胶囊等。实测：面板 API 触发完整部署
      （`POST /api/openbox/deploy`）ok:true 11.1s；nativeBypass（geoip-cn/geoip-private 直连 IP
      入口旁路）启用，入口模式 blacklist（分流兜底「其他-自动」走代理，未命中目标进内核，符合预期）；
      SS 局域网代理（sing-box 客户端实测 16663）https 204、http 200；内核凭 core-autostart 恢复后
      Clash API 9095/DNS 7853/7854/入站 7891/TUN/nft 表全部就绪；面板 3036 200、数据原样保留。
      注意：agent 沙箱为 PID namespace，`openbox-ctl status/running` 对宿主内核误报 inactive，以上
      内核状态以部署流程「确认在跑」+ 端口/TUN/nft 证据为准
- [x] 升级至上游 v0.1.341（fpk 0.1.323→0.1.324，`OPENBOX_TAG=v0.1.341`）：uninstall 保留数据 +
      重装后数据原样保留（app_storage 107 行、订阅/节点/组/规则/面板密码/端口原样保留，旧密码可直接
      登录）；meta.json=v0.1.341、sing-box 1.14.1-openbox-tcp28（tcp25→tcp28，与发布说明一致，装机后
      `sing-box version` 实测确认）、Node 24.18.0、Geo 2026-10-19（1919 份 GeoSite、260 份 GeoIP）。
      上游变更（v0.1.335–v0.1.341）：故障转移统一为组右上角测速入口、修复超时/拒连后仍显示旧成功延迟、
      内存显示改用 RSS、修复 WireGuard/TCP 空闲连接缓冲内存占用、移动 PWA 卡片统一 16px、修复 IPv6
      优先解析无出口时的订阅/规则下载超时、修复 OpenWrt ip-full 模拟 LAN 终端与手机端冲突提示两列、
      修复「直连不进内核」终端分流一台设备走代理导致其它设备直连域名也全部进内核；v0.1.341 新增直连
      IP 段（站点集/前置自定义分流 ipCidr、直连 geoip 集合）入口旁路。实测：面板 API 触发完整部署
      （`POST /api/openbox/deploy`）ok:true 12.6s（规则集 0.5 · 校验 0.2 · DNS 接管 0.2 · 重启 2.2 ·
      确认在跑 3.0）；入口旁路元数据确认 geoip-cn 10208 段走 nft 入口旁路（auto_redirect，entry-bypass.nft
      重生成）；内核凭 core-autostart 恢复后 Clash API 9095/DNS 7853/7854/入站 7891/TUN 全部就绪；
      SS 局域网代理（sing-box 客户端实测 16663）https 204、http 200；面板 3036 200、经前置代理正常。
      注意：agent 沙箱为 PID namespace，`openbox-ctl status/running` 对宿主内核误报 inactive，以上内核
      状态以部署流程「确认在跑」+ 端口/TUN/nft 证据为准
- [x] `appcenter-cli install-fpk` 安装 → postinst 建好 data/etc/geodata symlink 与 panel-port
- [x] 应用 start → 面板 `http://<NAS>:3036` HTTP 200，首次访问进入密码设置流程
- [x] `openbox-panel-ctl status` → running；`openbox-ctl status` → inactive(rc=3)
- [x] 面板进程被杀后监管器 3 秒内自愈；`appcenter-cli stop` → SIGTERM 优雅退出、端口释放
- [x] 升级路径（uninstall 保留数据 + 重装，v0.1.303→v0.1.305）：sqlite/订阅/面板密码/端口原样保留，
      内核凭 `core-autostart` 自动恢复，target 下 symlink 自动重建
- [x] 推广横幅移除（v0.1.306 index.html 注入）：无头 Chromium 走完「设密码→登录→
      概览」全流程，DOM 中推广锚点 0 条、无 JS 错误、截图确认无横幅且页面完整渲染
- [x] 图标圆角：ICON.PNG/ICON_256.PNG/ui 各尺寸四角透明、r≈19%，已装机验证
- [x] 侧栏 logo 对齐（v0.1.308）：无头 Chromium 实测 logo 左缘与菜单图标左缘
      delta=0，完整 logo 保留，折叠按钮在位
- [x] 同源网关（v0.1.309）：本地搭 TCP→socket 桥模拟 fnOS 网关路径，无头
      Chromium 走「网关路径打开→设密码→概览」全流程：500ms 渲染、15 次 API
      调用经网关 200、推广 0 条；直连路径回归通过（22 次 API 调用正常）
- [x] `open-box port` / `open-box password` / `open-box check`（可经镜像查到上游最新版）
- [x] `openbox-ctl pre-start` 在无配置时干净拒绝（不动系统网络）
- [x] sing-box 内核二进制本机可执行（`version` 正常）；glibc Node 24.18.0 跑通面板
- [x] 内核完整启动：用户已在面板导入订阅并启动内核（TUN/分流正常工作，冲突守护生效）
- [x] 升级至上游 v0.1.307（fpk 0.1.312→0.1.313，`OPENBOX_TAG=v0.1.307`）：uninstall 保留数据 +
      重装后 app_storage（订阅/设置/密码）101 行、rulesets、panel-port 原样保留；内核凭
      `core-autostart` 自动恢复；面板 3036 HTTP 200、meta.json=v0.1.307、内核仍为
      sing-box 1.14.1-openbox-tcp21（上游发布说明：只更面板，内核与规则库不变）
- [x] 升级至上游 v0.1.317（fpk 0.1.313→0.1.314，`OPENBOX_TAG=v0.1.317`）：uninstall 保留数据 +
      重装后 app_storage 106 行、rulesets、panel-port 原样保留；内核凭 `core-autostart`
      自动恢复；面板 3036 HTTP 200、meta.json=v0.1.317。注意：上游发布说明写「内核不变」，
      但发布资产 kernel 包实际已升至 sing-box 1.14.1-openbox-tcp22（装机验证 tcp21→tcp22），
      changelog 按实际资产改写
- [x] 侧栏菜单项间距（fpk v0.1.314→v0.1.315，fnOS 本地改动）：上游侧栏菜单项是 36px 高
      全圆角 pill、项间 0 间距紧贴；注入 `.sidebar .menu>li+li{margin-top:.5rem}` 后无头
      Chromium 实测项间距 8px（折叠态同样生效，页面内其他 .menu 不受影响）；装机后 index.html
      含注入样式、面板 3036 HTTP 200、内核经 core-autostart 恢复、数据原样保留
- [x] 升级至上游 v0.1.334（fpk v0.1.321→v0.1.322，`OPENBOX_TAG=v0.1.334`）：uninstall 保留数据 +
      重装后数据原样保留；meta.json=v0.1.334、sing-box 1.14.1-openbox-tcp25（与 v0.1.331 持平，
      发布说明未提内核变动，实测确认）、Node 24.18.0、Geo 2026-10-15。修复内容：OpenWrt 停止再
      启动/开机自启可能遗漏 TUN 放行规则导致无法联网（#636）、TLS 节点明确指定证书校验仍被跳过
      （#626）、配置 0600 原子写入。实测：新版部署流程 ok:true 12.3s；SS 局域网 204；ctl running
      正常；前置代理/网关双路 fnoscf 通；面板经前置代理 200；隧道经新链路启动约 3 分钟边缘注册
      完成，经隧道访问面板 200
- [x] 升级至上游 v0.1.331（fpk v0.1.320→v0.1.321，`OPENBOX_TAG=v0.1.331`，未指定 tag 时经
      releases/latest 查到最新版）：uninstall 保留数据 + 重装后数据原样保留；meta.json=v0.1.331、
      **sing-box 1.14.1-openbox-tcp25（tcp23→tcp25 内核升级，与发布说明一致）**、Node 24.18.0、
      Geo 更新到 2026-10-15。实测：新版部署流程（cli/deploy.mjs 直跑）ok:true 10.9s，内核重启后
      以 tcp25 运行；SS 局域网代理 204；ctl running 正常；前置代理/网关双路 fnoscf 通；面板经
      前置代理 200；隧道经新链路（cloudflared→前置代理:3036→面板:3037）启动约 3 分钟边缘注册
      完成，经隧道访问面板 200（标题/注入 UI 均在）
- [x] 升级至上游 v0.1.328（fpk v0.1.319→v0.1.320，`OPENBOX_TAG=v0.1.328`）：uninstall 保留数据 +
      重装后数据原样保留；meta.json=v0.1.328、sing-box 1.14.1-openbox-tcp23（与发布说明一致）、
      Node 24.18.0、规则库更新到 10-14（geoVersion 变了）。新增「内容过滤」（设置→客户端）为面板
      侧功能，随包即用。实测：新版部署流程（cli/deploy.mjs 直跑）ok:true 11.1s；SS 局域网 204；
      ctl running 正常；前置代理/网关双路 fnoscf 通；隧道经新链路（cloudflared→前置代理:3036→
      面板:3037）启动约 2 分钟后边缘注册完成，经隧道访问面板 200（标题/API/注入 UI 均在）。
      排障记录：测试期间 cloudflared 两度「Connection terminated」实为命令行进程组清理/显式 stop
      误杀，非软件缺陷——验证隧道要用 helper 启动（supervise 托管，不受命令生命周期影响）
- [x] 修复「连不上隧道助手」（fpk v0.1.318→v0.1.319）：定位到 fnOS 应用中心(:5667)与
      FN Connect(fnos.net) 的 /api/* 请求直达面板服务端口、不过网关 socket，v0.1.326 起
      面板是完整性清单保护的 bundle 不能加路由，纯网关方案覆盖不到。方案：面板退到内网
      端口 3037，新增 openbox-front.mjs 前置代理守对外端口（/api/fnoscf/* → 助手，
      其余 → 面板；HTTP+WS；panel-port 变化自动重启），网关改直连内层面板。实测：
      3036/3037/3999 端口布局正确；fnoscf 经前置代理与网关双路都通；面板经前置代理/
      网关/LAN IP 三路 200；WS upgrade 经前置代理到达面板（401 非 502）；SS 局域网 204；
      隧道经新链路（cloudflared→前置代理→面板）最终 200 且返回面板标题（边缘注册实测
      30 秒~2 分钟，提示文案已改）；数据保留
- [x] 升级至上游 v0.1.326（fpk v0.1.317→v0.1.318，`OPENBOX_TAG=v0.1.326`）：uninstall 保留数据 +
      重装后数据原样保留；meta.json=v0.1.326、内核 sing-box 1.14.1-openbox-tcp23（与发布说明一致，
      这版说明准确）、Node 24.18.0、规则库 10-12。**适配上游硬化版**：面板服务端改为带
      hardening-manifest.json 的 minified bundle，构建脚本三个补丁改条件跳过（conflicts /
      subscription-shares 文件没了、open-box CLI 原生支持可重定位 ROOT），CF 隧道 API 转发改到
      我们自己的 openbox-gateway.mjs（/api/fnoscf/* → 助手 :3999），openbox-ctl 补 running 动作。
      实测：新版部署流程（cli/deploy.mjs 直跑）ok:true 11.2s、内核重启确认在跑；SS 局域网代理 204；
      ctl running 输出 running/exit 0；经网关起停隧道、隧道注册（kix05/http2）后面板经隧道 200
      （标题/API/注入 UI 均在）；助手常驻、数据保留
- [x] 升级至上游 v0.1.320（fpk v0.1.315→v0.1.316，`OPENBOX_TAG=v0.1.320`）：uninstall 保留数据 +
      重装后数据原样保留（共享密码未变）；内核凭 `core-autostart` 自动恢复；面板 3036 HTTP 200、
      meta.json=v0.1.320。注意：发布说明只讲升级入口修复、未提内核，但随包 kernel 资产实测已
      升至 sing-box 1.14.1-openbox-tcp23（tcp22→tcp23），规则库仍为 10-12，changelog 按实测改写
- [x] Cloudflare 隧道（fpk v0.1.316→v0.1.317，fnOS 本地新增）：随包 cloudflared 2026.10.0
      （两架构 SHA256 校验通过）+ 常驻助手 openbox-cf-tunnel.mjs（随 supervise 启停，API :3999）
      + 面板 index.mjs 注入 /api/fnoscf/* 代理路由（同源调用，HTTPS 页面不受混合内容限制）；
      无头 Chromium 实测：卡片在「后端设置」页渲染、位于「导出与导入」模块正上方（共享网络页
      不再显示，位置按用户要求调整；锚点未渲染时会先落位再自动重定位）；
      快捷/命名
      模式切换与 Token 输入框正常，UI 点「启动隧道」（经同源代理）→ badge 运行中 +
      trycloudflare.com 地址下发，经隧道访问面板 API 200（边缘注册最多约 30 秒），点「停止」
      恢复未运行；命名隧道无 Token/假 Token 均有明确错误提示且状态正确保留；
      装机后 helper 常驻、数据保留、内核 autostart 恢复。已知：本网 QUIC(7844) 不通，
      helper 已固定 `--protocol http2`

## ⚖️ 许可

- 本仓库的 fnOS 打包代码：MIT
- 随包组件：sing-box（上游 Open-Box 发行版）、Node.js（Node.js 许可证）、GeoSite/GeoIP
  （随上游发行包提供），许可与版权见各上游项目
