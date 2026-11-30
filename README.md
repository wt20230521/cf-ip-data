# PrismTun（原 IP测评）

> CF 优选节点测评 + 一键云端托管 + 多客户端订阅生成。
> 本仓库是 **文档与部署配置仓**——包含项目说明、Cloudflare Worker 托管源码与图标设计资源。
> 完整 App 工程与已签名安装包由本地构建发布，不在本仓库内。

---

## 这是什么

PrismTun 把一个 Clash / Clash.Meta 节点筛选工具，做成了**手机端一键测评 → 自动汇聚 → 上传云端 → 客户端订阅即用**的闭环。

四页心智模型（数据流：② 管进、① 管产、③ 管存、④ 管包）：

| 页 | 作用 | 一句话 |
|---|---|---|
| ① IP测评 | 本地测评 | 选候选、逐个测速、按地区 / 延迟 / 端口筛选 |
| ② 测评设置 | 数据源与参数 | 📡 数据源列表统一管理（勾选 = 多源同拉；添加 API = 链接 + 备注；行尾 ✕ 删除）；自定义数据只作测速输入 |
| ③ 接口管理 | 云端托管 | 三网订阅一键上传到自己的云端，或写入自己的 GitHub 仓库 |
| ④ 参数设置 | 订阅模板 | 超时、每地区保留条数、节点模板（UUID / SNI / Path 等） |

---

## 版本沿革

| 版本 | 改动要点 |
|---|---|
| V1.4 | 原始基线（本仓库早期文档对应的版本） |
| V2.0 | 视觉层重做：大圆角卡片、渐变主色、悬浮底部导航、亮暗双主题、启动遮罩，安全区适配 |
| V2.1 | 内置库合并：v4 5331 条 /24（含官方补漏段）、v6 640 条 /48，卡片标注来源 |
| V2.2 | VLESS 参数修正：alpn 默认留空、allowInsecure 默认 0、flow 仅 tcp 可选、未填 UUID / 域名时拦截提示 |
| V2.3 | 图标字体本地化：Material Icons 内嵌进 `icons.css`，不再依赖外网 CDN |
| V2.4 | 配色与圆角微调（独立 `tune.css`，不改布局） |
| V2.5 | VLESS 规范层：新增 `vless.js`，schema + 编码 + 未知参数透传；参数面板补 xhttp / httpupgrade / pbk / sid / spx / serviceName / mode |
| V2.6 | 独立身份：包名改为 `com.prismtun.app`，启用全新签名证书，可与旧包共存 |

---

## 当前版本能力

### 基线能力（V1.4 起）

- ✅ **双格式订阅**：每个网络上传后自动生成两个文件
  - `ct.yaml` · Clash 配置 → 给 **FLClash / Clash for Android / Clash Verge / Stash**
  - `ct.txt` · base64 清单 → 给 **v2rayN / v2rayNG / Karing**
- ✅ **📱 二维码**：接口管理页点「📱二维码」弹窗，两个格式各一个码，扫码直接添加订阅
- ✅ 实测优先口径（实测延迟不会被快照占位顶掉）、重启不丢节点、无双重 base64 编码
- ✅ 主题双板（亮 / 暗），不强制暗色
- ✅ **App 内置操作引导**：四页顶部各挂一张折叠引导卡（三步出订阅 / 数据源怎么选 / 云端托管怎么配 / 订阅模板怎么填）；收起后状态会记住，点标题行可重新展开
- ✅ **📡 数据源列表**：原先的「来源下拉」与「多源同拉」两个窗口合并成一个列表——**勾选 = 多源同拉**，**点名称 = 回填改名改链**，行尾 ✕ 删该条；顶部 ➕ / 💾 / 🗑 照旧可用。存档名统一显示成 `⚡名称`
- ✅ **手填数据 = 只作测速输入**：手填框 / 地区卡片挑的 `ip:端口` **只喂引擎测延迟**，测完以「本地测评（CFIP库）」身份进订阅；只有粘贴 `vless://` 这类**成品链接**才直接进订阅
- ✅ **首页地区卡片**：数量 < 20 的地区自动隐藏（可切「全部地区」），选完直接点「开始」即自动导入；每次导入会先撤掉上一批
- ✅ **抗卡顿**：Clash YAML 的自动选择组只放**实测最快的前 30 个**节点，并加 `expected-status: 204` + `lazy: true`（mihomo 健康检查并发上限写死 10）

### V2 系列改造（V2.0 → V2.6）

- ✅ **界面重做**：卡片 / 按钮 / 输入框统一圆角体系，主色渐变，悬浮底部导航，亮暗两套主题；原包布局结构与 `classes.dex` 未改动，仅替换 assets
- ✅ **内置 IP 库**：v4 5331 条（官方段内 5316 + Cloudflare 官方 15）、v6 640 条（633 + 官方 7），卡片标来源，附 `builtin-sources.md` 说明生成规则
- ✅ **图标不再掉字**：Material Icons 字体 base64 内嵌，断网也不会显示成 `home`、`tune` 这类连字文字
- ✅ **VLESS 参数面板**：`type` 支持 ws / tcp / xhttp / grpc / httpupgrade / kcp（已移除 Xray 早于 2024 年废弃的 h2）；`fp` 补 android / edge；`flow` 补 `xtls-rprx-vision-udp443`；reality 可填 `pbk / sid / spx`，grpc 可填 `serviceName / mode`
- ✅ **VLESS 规范层 `vless.js`**：解析 → 规范化 → 重建三步。认识的字段按 schema 处理，不认识的参数（`ech / headerType / xver` 等）原样透传；编码只做一次，`alpn=http/1.1` 正确输出为 `http%2F1.1`；原本规范的链接重建后逐字节不变
- ✅ **上传前统一修正**：所有 `-px-dy.txt` 在 PUT 前走一遍规范化，两个参数模式共用一个生成器；自动剔除 ws 下的 `alpn=h3`、非 tcp 的 `flow`、`security=none` 的 TLS 字段，并把 reality 缺的 `pbk / sid` 从表单带入

---

## 安装与签名

| 项 | 值 |
|---|---|
| 包名 | `com.prismtun.app`（V2.6 起） |
| 版本 | versionName `2.6` |
| SDK | minSdk 21 / targetSdk 34 |
| 签名方案 | v1 + v2 + v3 |
| 证书主体 | `CN=PrismTun, OU=App, O=PrismTun, L=Wuhan, ST=Hubei, C=CN` |
| 证书 SHA-256 | `618a5ca76e226bdb1c78a9eadd6c6683c2e54bfbd05c76062807ae94bb0491a4` |

说明：

- V2.6 之前是旧包名 `com.check.ip.m`，**新旧两版可以同时安装**，互不覆盖；
- 同包名跨版本升级必须同签名，**V2.6 与旧包签名不同，不能互相覆盖**，装新版请先卸载旧版；
- 密钥库与口令只保存在本地构建机，**不写入仓库、不外发**；换机或重装系统请提前备份密钥库，否则无法再发布同签名更新。

---

## 常见问题

**FLClash 接不上？**
九成是填错了地址——它**只认 Clash YAML**，填 `Clash 配置` 那个，别填 v2rayN 列表。详见使用说明 FAQ。

**订阅加载很慢？**
先看是不是订阅里塞了几千个节点——mihomo 内核健康检查**并发上限写死 10**，几千个节点轮一遍要很久。本包已把自动组限到 30 个；若仍慢，到 ④ 参数设置把「每地区保留条数」调小。

**测速卡住或占满存储？**
测速别贪多：实测节点数 =（IPv4 + IPv6 地址数）× 勾选端口数。**每网只保留 8000 条**，三网快照合计约 20000 条会撑爆本地存储。端口勾 1~2 个、单网 ≤ 6000 最稳。详见 `PrismTun_v1.4_使用说明.txt` 第八节。

**生成的链接导进去连不上？**
先核对三件事：`alpn` 是否为「空」（ws 场景填 h3 无法协商）、`flow` 是否只在 tcp 下填写、reality 是否填了 `pbk`。V2.5 起上传前的规范化会兜住这三类错误。

**换包之后配置全没了？**
新包是独立身份，本地配置不迁移。GitHub 账号 / Token / 目录路径需重填一次；想续用旧目录，把「二级目录」手填成原来那个 8 位名字即可，不要点 🎲 随机。

---

## 目录结构

```
/
├── README.md                     # 本文件（项目总览）
├── 改造实施清单.md                # 历轮改造任务记录
├── 真机冒烟卡.md                  # 真机验收步骤（装新包后必跑）
├── PrismTun_v1.4_使用说明.txt     # 给最终用户的 App 使用说明（待随 V2 更新）
├── release_gate_report.txt       # 最近一次发布门禁报告（8 关全绿存档）
├── cloudflare/                   # 可选的自定义 API（Cloudflare Worker）源码
│   ├── worker.js                 #   订阅托管服务（KV 存储，token 保护上传）
│   ├── wrangler.toml             #   命令行部署配置（面板部署可忽略）
│   └── README.md                 #   Worker 部署说明
└── icon_src/                     # App 图标设计资源
    ├── res/drawable/prism_icon.xml   # 矢量图标源（克莱因蓝 L+ 进度弧）
    ├── AndroidManifest.xml           # adaptive-icon 声明参考
    ├── icon.flata                    # 图标资源包（构建中间产物）
    └── icon_out.apk                  # 图标打包产物（构建中间产物）

（PrismTun/ 目录为 App 运行时自动上传订阅数据所创建，非手工维护。）
```

---

## 订阅托管部署（Cloudflare Worker，推荐）

不用 GitHub 也能托管订阅——部署自己的 Worker：

1. **面板部署**（最简单）：Cloudflare Dashboard → Workers → 创建 → 粘贴 `cloudflare/worker.js` 全文 → 绑定一个 KV 命名空间（变量名必须叫 `SUB_KV`）→ 添加机密 `UPLOAD_TOKEN`（自定义口令）
2. **命令行部署**：改好 `cloudflare/wrangler.toml` 里的 KV id，然后
   ```bash
   npx wrangler deploy
   npx wrangler secret put UPLOAD_TOKEN
   ```
3. App「③ 接口管理」选自定义 API，填 `https://你的worker域名`，token 填你设的 `UPLOAD_TOKEN`

> 取订阅不需要 token；上传 / 删除需要。App 上传后自动生成 `ct.yaml`（Clash 系）+ `ct.txt`（v2rayN 系）双格式，key 分别为 `ct` / `ct-yaml`（三网同理 `cmcc` / `cmcc-yaml`、`cu` / `cu-yaml`）。

---

## 用 GitHub 仓库托管（可选）

不部署 Worker 时，也可以直接写进自己的仓库：

1. ④ 参数设置 → GitHub 账号设置：填账号名、PAT（勾 `repo` 权限），可开「仓库不存在时自动创建」
2. GitHub 目录设置：填项目名称、一级目录、二级目录（可点 🎲 随机，也可手填旧目录名以续用历史路径）
3. ③ 接口管理 → 选频道上传 / 全部频道上传：每个频道生成 `-px.txt`、`-px-csv.txt`、`-px-dy.txt` 三个文件
4. 「当前路径【下拉切换】」会记住用过的目录，换仓库时直接切

---

## 文档导航

| 文档 | 给谁看 | 内容 |
|---|---|---|
| **README.md**（本文件） | 访客 / 部署者 | 项目总览、版本沿革、安装签名、Worker 与 GitHub 部署 |
| `改造实施清单.md` | 维护者 | 历轮改造任务记录 |
| `真机冒烟卡.md` | 每次装新包的人 | 真机验收 9 步 |
| `PrismTun_v1.4_使用说明.txt` | 最终用户 | 安装、页面导览、FAQ（内容仍对应 V1.4，待更新） |
| `release_gate_report.txt` | 维护者 | 发布门禁质量档案样例 |

---

*PrismTun · 自构建自签名 · 仅供个人学习研究使用。*

> （注：部分内容由豆包 AI 生成）