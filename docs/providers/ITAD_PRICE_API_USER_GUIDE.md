# ITAD 价格 API：条款与配置指南

- **状态**：说明文档；PDM-Core 当前尚无可运行的 ITAD 价格适配器。
- **适用范围**：未来个人自托管 PDM 实例的愿望单价格查询。
- **不适用范围**：Steam 永久免费入库检测、Steam 账号同步、ITAD Waitlist/Collection 同步。
- **核对日期**：2026-12-14（北京时间）。ITAD 条款可能变化；实际使用前请重新阅读官方页面。

## 1. 使用前先确认条款

ITAD 官方 API 文档目前说明：

- 私人个人用途可以使用 API；超出个人用途的私有使用需要联系 ITAD。
- 不得制作可能与 ITAD 或其项目构成竞争的应用，也不得用 API 直接或间接帮助其竞争者。
- 不得改动 API 提供的数据；可以选取部分数据并与自己的数据结合。
- 应提及或链接 IsThereAnyDeal；不得让用户误以为 PDM 与 ITAD 有隶属关系。
- API 有请求限制，应实现缓存；遇到 429 应遵守响应中的 Retry-After，不得绕过限流。

官方条款：[IsThereAnyDeal API 文档与 Terms of Service](https://docs.isthereanydeal.com/)

PDM 是游戏优惠监测工具，因此即使是个人自用，“是否构成竞争性应用”也不能仅凭 PDM 自己判断。确认之前，PDM 将该能力保持为 **pending**，不启用生产请求或自动提醒。如果你不确定自己的用途是否符合条款，请先通过 ITAD 官方渠道询问，并保留答复。

PDM 与 IsThereAnyDeal 无关联，也未获得其认可。使用 ITAD API 不代表 ITAD 对 PDM 的背书。

## 2. PDM 使用 ITAD 的边界

- **永久免费入库**：继续由独立审查后的 SteamDB 流程负责。ITAD 价格查询不作为永久免费入库证据。
- **价格查询**：计划用 ITAD 查询用户现有 PDM 愿望单中的游戏，并显示当前低价、历史低价、商店和 ITAD 链接。
- **Steam 账号**：价格查询以 Steam App ID 查询游戏映射，不要求把 Steam 账号导入 ITAD，也不需要同步 ITAD Waitlist。
- **地区**：查询必须显式设置国家/地区，例如中国区 CN；不得按运行机器的出口 IP 猜测地区。
- **数据缺失**：API 未返回某个游戏时，标为“未知/暂不可用”，不能解释为免费或无价格。
- **原始值与链接**：展示价格时保留 API 返回的货币、地区及 ITAD 商店链接，不移除或改写链接中的标记参数。
- **个人数据**：真实愿望单、API Key、API 原始响应不得提交到公共仓库、Issue、日志或示例文件。

## 3. 注册应用并取得 API Key

只有在确认自己的使用范围符合 ITAD 条款后，才继续以下步骤。

1. 登录 [IsThereAnyDeal](https://isthereanydeal.com/)。
2. 打开 [My Apps](https://isthereanydeal.com/apps/) 页面并选择注册应用。
3. 应用名称可填写 **PDM Personal Price Monitor**，用途可说明为“个人自托管的 Steam 愿望单价格查询与提醒”。不要把它描述为 ITAD 官方应用。
4. 注册后复制该应用生成的 API Key。不要把 Key 发到聊天、公开仓库或截图中。
5. 价格查询端点使用 API Key 认证。只为价格查询无需为了本流程导入 Steam 账号；不要额外申请或使用 OAuth 权限。

应用注册页面和 API 权限可能随 ITAD 调整；以当前页面和官方文档为准。

## 4. 保存 API Key

**不要**把 API Key 写入：

- PDM-Core 公共仓库或任何公开仓库；
- JSON 配置、示例配置、命令行参数、日志、Issue 或提交记录；
- 浏览器端代码或会发送给浏览器的配置。

待 PDM 发布可运行的自托管版本后，按该版本的部署说明，把 Key 保存为**私有运行仓库/运行环境的 Secret**，名称为 ITAD_API_KEY。如果只运行一次本地探针，可在当前 PowerShell 窗口通过安全输入写入进程环境变量，运行后立即清除。不要使用永久的 Windows 用户级明文环境变量保存 Key。

> 当前 PDM-Core 只有项目说明文件，尚未提供生产适配器、GitHub Actions 工作流或可供配置 Secret 的实例。因此本节是后续自托管版本的操作要求，不表示现在已经可以在 PDM-Core 中启动定时查询。

## 5. 查询流程说明

未来适配器预计执行只读查询：

1. 从**私有 PDM 愿望单快照**取得 Steam App ID。
2. 使用 Steam 商店 ID 61，通过 POST /lookup/id/shop/61/v1 将 app/<Steam App ID> 映射到 ITAD Game UUID。
3. 将 UUID 分批传给 POST /games/overview/v2；每批不超过 200 个。显式设置 country，并按需要关闭优惠券价格，例如 vouchers=false。
4. 保留当前最佳价格、历史低价、商店信息、时间戳和 ITAD 提供的商品/商店链接。
5. 对未映射、未返回、错误、限流或响应不完整的条目记录明确状态；不把错误转换成空价格列表，不覆盖最后一次有效状态。
6. 依据 ITAD 的缓存及限流要求控制请求频率。收到 429 时遵守 Retry-After，不重试轰炸。

详细端点参数、授权方式和响应结构以 [ITAD 官方 API 文档](https://docs.isthereanydeal.com/)为准。

## 6. 本地检查与结果解释

如果某个 PDM 版本附带人工探针，先按该版本的 README 操作，再按以下方式理解结果：

- **mapped**：Steam App ID 找到了 ITAD Game UUID；这只说明身份映射成功，不代表已有价格。
- **available**：响应包含可展示的当前价格；仍需检查地区、货币、商店和来源时间戳。
- **no_current_price**：游戏有 overview 响应，但当前价格字段为空；不能当成免费入库。
- **unavailable** 或 **OVERVIEW_ID_NOT_RETURNED**：响应未覆盖该游戏；保持未知，不触发优惠提醒。
- **coverage=partial**：本次结果不完整。不得将其当作全量成功或据此重置基准。
- API 响应中的时间戳应原样保留。时间戳较旧不一定能单独证明价格已经失效；在上游时间戳语义和刷新周期未确认前，不应把抓取时间冒充成来源更新时间。

任何人工探针都只是可行性验证，不会自动批准 Provider、开启生产网络或建立定时任务。

## 7. 故障排查

| 现象 | 检查与处理 |
|---|---|
| 401 / 403 | 检查 Key 是否正确、是否使用 API Key Header、应用是否具备相应端点权限；不要换用未批准的凭据。 |
| 429 | 停止请求，等待响应的 Retry-After 秒数；检查缓存与批次，勿绕过限流。 |
| 游戏未映射 | 保留 Steam App ID 并标为未知；不要靠名称猜测后写入正式映射。 |
| overview 未返回某 UUID | 将该条标为部分/未知；不要解释为没有价格或免费。 |
| 地区或货币不符 | 检查显式设置的国家/地区；不要自行换算后覆盖 API 原值。 |
| Key 曾出现在日志/仓库 | 立即在 ITAD 应用页面轮换/撤销 Key，再检查仓库历史和日志。 |

## 8. 官方链接

- [ITAD API 文档（认证、条款、速率限制与端点）](https://docs.isthereanydeal.com/)
- [ITAD 应用注册页面](https://isthereanydeal.com/apps/)
- [ITAD 隐私政策](https://isthereanydeal.com/legal/privacy/)
