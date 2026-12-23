# 插件同步记录

## 2026-12-22：登记公文模板写作 0.1.7

新增 `@local/gongwen-template` `0.1.7`，安装来源固定到 Gitee `main` 分支上的提交 `dc1689f331cec0159278319ff50cad4041ef5680`（合并 `wzx/gongwen-template-0.1.7` 的提交；插件目录内容与功能提交 `9407cda` 相同），路径 `plugins/gongwen-template`。`publishTimestamp` 为该提交的 committer 时间 `2026-12-22T18:02:29-08:00`（Unix 秒 `1797991349`）。历史版本 `0.1.6`、`0.1.5`、`0.1.0` 保留原提交，插件主页改指新提交。

**升级须知**：`0.1.6` 及更早版本无法使用 `0.1.7` 保存的模板，共用个人模板库的电脑需一起升级。已保存的旧模板不会自动修好，需用原始文件重新导入一次。

- 公文模板写作 `0.1.7`：
  - **版式修复**：清理来样时保留图形的位置数字，红线和页码不再错位；编译后逐个核对图形，丢失即停止保存；正文中间的分节符在前后版面相同时合并，落款不再被推到新的一页；按白名单重建排版开关，表格和红头不再整体偏移。
  - **隐私加固**：手写墨迹、签名栏、图形内嵌数据、网址和作者起的名字不再进入上传的母版；「联系人：某某」一类的姓名，以及全角、不同括号写法的文号、日期、金额、电话会被拦下。
  - **自动比对**：导入和生成时用小智办公自带的文档引擎比对前两页的红线和页码，比出问题时重新确认后才提示；引擎不可用或超时显示未检查，不影响使用。
  - **其他**：落款、日期为空时先请本人确认；结果卡提示正文末尾疑似代写的落款；支持超链接域；草稿有效期从最近一次操作算起。

### 本次实际验证

- **官方校验**：使用本机客户端内置的 `@deepseek-ai/dsh-plugin-market-index` 执行 `parseMarketIndex` 与 `marketInstallTarget` 校验完整索引（9 个插件、34 个版本），全部通过；`git diff --check` 通过。
  - `marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#dc1689f331cec0159278319ff50cad4041ef5680&path:/plugins/gongwen-template`。
- **源码同步与自动化测试**：已将 `dc1689f331cec0159278319ff50cad4041ef5680` 推送至 GitHub（`shanzhi-digital/shanzhi-plugin`）与 Gitee（`groundhogtang/shanzhi-plugin`），并确认 Gitee 可匿名读取；在合并后的 `main` 上运行 `node --check client.js` 与全部测试，**195/195 通过**。
- **Gitee 实装**：在隔离的 HOME/DSH_HOME 中用上述安装参数从 Gitee 装入 `0.1.7`，版本正确，`lib`、`skills`、`client.js`、`index.js`、`README.md` 与 `main` 逐文件一致。
- **语料对照与宿主实测**：2560 份文档对照 `0.1.6`，可用数由 844 份增至 1052 份，没有原来可用、现在失败的文档；在隔离的小智办公宿主中，12 份文档从导入、预览到生成全部完成，版式比对均通过。宿主实测安装的是代码相同的测试包，不是本条目。

未验证以下内容。条目保留「公开来源、仅登记」，`engines` 保持空要求。
- 从「发现」页刷新后经索引全新安装或升级至 `0.1.7`；
- 成品在 Word、WPS 中的实际显示，以及 Windows 环境。

## 2026-12-21：登记公文模板写作 0.1.6

新增 `@local/gongwen-template` `0.1.6`，安装来源固定到 Gitee `main` 分支上的提交 `475991b2d7012650dbb047008c1823c03c608a25`（合并 `wzx/gongwen-template-0.1.6` 的提交；插件目录内容与功能提交 `a589d1b` 相同），路径 `plugins/gongwen-template`。`publishTimestamp` 为该提交的 committer 时间 `2026-12-21T22:04:49-08:00`（Unix 秒 `1797919489`）。历史版本 `0.1.5`、`0.1.0` 保留原提交，插件主页改指新提交。

- 公文模板写作 `0.1.6`（基于 106 份全网真实公文与高校表单语料压测驱动的识别增强与安全加固）：
  - **野生公文与高校红头识别增强**：支持全角 `×`/下划线日期与文号占位符（如 `20××年×月×日`、`成体××〔20××〕×号`）、空格手工缩进右对齐落款（保留缩进空白）、版头表格内发文字号、顶部红字大号文本框单位红头（排除普通黑字正文防历史残留绕过）、独立成行「签发人：XXX」以及落款后纯占位符附件样例保守清理。
  - **版头受限要素与发文稿纸/审批单增强**：新增 `copy_no`（份号）、`secret_level`（密级和保密期限）、`urgency`（紧急程度）三项可选且硬锁 `user_only` 字段（主文档与页眉同步识别且优先于页码判定，前后端同步拦截英文规范标签改名并保留已有必填设置）；固定表单表头不再误判为可填标题，大幅扩充发文稿纸/审批单两列与单格栏目标签及只读签批保护词表（补齐版记全列签批检查、两段拆分签批及冒号后 `<w:sym>` / VML 图形签名清除）。
  - **核对卡批量清理与非页码域精准诊断**：核对卡待确认段落新增「全部设为清除历史 / 本页待确认全部清除」按钮并支持逐项撤回，持久化后重载失败时进入 `stale` 锁定态禁止错位确认；跨 run 拼接完整 Word 域指令校验，并在严格白名单内提示具体域类型（如 `TOC/PAGEREF`、`DATE`），杜绝文档字符泄露。

### 本次实际验证

- **官方校验**：使用本机客户端内置的 `@deepseek-ai/dsh-plugin-market-index` 执行 `parseMarketIndex` 与 `marketInstallTarget` 校验完整索引（9 个插件、33 个版本），全部通过；`git diff --check` 通过。
  - `marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#475991b2d7012650dbb047008c1823c03c608a25&path:/plugins/gongwen-template`。
- **源码同步、双路独立审查与自动化测试**：已将 `475991b2d7012650dbb047008c1823c03c608a25` 推送至 GitHub（`shanzhi-digital/shanzhi-plugin`）与 Gitee（`groundhogtang/shanzhi-plugin` / `shanzhi_ai/shanzhi-plugin`）；经两路只读独立交叉审查并完成 6 项 P1/P2 闭环整改；核对包名 `@local/gongwen-template`、版本 `0.1.6`、Markdown/JSON 无内部宿主框架英文名；运行 `node --check client.js`、`npm test` **148/148 全部通过**。
- **106 份全网真实语料回归对比与本机安装**：在 106 份去重真实文档（97 `.docx` + 9 `.doc`，覆盖多所高校红头模板、高校发文稿纸/审批单与开源中文公文库）上复测，高校红头零人工直出率由 `0/6` 提升至 `6/6 (100%)`，全语料零人工直出率由 `30.0%` 提升至 `42.2%`，高校稿纸/审批单待确认段落数由 `133` 降至 `35`（`-73.7%`），双模式预览与渲染审计 `86/86` 通过，0 崩溃、0 历史指纹泄露；已 `npm pack` 产出 `local-gongwen-template-0.1.6.tgz`（18 文件、68.4 kB、零外部依赖）并覆盖安装至 `~/.dsh/profiles/desktop`。

未验证以下内容。条目保留「公开来源、仅登记」，`engines` 保持空要求。
- 从「发现」页刷新后经 Gitee 索引全新安装或升级至 `0.1.6`；
- `0.1.6` 在桌面端实机 UI 交互与 Windows Word/WPS 视觉分页上的二次实测。

## 2026-12-21：登记公文模板写作 0.1.5

新增 `@local/gongwen-template` `0.1.5`，安装来源固定到 Gitee `main` 分支上的提交 `dfd4fbc7ee345839718837afda36d1bab09f10d2`（合并 `wzx/gongwen-template-0.1.5` 的提交；插件目录内容与功能提交 `761939e` 相同），路径 `plugins/gongwen-template`。`publishTimestamp` 为该提交的 committer 时间 `2026-12-21T19:13:43-08:00`（Unix 秒 `1797909223`）。历史版本 `0.1.0` 保留原提交 `1d9852ddd059ab7a81c5673f81e493c67315ca66`，插件主页改指新提交。

- 公文模板写作 `0.1.5`：
  - **个人模板库重构与内联预览体验**：全新打磨「设置 → 公文模板库」、插件详情页与弹窗管理面板（深色/浅色原生宿主设计令牌融合），支持搜索、文种筛选胶囊、点击行展开实时字段权限芯片（人工填写/AI 撰写/正文区）、一键发起起草、标注/成稿双模式预览（内置右侧栏 Word 预览 + 本机 Word/WPS 打开，20 份 LRU 有界缓存保护活跃句柄与文件锁）及原生 `<dialog>` 确认删除；修复切账号后回车搜索清空残留旧缓存、跨搜索重置文种筛选及导入保存后兄弟列表/角标未刷新问题。
  - **识别核对卡、写作补充核对卡与公文版式兜底**：识别核对卡折叠展示固定版式与排版空行、中文角色名与双模式预览，并按宿主别名规则归一化临时字段键避免满 12 字段误锁预览；写作补充核对卡拆出「更多选填人工项」折叠区（待补填时默认折叠、结果卡点修改时默认展开、打字不跳组）；渲染层按实际段落独立性与单元格祖先自动补全独立主送末尾 `：` 及非空抄送 `抄送：` / `。`，显式 `抄送：{{cc}}。` 等在抄送为空或纯前缀时整段清空不留残留。
  - **宿主代理兼容与可靠性闭环**：修复 Cordis v4 每次读取返回新 Proxy 导致的误重置与会话校验失配、`conversation.chat.turnTail` 注入 `sessionId`、网络超时误报登录失效、多槽位局部编辑误覆盖同键必填约束以及模型直接生成后未刷新对话轮次归属等问题。

### 本次实际验证

- **官方校验**：使用本机客户端内置的 `@deepseek-ai/dsh-plugin-market-index` 执行 `parseMarketIndex` 与 `marketInstallTarget` 校验完整索引（9 个插件、32 个版本），全部通过；`git diff --check` 通过。
  - `marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#dfd4fbc7ee345839718837afda36d1bab09f10d2&path:/plugins/gongwen-template`。
- **源码同步与自动化测试**：已将 `dfd4fbc7ee345839718837afda36d1bab09f10d2` 推送至 GitHub（`shanzhi-digital/shanzhi-plugin`）与 Gitee（`groundhogtang/shanzhi-plugin` / `shanzhi_ai/shanzhi-plugin`）；核对包名 `@local/gongwen-template`、版本 `0.1.5`、Markdown/JSON 无内部宿主框架英文名；运行 `node --check client.js`、`npm test` **121/121 全部通过**（含新增 67 项单测与双路独立代码审查整改回归用例）。
- **真机端到端验收与本机安装**：已在小智办公桌面端（`WorkStudio 0.2.3-alpha.3`）连接线上 Gamma 后端（`https://132.232.203.59`）实机跑通新版模板库 UI、导入红头请示与标注/成稿双模式右侧栏 Word 预览入库、设置页模板预览与一键起草、`WAITING_USER` 人工补填生成成品与右侧栏查看及 `<dialog>` 删除清理全链路；双路审查整改后已复测红头请示有无抄送渲染，并重新 `npm pack` 产出 `local-gongwen-template-0.1.5.tgz`（18 文件、63.3 kB、零外部依赖）覆盖安装至 `~/.dsh/profiles/desktop`。

未验证以下内容。条目保留「公开来源、仅登记」，`engines` 保持空要求。
- 从「发现」页刷新后经 Gitee 索引全新安装或升级至 `0.1.5`；
- 审查整改重装后在 Windows 实机及 Word/WPS 视觉分页上的完整复测。

## 2026-12-20：登记 EchoMind 会议纪要 0.2.2

新增 `@local/echomind` `0.2.2`，安装来源固定到 Gitee `main` 分支上的提交 `76881fdd44b60a2045ac9e093378d381519098cd`（合并 `wzx/echomind-022` 的提交；插件目录内容与功能提交 `e2446ae` 相同），路径 `plugins/echomind`。`publishTimestamp` 为该提交的 committer 时间 `2026-12-20T17:55:35-08:00`（Unix 秒 `1797818135`）。历史版本 `0.2.1`、`0.2.0`、`0.1.1`、`0.1.0` 保留原提交，插件主页改指新提交。

- EchoMind 会议纪要 `0.2.2`（配套 EchoMind 服务端 `f9b3516` 静态分发已同步上线至 `https://58.87.77.127:8443`）：
  - **开箱零配置安装原生组件与国内加速模型**：`runtime-manifest.json` 升级至 `0.1.2`（补齐 `win32-x64` 两份组件的精确大小与 SHA-256，未登记校验和的制品拒绝盲装）；未填自定义镜像时默认自动从官方服务器 `${serverUrl}/runtime/0.1.2` 下载组件并复用内置根证书严格校验证书；模型默认经本机临时固定 CA 回环桥接从 `${serverUrl}/models` 拉取（支持 `Range` 断点续传，失败时自动回退上游 GitHub Releases）；修复零字节/无执行权误判就绪、`installMissing` 空操作锁卡死、模型探测忽略退出码及 Windows `%LOCALAPPDATA%\EchoMind\models` 探测遗漏。
  - **跨公司 / 跨账户数据隔离与授权加固**：会议持久化绑定所属 `serverOrigin + accountId + openId`，流水线、知识库同步、通讯录缓存与批量推飞书待办每次外部写入均核验归属，切换公司立即暂停；区分飞书 `401 feishu_signed_out` 与 EchoMind 会话过期；修复清空加入码仍沿用旧公司、授权取消竞态、宿主凭据迁移、凭据域名校验与损坏配置自动备份。
  - **首次使用可恢复闭环与前端一致性**：持久化 `waiting_binary` / `waiting_models` / `waiting_auth` 状态与参数（重启或点「稍后」不丢首场会议，环境就绪后自动续跑）；开录前、浮条与聊天卡片持续呈现系统声音静音与设备警告；修复录音并发启动锁与超时、录音中误触发重分离、事务性重分离失败回滚、关闭知识库同步竞态及宿主工作区 `session.header.cwd` 读取；设置页统一 5 项环境自检与真实 MB 安装进度，修复 `poke()` 轮询乱序、录音卡/纪要卡/取消待办卡状态过期、本地回放被通讯录 30s 阻塞及音频切片兜底。

### 本次实际验证

- **官方校验**：使用本机客户端内置的 `@deepseek-ai/dsh-plugin-market-index` `0.3.0-rc.4` 执行 `parseMarketIndex` 与 `marketInstallTarget` 校验完整索引（9 个插件、31 个版本），全部通过；`git diff --check` 通过。
  - `marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#76881fdd44b60a2045ac9e093378d381519098cd&path:/plugins/echomind`。
- **源码同步与自动化测试**：已将 `76881fdd44b60a2045ac9e093378d381519098cd` 推送至 GitHub 与 Gitee（`groundhogtang/shanzhi-plugin` 与 `shanzhi_ai/shanzhi-plugin`）；核对包名 `@local/echomind`、版本 `0.2.2`、Markdown/JSON 无内部宿主框架英文名；运行 `node --check client.js` 与 `npm test` **103/103 全部通过**（含新增 38 项回归测试）。
- **线上服务端与洁净环境真机下载验收**：EchoMind 服务端提交 `f9b3516` 已部署上线至 `https://58.87.77.127:8443`（`/healthz` 返回 `ok: true`，服务端 `vitest` 66/66、`tsc`、`build` 通过）；已实测 `HEAD`、`Range 206` 与路径穿越 `404`；在零配置洁净临时目录下（无 `EchoMind.app`、无 `ECHOMIND_BIN_DIR`、无手动镜像）实测 `binaryManager.installMissing()` 从线上下载双原生组件并校验通过，`transcriberManager.downloadModels()` 经本机固定 CA 回环桥接从线上下载并校验全部 4 份离线模型（199 MB，耗时 348.6s，`ready: true`）。
- **本机桌面端安装**：已 `npm pack` 产出 `local-echomind-0.2.2.tgz`（35 文件、288.6 kB）并通过 `dsh plugin --profile desktop add` 实机安装至本机小智办公桌面端。

未验证以下内容。条目保留「公开来源、仅登记」，`engines` 保持空要求。
- 从「发现」页刷新后经 Gitee 索引全新安装 `0.2.2`；
- 真实飞书浏览器 OAuth 授权、真实双轨会议录音、macOS TCC 权限弹窗以及 Windows x64 实机全链路联调。

## 2026-12-18：登记公文模板写作 0.1.0

新增插件 `@local/gongwen-template` `0.1.0`（图标 `icons/gongwen-template.svg`），安装来源固定到 Gitee `main` 分支上的提交 `1d9852ddd059ab7a81c5673f81e493c67315ca66`（合并 `wzx/gongwen-template` 的提交；插件目录内容与功能提交 `8d15e66` 相同），路径 `plugins/gongwen-template`。`publishTimestamp` 为该提交的 committer 时间 `2026-12-18T04:24:57-08:00`（Unix 秒 `1797596697`）。

- 公文模板写作 `0.1.0`：
  - **纯 Node.js 零外部依赖 OOXML 引擎**：支持 A 类显式标签（`{{字段}}`、内容控件）、B 类真实红头文件/历史范文（含分散对齐红头、双行大标题、同行发文字号+签发人、动态页码、附注与版记）与 C 类固定单元格表单；本机编译清理旧正文、批注、修订、隐藏属性与未勾选图片（所有图片默认剥离防公章误传），产出干净母版且不留存来样；
  - **复用小智办公 AIReady 设备会话与云端个人模板库**：通过宿主 `deepseekAccount` 连接 AIReady `/api/client/gongwen-templates` 个人模板薄存储接口（在线唯一权威真源、断网直接报错、乐观锁防覆盖），生成的公文成品与写作任务仅存本机绝不上传云端；
  - **面向本地中小模型的 4 工具与核对卡闭环**：提供 `gwt_import`、`gwt_list`、`gwt_prepare`、`gwt_render` 四个极简工具与 1 个内置 skill；发文字号/日期等受限字段在工具层硬锁仅允许人工填写；缺项自动暂存正文并弹出写作补充核对卡，支持字段增量与正文重渲及完整结构/残留自检。

### 本次实际验证

- **官方校验**：使用本机客户端内置的 `@deepseek-ai/dsh-plugin-market-index` `0.3.0-rc.4` 执行 `parseMarketIndex` 与 `marketInstallTarget` 校验完整索引（9 个插件、30 个版本），全部通过；`git diff --check` 通过。
  - `marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#1d9852ddd059ab7a81c5673f81e493c67315ca66&path:/plugins/gongwen-template`。
- **源码同步与自动化测试**：已将 `1d9852ddd059ab7a81c5673f81e493c67315ca66` 推送至 GitHub 与 Gitee（`groundhogtang/shanzhi-plugin`，网页跳转 `shanzhi_ai/shanzhi-plugin` 返回 200）；核对包名 `@local/gongwen-template`、版本 `0.1.0`、Markdown/JSON 无内部宿主框架英文名；运行 `node --check client.js`、`npm test` **54/54 通过**、`npm pack` 产出 `local-gongwen-template-0.1.0.tgz`（18 文件、零外部依赖）；10 份真实客户红头 `.docx` 样板全链路解析/编译/预览/渲染通过（2 份旧 `.doc` 按约定提示另存）。
- **本机桌面端安装**：已通过 `dsh plugin --profile desktop add` 实机安装 `local-gongwen-template-0.1.0.tgz`。

未验证以下内容。条目保留「公开来源、仅登记」，`engines` 保持空要求。
- 本次匿名 HTTPS `git clone https://gitee.com/groundhogtang/shanzhi-plugin.git` 返回 401（需核对 Gitee 仓库匿名克隆策略）；
- 从「发现」页刷新后经 Gitee 索引全新安装 `0.1.0`；
- 与 Gamma 上线后的 AIReady `V29.31` 后端及自部署 `qwen4-35b` 的真机端到端联调、Windows 实机与 Word/WPS 视觉分页验收。

## 2026-12-17：登记履约无忧 0.4.1

新增 `@local/contract-sure` `0.4.1`，安装来源固定到 Gitee `main` 分支上的提交 `758d74e500720ad93b75e557092ab9164e426784`（合并 `wzx/contract-sure-default-server` 的提交；插件目录内容与功能提交 `88a4daf` 相同），路径 `plugins/contract-sure`。`publishTimestamp` 为该提交的 committer 时间 `2026-12-17T19:18:00-08:00`（Unix 秒 `1797563880`）。历史版本 `0.4.0`、`0.3.1`、`0.3.0`、`0.2.1`、`0.2.0` 保留原提交，插件主页改指新提交。

- 履约无忧 `0.4.1`：
  - **预置线上默认后台地址**：将 `DEFAULT_CONFIG.serverUrl` 从 `http://localhost:8081/api/v1` 调整为 `http://132.232.203.59:7003/api/v1`（OCR 默认地址维持 `https://api.deepseek.com/v1/tools/ocr` 不变），同步更新连接错误提示示例、设置页输入框占位符与 README，并补充全新无配置文件时的默认地址单测。

### 本次实际验证

- **官方校验**：使用本机 `DeepSeek Harness.app`（`0.3.0-rc.3`）内置的 `@deepseek-ai/dsh-plugin-market-index` `0.3.0-rc.3` 执行 `parseMarketIndex` 与 `marketInstallTarget` 校验完整索引（8 个插件、29 个版本），全部通过；`git diff --check` 通过。
  - `marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#758d74e500720ad93b75e557092ab9164e426784&path:/plugins/contract-sure`。
- **匿名检出**：在禁用 Git 凭据助手、全局/系统 Git 配置和代理的临时环境中，从 Gitee 匿名浅克隆该提交，核对包名 `@local/contract-sure`、版本 `0.4.1`、Markdown/JSON 无「DeepSeek Harness」、运行 `node --check client.js` 与 `npm test` 103/103 全部通过。

未验证以下内容。条目保留「公开来源、仅登记」，`engines` 保持空要求。
- 从「发现」页刷新后经 Gitee 索引全新安装 `0.4.1`；
- 在 Windows 实机上的安装表现。

## 2026-12-09：登记研发看板（Kaneo）0.1.1

新增 `@local/kaneo` `0.1.1`，安装来源固定到 Gitee `main` 分支上的提交 `71cf107377498b5ee2643354e98fdbe4f1d04682`（合并 `wzx/kaneo` 的提交；插件目录内容与功能提交 `2d89be6` 相同），路径 `plugins/kaneo`。`publishTimestamp` 为该提交的 committer 时间 `2026-12-09T00:03:02-08:00`（Unix 秒 `1796803382`）。历史版本 `0.1.0` 保留原提交 `5ff3025aff5c643c0d636bef996b73389192e1be`，插件主页改指新提交。

- 研发看板（Kaneo）`0.1.1`：
  - **需求文档 AI 提取功能清单（先确认再入库）**：在系统提示词、内置 `kaneo-manage-requirements` Skill 与 `kaneo_create_task` 说明中规范需求文档录入流程——AI 先通读文档提炼具体、可验收的功能清单展示给用户确认，确认后再一键入库（单次子任务上限由 20 提升至 50 条）并归档原文档与参考图；
  - **Bug 5 项必填强校验与多图直存不解读**：在 `kaneo_create_task` 代码层对 `itemType="bug"` 强制校验 5 项必填字段（产品名、Bug 描述、图片至少 1 张支持多图最多 20 张、有效优先级、指定人员），缺任一项拒绝建单并返回含真实产品/成员候选的 `kaneo-missing-fields` 供 AI 一次性反问补齐；在建单前预读校验本地图片防产生无图空 Bug，并明确禁止对 Bug 截图调用看图/OCR 解读。

### 本次实际验证

- **官方校验**：使用宿主 `0.2.2-rc.5` 所带的官方 `parseMarketIndex` 校验完整索引（8 个插件、28 个版本），通过；`git diff --check` 通过。
  - `marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#71cf107377498b5ee2643354e98fdbe4f1d04682&path:/plugins/kaneo`。
- **匿名检出**：在禁用 Git 凭据助手、全局/系统 Git 配置和代理的临时环境中，从 Gitee 匿名浅克隆该提交，核对包名 `@local/kaneo`、版本 `0.1.1`、Markdown/JSON 无「DeepSeek Harness」、运行 `npm test` 30/30 通过。
- **本机桌面端安装**：已通过 `dsh plugin --profile desktop add` 实机安装 `local-kaneo-0.1.1.tgz`。

未验证以下内容。条目保留「公开来源、仅登记」，`engines` 保持空要求。
- 从「发现」页刷新后经 Gitee 索引全新安装 `0.1.1`；
- 在 Windows 实机上的安装与多图上传表现。

## 2026-12-08：登记研发看板（Kaneo）0.1.0

新增插件 `@local/kaneo` `0.1.0`（图标 `icons/kaneo.svg`），安装来源固定到 Gitee `main` 分支上的提交 `5ff3025aff5c643c0d636bef996b73389192e1be`（合并 `wzx/kaneo` 的提交；插件目录内容与功能提交 `6566ddc` 相同），路径 `plugins/kaneo`。`publishTimestamp` 为该提交的 committer 时间 `2026-12-07T22:43:59-08:00`（Unix 秒 `1796712239`）。

- 研发看板（Kaneo）`0.1.0`：
  - 支持浏览器设备授权（OAuth2 Device Flow）与个人 API Key 多账户连接 Kaneo，默认服务器地址预置为 `http://49.234.186.241:3245`，凭据以宿主合法的 `kind: "grant"` 格式隔离存于宿主凭据库（界面与模型工具永不回显明文）；
  - 提供 11 个模型工具与 4 个内置 skill：`kaneo_config`、`kaneo_workspace`、`kaneo_create_project`（默认 `includeSubtasks: false` 将子任务收拢在父任务卡片内）、`kaneo_update_project`、`kaneo_tasks`、`kaneo_create_task`（支持一次拆分验收子任务与上传本地图片/附件）、`kaneo_upload_attachment`（本地图片内联预览与文档附件上传）、`kaneo_update_task`（先读后写返回字段前后对照）、`kaneo_delete_task`（物理隔离在宿主 RPC 的二次确认卡片）、`kaneo_check_progress`（团队每日进展与催 PM 预警、经 `/progress-sync` 服务端代理免本机 Token 读取私有 GitLab/Gitee/GitHub 仓动态与分支 Diff）、`kaneo_stats`（按周期统计需求与 Bug 交付并联动 `@local/datahub-echarts` 出图）。

### 本次实际验证

- **官方校验**：使用宿主 `0.2.2-rc.5` 所带的官方 `parseMarketIndex` 校验完整索引（8 个插件、27 个版本），通过；`git diff --check` 通过。
  - 校验器取自本机 `DeepSeek Harness.app` 的 `app.asar` 内的 `@deepseek-ai/dsh-plugin-market-index` `0.2.2-rc.5`。
  - `marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#5ff3025aff5c643c0d636bef996b73389192e1be&path:/plugins/kaneo`。
- **匿名检出**：在禁用 Git 凭据助手、全局/系统 Git 配置和代理的临时环境中，从 Gitee 匿名浅克隆该提交，核对结果：
  - 包名 `@local/kaneo`，版本 `0.1.0`；
  - `files` 清单里的 18 项声明齐全，4 个 skill 齐全；
  - 插件目录的 Markdown 和 JSON 中没有「DeepSeek Harness」；
  - 在匿名检出目录运行 `npm test`，29/29 通过。
- **线上与桌面实测**：本机桌面端已实机验证连接 `http://49.234.186.241:3245`、新建项目与任务、删除二次确认卡、联动图表出图、`/progress-sync` 穿透读取私有 GitLab 仓库提交，以及线上 `kaneo-s3` 预签名上传与 `/api/asset/:id` 下载闭环。

未验证以下内容。条目保留「公开来源、仅登记」，`engines` 保持空要求。
- 从「发现」页刷新后经 Gitee 索引全新安装 `0.1.0`（Pages 生效后需核对）；
- 在 Windows 实机上的安装与文件上传表现。

## 2026-12-08：登记问数增强 0.1.4

- 仅新增 `@local/datahub-query-enhance` `0.1.4`。Gitee 安装源固定到提交 `3d830fba9afc32cc13fe04e46e900b191ceeea60` 的 `plugins/datahub-query-enhance`，时间戳 `1796700549` 为源码提交时间；旧版本来源保持不变。
- 支持按 AIReady 当前度量开关显示可信状态，保留 DataHub 路径。自动化 32 项通过，2 项已安装桌面包专项未运行。公开 Gitee 来源在 DSH `0.2.3-alpha.3` 的独立 Web profile 验证安装、成功加入组合配置及卸载。

## 2026-12-06：登记 EchoMind 会议纪要 0.2.1

新增 `@local/echomind` `0.2.1`，安装来源固定到 Gitee `main` 分支上的提交 `8de1577b19d2aa5f6ef278804f54785f6876e4d2`，路径 `plugins/echomind`。该提交合并了 `wzx/echomind-021`，插件目录内容与该分支最后一个提交 `111ea31` 相同。`publishTimestamp` 为该提交的 committer 时间 `2026-12-06T02:37:01-08:00`（Unix 秒 `1796553421`）。旧版本 `0.2.0`、`0.1.1`、`0.1.0` 保留原提交，插件主页改指新提交。

本版是 `0.2.0` 的修复版，主要改动如下：
- **已推送待办的保留和合并**：
  - 重新分离说话人后，负责人的说话人编号随出处换算。
  - 确认卡上改过标题的任务，按原标题认出是同一件事。从本版起，推送时总会记下原标题。
  - 下面几种情况不再自动合并：
    - 措辞相近但出处不重合；
    - 出处在换算中丢失；
    - 标题里的数字对不上。
  - 0.2.1 之前推送的「我来」类任务，必须引到同一句原话才合并。
  - 疑似重复的任务默认不勾选。
- **覆盖人工修订**：许可绑定到确认时的纪要版本。界面和模型工具都要带上版本；确认之后纪要又被改过，需要重新确认。
- **确认推送**：只认这次暂存的条目，前端只能改标题、说明、负责人和截止日期。
- **处理中的限制**：会议正在处理时不能改说话人名称；在等语音模型或没有逐字稿时，拒绝重新生成。
- **按逐字稿版本校验**：说话人命名、声纹取样，以及详情弹窗里的出处、重点标记和说话人筛选，都按逐字稿版本校验。逐字稿换版后会提示并刷新，不会跳到或写给另一句、另一个人。
- **其他**：
  - 修订超长时报错并保留草稿，字数按字符计算；
  - 静默段里的重点标记按打点时刻播放；
  - 加载更多不再把视图拉回已选的句子；
  - 模型工具可以分页读取重点标记。

### 本次实际验证

- **官方校验**：使用宿主 `0.2.2-rc.5` 所带的官方 `parseMarketIndex` 校验完整索引（7 个插件、25 个版本），通过。`git diff --check` 也通过。
  - 校验器取自本机 `DeepSeek Harness.app` 的 `app.asar` 内的 `@deepseek-ai/dsh-plugin-market-index` `0.2.2-rc.5`。
  - `marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#8de1577b19d2aa5f6ef278804f54785f6876e4d2&path:/plugins/echomind`。
- **匿名检出**：在禁用 Git 凭据助手、全局和系统 Git 配置、代理的临时环境中，从 Gitee 匿名检出该提交的 `plugins/echomind`，核对结果：
  - 包名 `@local/echomind`，版本 `0.2.1`；
  - `files` 清单里的文件齐全，5 个 skill 都在；
  - 插件目录的 Markdown 和 JSON 中没有「DeepSeek Harness」；
  - 在检出目录运行 `npm test`，65/65 通过。
- **实装**：在隔离的临时 DSH 数据目录中，用上面的安装参数执行 `dsh plugin --profile web add`，从 Gitee 装上了 `0.2.1`。启动网页版后插件正常挂载，会议详情弹窗正常打开。点 16:41 的重点标记，能跨页跳到对应句子并开始播放。
- **宿主实测**：插件源码在隔离的 web profile 里用 300 句的造数据会议实测过以下场景：
  - 静默段里的标记按打点时刻播放；加载更多时视图不动；超长概要报错并保留草稿。
  - 确认框打开后，纪要被改成另一版修订，这时点「仍然重新生成」会被拒绝，并按新修订重新弹出确认。
  - 后台模拟重新分离说话人后：
    - 点跨页的出处或标记会提示，不会跳到别的句子；
    - 原先选中的高亮会清掉；
    - 按说话人筛选会清掉筛选并重新加载；
    - 命名表单打开期间换了版，保存会被拒绝、表单关闭，重新打开再保存能成功。
- **外部审查**：改动经外部模型（gpt-6.2-astra）一次整体审查和两次定向复审，发现的问题都已修复。第二次复审之后的修改只由测试和上面的实测覆盖。

未验证以下内容。条目保留「公开来源、仅登记」，`engines` 保持空要求。
- 从「发现」页刷新后经 Gitee 索引升级到 `0.2.1`；
- 在已有 `0.2.0` 数据的工作区里升级后重新生成；
- 真实飞书任务推送、真实声纹入库；
- 真实模型重新生成纪要；
- 真机录音打点；
- 本版改动在 Windows 实机上的表现。

已知限制：纪要引擎在插件拿到结果之前，会把同一负责人措辞相近的待办合并成一条。如果负责人没对上通讯录，引擎按布置任务的人判断是否同一负责人，所以布置给两个人的相近任务也可能被并成一条。这需要在引擎源码里修，本版只修了插件这一侧。

## 2026-12-04：登记 EchoMind 会议纪要 0.2.0

新增 `@local/echomind` `0.2.0`，安装来源固定到 Gitee `main` 分支上的提交 `4c6ba4c29b8d65362ac739bfeb6579cd3b101110`（合并 `wzx/echomind-p0` 的提交；插件目录内容与功能提交 `212900c` 相同），路径 `plugins/echomind`。`publishTimestamp` 为该提交的 committer 时间 `2026-12-04T07:05:26-08:00`（Unix 秒 `1796396726`）。旧版本 `0.1.1`、`0.1.0` 保留原提交，插件主页改指新提交。

- EchoMind 会议纪要 `0.2.0`：
  - 重新生成纪要或重新分离说话人时保住已推送飞书的待办，按负责人和标题合并，负责人没对上通讯录时只在能确定是同一人时合并；重新转写后按时间和音轨换算旧出处；暂存推送时对疑似重复项默认不勾选。
  - 推送与重新生成互斥，同一场会议同一时间只允许一次推送；纪要重新生成后，旧的待办确认卡拒绝推送。
  - 纪要可人工修订，带版本校验；修订过的纪要在重新生成前须用户确认。
  - 长会议逐字稿每页 200 句，支持跨页出处定位；录音重点标记持久化。
  - 会议详情弹窗重写。

### 本次实际验证

- 使用宿主 `0.2.2-rc.5` 所带官方 `parseMarketIndex` 校验完整索引（7 个插件、24 个版本），通过；`marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#4c6ba4c29b8d65362ac739bfeb6579cd3b101110&path:/plugins/echomind`；`git diff --check` 通过。校验器取自本机 `DeepSeek Harness.app` 的 `app.asar` 内 `@deepseek-ai/dsh-plugin-market-index` `0.2.2-rc.5`。
- 在禁用 Git 凭据助手、全局/系统 Git 配置和代理的临时环境中，从 Gitee 匿名检出该提交的 `plugins/echomind`，核对内容：
  - 包名 `@local/echomind`、版本 `0.2.0`；
  - `files` 清单中的文件齐全，5 个 skill 都在；
  - 插件目录的 Markdown/JSON 中没有「DeepSeek Harness」；
  - 在该检出目录运行 `npm test`，49/49 通过。
- 在隔离的临时 DSH 数据目录中，用上面的安装参数执行 `dsh plugin --profile web add`，从 Gitee 装上 `0.2.0`。启动网页版后插件正常挂载，会议详情弹窗（议题、人工修订标记、重点标记）正常打开。
- 插件源码在隔离 web profile 中用 300 句造数据会议实测过以下场景：
  - 纪要编辑：保存冲突时保留草稿、详情过期时重新生成会弹覆盖确认；
  - 跳转、筛选和翻页：连点出处时后点的生效、说话人与关键词筛选、逐字稿换版后提示并重新加载；
  - 其他：没有音频时打点仍能使用、只改一个议题时其余议题不动。
- 改动经两轮外部模型审查（gpt-6.2-sol）并修复，复审之后的修改只由测试和实测覆盖。

未验证以下内容。条目保留「公开来源、仅登记」，`engines` 保持空要求。
- 从「发现」页刷新后经 Gitee 索引升级到 `0.2.0`；
- 真实飞书任务推送；
- 真实模型重新生成纪要；
- 真机录音打点；
- Windows 实机。

## 2026-11-29：登记通用查询结果图表 0.10.3

新增 `@local/datahub-echarts` `0.10.3`，安装来源固定到 Gitee `main` 分支上的提交 `645d90b4acb3da2ec7e4957075fdb4cbe3a04690`，路径 `plugins/datahub-echarts`。`publishTimestamp` 为该提交的 committer 时间 `2026-11-29T18:30:39-08:00`（Unix 秒 `1796005839`）。旧版本 `0.10.2`、`0.10.1`、`0.10.0`、`0.7.0` 保留原提交，插件主页改指新提交。

- 通用查询结果图表 `0.10.3`：同一回合存在多个可展示表格来源、且调用 `query_result_chart` 未传或传错 `sourceCallId` 时，改为返回结构化无损 JSON 候选清单（`kind: "query-result-chart-candidates"`、`rendered: false`），不再以 `Error` 报错飘红；每个候选附带顺序号、调用 ID、工具名、查询条件摘要、已加载行数（分页时含总行数）、前 8 个列名、首行预览及是否已渲染标记，方便区分同名工具的多次查询（如多次 `sales_query_projects`）。同步对 `-0` 做归零处理并校验可选 `datasourceId` 类型。

### 本次实际验证

- 使用宿主 `0.2.2-rc.5` 所带官方 `parseMarketIndex` 校验完整索引（7 个插件、23 个版本），通过；`marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#645d90b4acb3da2ec7e4957075fdb4cbe3a04690&path:/plugins/datahub-echarts`。
- 在禁用 Git 凭据助手、全局/系统 Git 配置和代理的临时环境中，从 Gitee 匿名检出提交 `645d90b4acb3da2ec7e4957075fdb4cbe3a04690` 的 `plugins/datahub-echarts`，核对包名 `@local/datahub-echarts`、版本 `0.10.3`、`dsh.bundle.patch`、`files` 清单及 `README.md` 均齐全，确认 `results.js` 包含非报错候选清单逻辑。
- 插件源码测试：`node --check index.js core.js results.js client.js` 通过，`core.test.js`、`results.test.js`、`build/event-projection.test.js` 共 30 项全部通过，`node build/smoke.mjs` 及直接加载 `client.js` 校验候选清单不产生空卡片均通过（`export.test.js` 需要独立构建依赖，未运行）。

未验证：从「发现」页经 Gitee 安装与真模型在多表对话中的端到端调用效果。条目保留「公开来源、仅登记」，`engines` 保持空要求。

## 2026-11-26：登记问数增强 0.1.3

仅新增 `@local/datahub-query-enhance` `0.1.3`，安装来源为 `https://gitee.com/groundhogtang/shanzhi-plugin.git`，固定提交 `beac1e65a95e61472f6d3c4ea6e0c3b4d8959f51`，路径 `plugins/datahub-query-enhance`。`publishTimestamp` 使用该 GitHub 发布提交的 committer 时间（Unix 秒 `1795682304`），主页同步指向该提交；历史版本 `0.1.2`、`0.1.1` 及其他插件条目不变。

本版将可信标识与最后一条跟问的间距调整为 12px，使用细线圆圈问号，保留点击展开、收起和键盘操作。包的 DSH peer API 仍为 `>=0.2.0-0`，索引 `engines` 保持为空，不新增宿主版本限制。

### 本次实际验证

- 发布代码相对原 `main` 只涉及问数增强插件及根 README 中对应条目；32项插件测试通过，客户端重建完成，6种浏览器场景通过，包含同一尾部插槽内的 12px 间距、SVG 图标、键盘操作和窄屏布局。
- 本机桌面端已覆盖同一客户端产物，维护者确认样式能直接加载；没有验证从 Gitee 全新安装 `0.1.3`。
- 使用本机宿主 `0.2.2-rc.1` 的官方 `parseMarketIndex`、`marketInstallTarget` 校验完整索引与固定安装参数；JSON及历史条目一致性检查、`git diff --check` 通过。

本次按维护者要求先推送 GitHub 代码库与索引库，由维护者随后先同步 Gitee 代码库，再同步 Gitee 索引库。新提交在 Gitee 的匿名读取、安装和线上索引刷新尚未验证；条目继续保留「公开来源、仅登记」。

## 2026-11-25：登记 EchoMind 会议纪要 0.1.1

新增 `@local/echomind` `0.1.1`，安装来源固定到 Gitee `main` 分支上的提交 `d5fceb4e9bd74ca22b5f400dd254691b57acce91`，路径 `plugins/echomind`。`publishTimestamp` 为该提交的 committer 时间 `2026-11-25T07:20:44-08:00`（Unix 秒 `1795620044`）。旧版本 `0.1.0` 保留原提交 `602e7d51223a99e7aa6a8b48a4fa46a806ba05f9`，插件主页改指新提交。

- EchoMind 会议纪要 `0.1.1`：`transcriberManager` 自动探测并校验本机独立版 `EchoMind.app/Contents/Resources/models`、`~/Applications/EchoMind.app/Contents/Resources/models` 及 `com.evanbyte.echomind/models`（Windows 同步兼容）中已就绪的 4 个离线语音模型，已安装独立版 EchoMind 的电脑无需重新从 GitHub 下载，彻底解决旧版 `EchoMind.app` 附带 `echomind-transcribe` 下载 2026-11-19 上游新版 CAM++ 模型触发 SHA-256 校验失败的问题；`binaryManager` 同步支持 `~/Applications/EchoMind.app` 查找。

### 本次实际验证

- 使用宿主 `0.2.2-rc.5` 所带官方 `parseMarketIndex` 校验完整索引（7个插件、21个版本），通过；`marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#d5fceb4e9bd74ca22b5f400dd254691b57acce91&path:/plugins/echomind`。
- 插件源码测试：`node --check client.js && npm test` 24/24 通过（含空白/3/4/哈希不匹配 DSH 模型目录自动回退复用 `EchoMind.app/Contents/Resources/models` 的单测）。
- 真机探针验证：在空白临时 DSH 数据目录下，直接调用本机打包的 `EchoMind.app/Contents/MacOS/echomind-transcribe`，`checkModels()` 自动识别并复用 `EchoMind.app/Contents/Resources/models`，返回 `ready: true, downloadBytes: 0, modelsCount: 4`。

未验证：Gitee 镜像同步至 `d5fceb4` 后的匿名拉取、同事电脑从「发现」页更新至 `0.1.1` 及无独立版 `EchoMind.app` 环境的镜像安装。条目保留「公开来源、仅登记」，`engines` 保持空要求。

## 2026-11-25：登记 EchoMind 会议纪要 0.1.0

新增插件 `@local/echomind` `0.1.0`（图标 `icons/echomind.svg`），安装来源固定到 Gitee `main` 分支上的提交 `602e7d51223a99e7aa6a8b48a4fa46a806ba05f9`，路径 `plugins/echomind`。`publishTimestamp` 为该提交的 committer 时间 `2026-11-25T02:11:47-08:00`（Unix 秒 `1795601507`）。

- EchoMind 会议纪要 `0.1.0`：通过飞书浏览器 PKCE 授权连接 EchoMind（支持多账户、可吊销）；本机双轨实时录音（全局浮条与侧栏入口）、离线转写与声纹识别（音频与逐字稿不出本机）、内置零依赖确定性纪要引擎与时间轴双轨原声回放、对话尾部交互卡片（含待办确认推送飞书任务，推送/声纹/公司管理物理隔离在 RPC 上）及 DataHub「会议纪要」知识库同步；内置 5 个业务 skill。

### 本次实际验证

- 使用宿主 `0.2.2-rc.5` 所带官方 `parseMarketIndex` 校验完整索引（7个插件、20个版本），通过；`marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#602e7d51223a99e7aa6a8b48a4fa46a806ba05f9&path:/plugins/echomind`。
- 核对提交 `602e7d51223a99e7aa6a8b48a4fa46a806ba05f9` 的 `plugins/echomind/package.json`：包名 `@local/echomind`、版本 `0.1.0`、`files` 清单全部文件齐全、`skills`（5 个）齐全、`exports` 含 `./icon`，且插件目录里没有「DeepSeek Harness」。
- 插件源码测试：`node --check client.js && npm test` 23/23 通过（含真实 DSH `tool/result` 嵌套格式与 `TurnTail` `turn.data.get("echomind")` 投影单测、RPC 接缝单测、Strict Cordis Proxy 单测、无损 JSON 单测、Skill 契约单测）。
- 本机桌面端实测：飞书 OAuth 登录、声纹查询、双轨录音、4/4 离线语音模型就绪、本机离线转写、声纹匹配、纪要生成与 DataHub 知识库同步已走通（`602e7d5` 同时修复了对话尾部待办确认卡片未渲染的 `TurnTail` 投影缺陷）。

未验证：Gitee 镜像 `groundhogtang/shanzhi-plugin` 同步至 `602e7d5` 后的匿名拉取、从「发现」页经 Gitee 首次安装与 Pages 线上生效后的拉取。条目保留「公开来源、仅登记」，`engines` 保持空要求。

## 2026-11-25：登记履约无忧 0.4.0

新增 `@local/contract-sure` `0.4.0`，安装来源固定到 Gitee `main` / `wzx/contract-sure` 分支上的提交 `8b77f0f702d8b07afc1e6283d1a709ea47d3ad70`（合并 `wzx/contract-auto-no` 的提交；插件目录内容与功能提交 `30a1d31` 相同），路径 `plugins/contract-sure`。`publishTimestamp` 为该提交的 committer 时间 `2026-11-25T01:38:51-08:00`（Unix 秒 `1795599531`）。旧版本 `0.3.1`、`0.3.0`、`0.2.1`、`0.2.0` 保留原提交，插件主页改指新提交。

- 履约无忧 `0.4.0`：合同识别核对卡显示预计合同编号（前缀-年份-序号，按签约日期的年份），纸质合同上的编号作为「原合同编号」保存；入库前预演资金流水和发票的匹配，显示拆单和顺带调整的合同；户名疑似同一家时由用户在卡片上确认；入库后显示最终编号和匹配结果。
- 需要履约系统升级到支持合同自动编号和户名先到先配的版本（提交 `78575f6`，已于同日部署到 132，生产库迁移已执行，匹配规则仍为旧规则，由管理员核对对比报告后切换）。

### 本次实际验证

- 使用宿主 `0.2.2-rc.5` 所带官方 `parseMarketIndex` 校验完整索引（6个插件、19个版本），通过；`marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#8b77f0f702d8b07afc1e6283d1a709ea47d3ad70&path:/plugins/contract-sure`。
- 在禁用 Git 凭据助手、全局/系统 Git 配置和代理的临时环境中，从 Gitee 匿名拉取该提交，核对包名、版本 `0.4.0`、`files` 清单里的文件都在、5 个 skill 都在，插件目录里没有「DeepSeek Harness」。
- 插件源码测试：履约无忧 102 项全部通过（合并后在 `main` 上复跑）。履约系统后端 113 项测试通过，网页 lint 与构建通过。
- 履约系统部署后：后端正常启动，网页为新构建，新接口未登录时返回 401；登录后的页面未在线上验证。

未验证：从「发现」页经 Gitee 安装；真模型的调用效果；线上登录后的核对卡流程。条目保留「公开来源、仅登记」，`engines` 保持空要求。

## 2026-11-25：登记问数图表 0.10.2、销售管理 0.3.1

新增 `@local/datahub-echarts` `0.10.2` 和 `@local/salesforge` `0.3.1`，安装来源固定到 Gitee `main` / `wzx/contract-sure` 分支上的同一提交 `2198ed52818d57ed499630516fd641cabfd92d09`，路径分别是 `plugins/datahub-echarts`、`plugins/salesforge`。`publishTimestamp` 为该提交的 committer 时间 `2026-11-25T00:33:23-08:00`（Unix 秒 `1795595603`）。旧版本保留原提交，两个插件主页改指新提交。

这一版修的是几台电脑上反复出现的三种工具调用报错：

- 问数图表 `0.10.2`：结果来自销售管理等非 DataHub 工具时，图表卡片不再输出值为 undefined 的 `datasourceId`，宿主不再报「value is not lossless JSON」。
- 问数图表 `0.10.2`：模型填错 `sourceCallId` 时，本轮只有一个表格来源就直接用它；有多个来源时，报错里列出可选的调用 ID，模型可以照着重试。
- 销售管理 `0.3.1`：`sales_query_projects` 汇总时也能按客户、渠道、预计签约日期和跟进天数筛选（扫描列表后在本地汇总），不再报「只能在 mode="list" 时使用」；排序和分页参数仍只用于列表。

### 本次实际验证

- 使用宿主 `0.2.2-rc.5` 所带官方 `parseMarketIndex` 校验完整索引（6个插件、18个版本），通过；`marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#2198ed52818d57ed499630516fd641cabfd92d09&path:/plugins/salesforge`（图表同理）。
- 在禁用 Git 凭据助手、全局/系统 Git 配置和代理的临时环境中，从 Gitee 匿名拉取该提交，核对两个包的包名和版本（`0.10.2`、`0.3.1`），以及两处修复都在源码里。
- 插件源码测试：销售管理 102 项全部通过；问数图表 `results`、`core`、`event-projection` 共 29 项通过（`export.test.js` 需要打包依赖，未运行）。新增测试按宿主的规则检查非 DataHub 来源的图表输出是无损 JSON。
- 在临时 profile 的宿主 web 端实测：本地模拟模型先查项目列表，再故意用编造的 `sourceCallId` 调 `query_result_chart`，表格卡片正常显示 3 行 13 列；再按 2026-11 的预计签约日期汇总，返回 2 个项目、合计 230.5 万元，没有报错。

未验证：从「发现」页经 Gitee 安装；真模型的调用效果。条目保留「公开来源、仅登记」，`engines` 保持空要求。

## 2026-11-25：登记销售管理 0.3.0

新增 `@local/salesforge` `0.3.0`，安装来源固定到 Gitee `main` / `wzx/contract-sure` 分支上的同一提交 `9c415cfcdf09685a5a3b3d4ff7e370d85a34f7e4`，路径 `plugins/salesforge`。`publishTimestamp` 为该提交的 committer 时间 `2026-11-24T23:28:55-08:00`（Unix 秒 `1795591735`）。旧版本 `0.2.0`、`0.1.0` 保留原提交，插件主页改指新提交。

- 销售管理 0.3.0：在对话里新建、修改客户、渠道（含联系人、部门）、项目（含梳理记录、项目分析）、日报、周计划、周报和销售目标，以用户本人的名义写入，权限和网页一样；删除和移交负责人只显示确认卡片，用户点「确认删除」「确认移交」后才执行。写日报、周报照用户原话，只改错别字。新增 skill `salesforge-edit-data`，共 6 个。
- 需要销售管理系统允许插件令牌维护业务数据（提交 `2b39685e`，与本次插件同日部署到 132）；系统管理（用户、角色、部门、配置、产品）和「生成周报」仍不能通过插件写。

### 本次实际验证

- 使用宿主 `0.2.2-rc.5` 所带官方 `parseMarketIndex` 校验完整索引（6个插件、16个版本），通过；`marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#9c415cfcdf09685a5a3b3d4ff7e370d85a34f7e4&path:/plugins/salesforge`。
- 在禁用 Git 凭据助手、全局/系统 Git 配置和代理的临时环境中，从 Gitee 匿名拉取该提交，核对包名、版本 `0.3.0`、`files` 含 `skills`、`write-tools.js`、`args.js`，`exports` 含 `./icon`，6 个 skill 都在，插件目录里没有「DeepSeek Harness」。
- 插件源码测试：销售管理 102 项全部通过；销售管理系统后端 139 项测试通过。
- 在临时 profile 的宿主 web 端实测：本地模拟模型调用 `sales_delete` 后显示「删除 1 条日报」确认卡，确认前模拟后端没有收到删除请求，点「确认删除」后才删除，卡片变为「已删除」，刷新后保持；调用 `sales_save_work_report` 改拜访人，按整条记录写回。

未验证：从「发现」页经 Gitee 安装；真模型的调用效果。条目保留「公开来源、仅登记」，`engines` 保持空要求。

## 2026-11-25：登记问知文档 0.3.1、问数增强 0.1.2

新增 `@local/datahub-knowledge-docs` `0.3.1` 和 `@local/datahub-query-enhance` `0.1.2`，安装来源固定到 Gitee `main` / `wzx/contract-sure` 分支上的同一提交 `0f519ecfb343df1ee558e7a30f523bb07853edc1`，路径分别是 `plugins/datahub-knowledge-docs`、`plugins/datahub-query-enhance`。`publishTimestamp` 为该提交的 committer 时间 `2026-11-24T22:34:03-08:00`（Unix 秒 `1795588443`）。旧版本（`0.3.0`、`0.2.0`、`0.1.1`）保留原提交，两个插件主页改指新提交。

- 问知文档 `0.3.1`：`peerDependencies` 中 3 个 `@deepseek-ai/dsh-*` 依赖从精确版本 `"0.2.2-rc.1"` 放宽为 `">=0.2.0-0"`，并补充 `peerDependenciesMeta` (`optional: true`)，解决 DSH `0.2.2-rc.5` 安装被版本校验拦截的问题。
- 问数增强 `0.1.2`：`peerDependencies` 中 `@deepseek-ai/dsh-llm` 从精确版本 `"0.2.2-rc.1"` 放宽为 `">=0.2.0-0"`，并补充 `peerDependenciesMeta` (`optional: true`)。

### 本次实际验证

- 使用宿主 `0.2.2-rc.5` 所带官方 `parseMarketIndex` 校验完整索引（6个插件、15个版本），通过；`marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#0f519ecfb343df1ee558e7a30f523bb07853edc1&path:/plugins/datahub-knowledge-docs` 和 `…&path:/plugins/datahub-query-enhance`。
- 在禁用 Git 凭据助手、全局/系统 Git 配置和代理的临时环境中，从 Gitee 匿名拉取该提交，核对两个包的包名、版本（`0.3.1`、`0.1.2`）、`peerDependencies` 为 `>=0.2.0-0` 与 `peerDependenciesMeta` 可选声明。
- 插件源码测试：问知文档 52 项通过；问数增强 30 项通过、2 项跳过（需未压缩宿主 asar）。
- 在隔离临时 `DSH_HOME` 中使用本机 DSH `0.2.2-rc.5` CLI 对全部 6 个插件打包并执行 `dsh plugin add`，全部安装通过且无 peer 警告。

未验证：从「发现」页经 Gitee 安装以及真实 DataHub 问知/问数 MCP 运行链路。条目保留「公开来源、仅登记」，`engines` 保持空要求。

## 2026-11-25：登记履约无忧 0.3.1、销售管理 0.2.0

新增 `@local/contract-sure` `0.3.1` 和 `@local/salesforge` `0.2.0`，安装来源固定到 Gitee `wzx/contract-sure` 分支上的同一提交 `3e42acdbc2b692f4cba36c747ae7e5dd962cde79`，路径分别是 `plugins/contract-sure`、`plugins/salesforge`。`publishTimestamp` 为该提交的 committer 时间 `2026-11-24T22:28:01-08:00`（Unix 秒 `1795588081`）。旧版本保留原提交，两个插件主页改指新提交。目录简介去掉了「DeepSeek Harness」，只写小智办公。

- 销售管理 0.2.0：新增 `sales_draft_work_report`，在对话里生成「工作日报草稿」卡片，用户核对后点「提交日报」才新建日报；需要销售管理系统允许插件令牌新建日报（与本次插件同日部署）。
- 履约无忧 0.3.1：签订日期识别规则补全，核对卡把空的签订日期标红并提示签字页识别结果。
- 两个插件里的「DeepSeek Harness」改为「小智办公」，授权时登记的客户端名称变成「小智办公 · 履约无忧」「小智办公 · 销售管理」。

### 本次实际验证

- 使用宿主 `0.2.2-rc.5` 所带官方 `parseMarketIndex` 校验完整索引（6个插件、13个版本），通过；`marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#3e42acdbc2b692f4cba36c747ae7e5dd962cde79&path:/plugins/contract-sure` 和 `…&path:/plugins/salesforge`。
- 在禁用 Git 凭据助手、系统 Git 配置和代理的临时环境中，从 Gitee 匿名拉取该提交，核对两个包的包名、版本（`0.3.1`、`0.2.0`）、`files` 含 `skills`、`exports` 含 `./icon`，两个插件目录里没有「DeepSeek Harness」。
- 插件源码测试：履约无忧 96 项、销售管理 89 项全部通过。
- 销售管理 0.2.0 在临时 profile 的宿主 web 端实测：本地模拟模型调用 `sales_draft_work_report`，卡片显示、改拜访人和总结、点「提交日报」写入本地模拟的销售后端，刷新后卡片仍显示已提交的内容；宿主重启后旧草稿提示失效；暗色主题正常。

未验证：从「发现」页经 Gitee 安装；真模型的调用效果。条目保留「公开来源、仅登记」，`engines` 保持空要求。

## 2026-11-25：登记履约无忧 0.3.0、销售管理 0.1.0

新增 `@local/contract-sure` `0.3.0` 和新插件 `@local/salesforge` `0.1.0`，安装来源固定到 Gitee `wzx/contract-sure` 分支上的同一提交 `2e588c7302283dcacedceff32a162213aa224210`，路径分别是 `plugins/contract-sure`、`plugins/salesforge`。`publishTimestamp` 为该提交的 committer 时间 `2026-11-24T20:14:51-08:00`（Unix 秒 `1795580091`）。履约无忧的 `0.2.1`、`0.2.0` 保留原提交，插件主页改指新提交。`icons/contract-sure.svg` 换成插件里的新图标，新增 `icons/salesforge.svg`。

- 履约无忧 0.3.0：插件页「试试这样问」改成渐变背景加毛玻璃卡片的面板，换了新图标；内置 5 个 skill（导入并分析合同、回款节点跟进、三流核对、履约月报、合同风险排查）。
- 销售管理 0.1.0：浏览器授权连接 SalesForge 销售管理系统，令牌只读；8 个只读工具查询客户、渠道、项目与金额汇总、看板、日报周报和销售目标；内置 5 个 skill（查数据、项目分析、目标完成追踪、客户跟进提醒、周报复盘）。销售管理系统已于北京时间2026-11-25中午部署支持插件授权的版本。

### 本次实际验证

- 使用 DeepSeek Harness `0.2.2-rc.5` 所带官方 `parseMarketIndex` 校验完整索引（6个插件、11个版本），通过；`marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#2e588c7302283dcacedceff32a162213aa224210&path:/plugins/contract-sure` 和 `…&path:/plugins/salesforge`。
- 在禁用 Git 凭据助手、系统 Git 配置和代理的临时环境中，从 Gitee 匿名拉取该提交，核对两个包的包名、版本、`files` 含 `skills`、`exports` 含 `./icon`。
- 插件源码测试：履约无忧 93 项、销售管理 85 项全部通过。
- 线上销售管理系统 `plugin-authorize/start` 返回200，确认页地址正确。

未验证：从「发现」页经 Gitee 安装；真模型按描述自动加载 skill。条目保留「公开来源、仅登记」，`engines` 保持空要求。

## 2026-11-24：登记履约无忧 0.2.1

新增 `@local/contract-sure` `0.2.1`，安装来源固定到 Gitee `wzx/contract-sure` 分支上的提交 `1f279d26dc71aa7860b9250b610a24e624846882`，路径 `plugins/contract-sure`。`publishTimestamp` 为该提交的 committer 时间 `2026-11-24T17:32:40-08:00`（Unix 秒 `1795570360`）。`0.2.0` 保留原提交，插件主页改指 `0.2.1` 的源码。

这个版本只修了一个问题：设置页的「测试连接」原来测的是已保存的服务器地址，现在测输入框里填的地址，不用先保存。地址缺少 `/api/v1`、服务器连不上、履约系统未升级时，分别给出对应提示。

### 本次实际验证

- 使用 DeepSeek Harness `0.2.2-rc.5` 所带官方 `parseMarketIndex` 校验完整索引（5个插件、9个版本），通过；`marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#1f279d26dc71aa7860b9250b610a24e624846882&path:/plugins/contract-sure`。
- 在禁用 Git 凭据助手、全局/系统 Git 配置和代理的临时环境中，从 Gitee 匿名拉取该提交，核对包名、版本 `0.2.1`、`dsh.bundle.patch` 和 README 可读。
- 插件源码测试 80 项通过。
- 用插件里的真实代码和真实网络测「测试连接」（配置和凭据放在临时目录，不碰本机插件配置）：线上履约系统的 7003 和 7004 地址测试通过；漏写 `/api/v1`、本机已关闭的地址、格式不对的地址，都给出对应的失败提示。

未验证：从「发现」页经 Gitee 安装。条目保留「公开来源、仅登记」，`engines` 保持空要求。

线上履约系统已于北京时间2026-11-25上午部署支持插件授权的版本。`0.2.0` 那一节未验证的「连接线上履约系统」，之后在本机桌面端用本地打包的插件（除 `package.json` 里的版本号外，与 `0.2.0` 提交的源码逐字相同）完成了浏览器授权并正常使用；这次安装不是经「发现」页进行的。

## 2026-11-24：登记履约无忧 0.2.0

新增 `@local/contract-sure` `0.2.0`，安装来源固定到 Gitee `wzx/contract-sure` 分支上的提交 `1fb95aaaef785bc6fcf1c193159190b7cdf43980`，路径 `plugins/contract-sure`。`publishTimestamp` 为该提交的 committer 时间 `2026-11-24T05:56:09-08:00`（Unix 秒 `1795528569`）。此前本地准备过的 `0.1.0` 登记从未推送，也不再登记：旧版在插件里收账号密码换令牌，且有工具输出导致调用失败的问题。

这个版本改为浏览器授权连接履约系统账户，需要履约系统升级到支持插件授权的版本；履约系统未升级时，插件会提示联系管理员。

### 本次实际验证

- 使用 DeepSeek Harness `0.2.2-rc.5` 所带官方 `parseMarketIndex` 校验完整索引（5个插件、8个版本），通过；`marketInstallTarget` 生成的安装参数为 `git+https://gitee.com/groundhogtang/shanzhi-plugin.git#1fb95aaaef785bc6fcf1c193159190b7cdf43980&path:/plugins/contract-sure`。
- 在禁用 Git 凭据助手、全局/系统 Git 配置和代理的临时环境中，从 Gitee 匿名拉取该提交，核对包名、版本 `0.2.0`、`dsh.bundle.patch` 和 README 可读。
- 插件源码测试 79 项通过。
- 在本机 DeepSeek Harness `0.2.2-rc.5` 桌面端用同一份源码打包安装，连接本机启动的新版履约系统，走通浏览器授权并由插件以新令牌调用履约系统。多账户切换、断开吊销只在插件单元测试和后端接口脚本中验证。

未验证：从「发现」页经 Gitee 安装，以及连接线上履约系统（线上尚未部署插件授权版本）。因此条目保留「公开来源、仅登记」，`engines` 保持空要求。

## 2026-11-16：迁移 Gitee 安装来源

源码及安装仓库切换到 [shanzhi-plugin](https://gitee.com/groundhogtang/shanzhi-plugin)。索引仍为4个插件、7个固定版本，发布入口和同源图标保持在现有 GitHub Pages。4个当前版本固定到已核实的 Gitee 快照 `3812bef12ef4977a1dff74c68c51b0f306810000`，其 Git committer 时间为 `2026-11-16T15:44:43+08:00`，Unix 秒为 `1794815083`。

### 当前版本来源

全部版本的安装仓库均为 `https://gitee.com/groundhogtang/shanzhi-plugin.git`。

| 插件 | 版本 | 固定提交 | 插件路径 |
|---|---|---|---|
| 通用查询结果图表 | `0.10.1` | `3812bef12ef4977a1dff74c68c51b0f306810000` | `plugins/datahub-echarts` |
| 通用查询结果图表 | `0.10.0` | `a60434dbbf2ccfc2e0557bbf2e3559eb9f75cd64` | `plugins/datahub-echarts` |
| 通用查询结果图表 | `0.7.0` | `d518a11df256cf6062acbd42cb2cad4d7f363daf` | `plugins/datahub-echarts` |
| 问知文档 | `0.3.0` | `3812bef12ef4977a1dff74c68c51b0f306810000` | `plugins/datahub-knowledge-docs` |
| 问知文档 | `0.2.0` | `dc0f6d1bf549da82c695fbd138688b809507ca08` | `plugins/datahub-knowledge-docs` |
| 问数增强 | `0.1.1` | `3812bef12ef4977a1dff74c68c51b0f306810000` | `plugins/datahub-query-enhance` |
| 公文全流程处理专家 | `2.15.0-local.3` | `3812bef12ef4977a1dff74c68c51b0f306810000` | `plugins/gongwen` |

此次按维护者确认，4个当前版本沿用源码包清单版本号，但更换为更新的源码快照；其中包含图表表头和数据居中修复及插件说明更新。它们的 `publishTimestamp` 改为当前快照的提交时间，表示此次登记的源码快照时间，不表示首次版本发布或 npm 发布时间。3个历史版本的提交和时间保持不变。此为同版本重新固定来源的例外；后续代码发布应提高插件版本号并新增索引版本。已安装用户不会自动更新，且不能仅靠版本号识别此次变化。

### 本次实际验证

- 使用本机 DeepSeek Harness `0.2.2-rc.1` 所带官方 `parseMarketIndex` 校验完整索引，通过；通过 `marketInstallTarget` 核对全部7个固定 Git 安装参数，仓库、提交和 `path:` 子目录均匹配。
- 在禁用 Git 凭据助手、全局/系统 Git 配置和代理的临时环境中，从 Gitee 成功匿名克隆完整仓库。
- 从该 Gitee 克隆逐项读取7个版本的 `package.json`，核对包名、版本、`dsh.bundle.patch` 指向的组合配置和运行入口文件；4个当前版本的 README 文件均可从固定提交读取。
- 核对4个当前版本的提交时间为 `1794815083`；3个历史版本的提交和时间与迁移前索引一致。
- 核对分类、标签及本地图标路径；`git diff --check` 通过。

本次未运行插件源码测试、未执行宿主安装与启用，也未验证宿主详情界面的实际读取、生产 MCP、Python 公文处理或 CSV/XLSX 导出。因此全部条目继续保留「公开来源、仅登记」，兼容性要求沿用原包声明。下方118项通过、2项跳过属于上一轮快照的历史记录，不代表当前 Gitee 快照的测试结果。

### 发布边界

发布入口保持为 <https://shanzhi-digital.github.io/shanzhi-plugin-index/index.json>。本轮验证覆盖索引及 Gitee 来源；Pages 发布验收需在推送后完成。发布后需要等待 Pages 更新，核对线上 JSON、同源图标和宿主发现列表。Host 及 CDN 有独立缓存，旧 jsDelivr 分支地址可能保留旧内容。用户仍需能够访问索引站点；插件安装和源码详情改从 Gitee 读取，具体网络及宿主行为以实际安装验证为准。

## 上一轮同步记录：GitHub 快照 `47c8446`

同步日期：2026-11-16。当时源码仓库为 GitHub 的 `shanzhi-digital/shanzhi-plugin`，核对快照为 `47c8446a2f910a9edb55f96ebf687b1d534a59b3`。逐一核对全部4个 `plugins/*/package.json`、组合配置、入口和公开资料，登记4个插件、7个固定版本。

当时4个当前版本的来源提交分别为：图表 `0.10.1` 对应 `47c8446a2f910a9edb55f96ebf687b1d534a59b3`，问知 `0.3.0` 对应 `5141b1486fa1d3493d5083eea96304b24789a9c3`，问数增强 `0.1.1` 对应 `95200f5ac4996c54d76ba4640ecd6d86fb4acfbc`，公文 `2.15.0-local.3` 对应 `2fa149ae8b92b909ae67d41138e8555e1cf28fc2`。时间使用当时对应提交的 Git committer 时间。

公文插件作者保留为 Jose AI，标为「善治适配」，与三项善治自研插件区分。它仍需 Python 3.10+、python-docx、pydantic、PyYAML 等依赖；索引登记不自动安装这些依赖。三个图标来自 `47c8446` 快照中对应插件的 `icon.svg`，遵循源码仓库 MIT 许可；版权见源码插件各自 LICENSE。本次迁移沿用这些图标。

### 历史检查与测试结果

- 官方格式1校验器验证完整索引，按 SemVer 排序并核对每个版本生成的固定 Git 安装参数。
- 核对每个登记版本实际的包名、版本、`dsh.bundle.patch`、组合行和运行入口。
- 图表源码测试：`core.test.js`、`results.test.js`、`build/event-projection.test.js`，28项通过。
- 问知文档源码测试：`results.test.js`、`event-projection.test.js`、`host-bridge.test.js`、`original-preview.test.js`，52项通过。
- 问数增强源码测试：`trust.test.js`、`host-bridge.test.js`、`event-projection.test.js`，30项通过、2项跳过；跳过项需要指定 `DSH_APP_ASAR` 对应宿主归档。
- 公文 DSH 桥接测试：`dsh/index.test.js`，8项通过，测试使用模拟工具和子进程，不会处理真实业务文档。

上述历史源码测试合计118项通过、2项跳过。当时没有进行完整宿主安装、真实 MCP 查询、Python 公文处理、浏览器交互或 CSV/XLSX 导出全链路验证。

当时图表包清单为 `0.10.1`，其插件 README 开头仍写 `0.10.0`；根 README 的插件清单也未列出问知文档和公文。同步以真实包清单和固定源码为准。当前 Gitee 快照已包含后续插件说明更新。
