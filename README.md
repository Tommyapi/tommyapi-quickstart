# tommyapi-quickstart

**一条命令把 Claude Code / Codex CLI 配到 TommyAPI（大模型 API 中转站），Cursor / Cline / Cherry Studio 等 OpenAI 兼容客户端附带填写指引。**
One command to point Claude Code and Codex CLI at TommyAPI, an LLM API relay (Anthropic base url + OpenAI-compatible endpoint). Setup notes for Cursor, Cline, Roo Code, Cherry Studio and Open WebUI included.

[先算一条消息多少钱](https://tommyapi.com/start/workbuddy/?utm_source=github&utm_medium=referral&utm_campaign=first_call&utm_content=quickstart_cost#fees)，改输入、输出和预算，不用登录，也不用填 Key。新账号没有赠送额度。实际发消息可能扣费。 [401 或 403 排查](#401-和-403-怎么查)

## 用 WorkBuddy 试一张采购单

100 个纸盒，甲报价 9.60 元另加运费，乙 10 元包邮却要买 120 个，丙只报了 9.30 元。丙的运费报到多少，你会改选甲？

[下载采购比价表（Excel）](https://tommyapi.com/examples/quote-sheet/quote-compare.xlsx?utm_source=github&utm_medium=referral&utm_campaign=wb_sheet&utm_content=quickstart_sheet)。甲的运费是 80 元，丙要是散卖，运费到 110 元两家打平。把丙的每箱件数 D13 改成 24，就算包邮也得多付 76 元。第二张是空表，能比六家，不用注册。

[拿两轮练习题和答案](https://tommyapi.com/examples/quote-check/workbuddy-zh.txt?utm_source=github&utm_medium=referral&utm_campaign=wb_reconcile&utm_content=quickstart_case)。把题目复制到对话里就能试，不用装技能。下载不用注册，模型对话按你选的服务计费。

经常要比价，可以[下载比价技能 ZIP](https://tommyapi.com/examples/quote-check/quote-check.zip?utm_source=github&utm_medium=referral&utm_campaign=wb_reconcile&utm_content=quickstart_zip)（[先读技能原文](skills/quote-check/SKILL.md)）。在 WorkBuddy 桌面端点「技能 → 添加技能 → 上传技能」，选 `quote-check.zip`。不用跑下方的安装命令。

拿模拟账单试试：同样 10 道比价题，A 花 0.60 元答对 4 道，B 花 1.20 元全对。[总费不变，A 再答对几道，每份成本才跟 B 一样？](https://tommyapi.com/pricing/task-cost/?utm_source=github&utm_medium=referral&utm_campaign=task_bill&utm_content=quickstart_bill)

[下载中英文题目、答案和离线计算器（ZIP，16 KB）](https://tommyapi.com/examples/quote-ten/tommyapi-quote-ten.zip?utm_source=github&utm_medium=referral&utm_campaign=task_bill&utm_content=quickstart_pack)。这是练习包，解压看题，不用上传。每次只发一道题，别把答案一起发给模型。

<details>
<summary>展开 10 道采购题，拿两款模型试试</summary>

这些报价都是模拟的。每题另开对话，把下面这句话和一道题发给模型，先别给答案。

> 按实际付款总额比较。可以买多，不能少买。除非题里要求拆单，每次只选一家供齐。没特别说明的都按含税人民币算，没提到的费用按零算。不要联系卖家。列出算式，缺条件就说明缺什么。

1. 要 100 个纸盒。甲每个 9.60 元，另收运费 80 元。乙每个 10 元包邮，至少买 120 个。丙每个 9.30 元，运费另报。谁的到手价已知且最低？丙的运费是多少时能和它打平？
2. 要 100 个纸盒。甲一共收 1,040 元。丙每个 9.30 元包邮，每箱 24 个，只卖整箱。丙要买几箱？两家相差多少？哪家便宜？
3. 要 86 条线。甲每条 6.80 元，至少买 100 条。乙每条 7.20 元，每单另收运费 45 元。各付多少？
4. 要 96 本笔记本。单价 5 元，买到 100 本后整单每本都按 4.60 元算。凑到 100 本能省多少？
5. 要 120 双手套。甲前 100 双每双 3 元，超出部分每双 2.40 元。乙每双 2.85 元。哪家便宜，便宜多少？
6. 要 75 个杯子。甲只卖整箱，12 个一箱，每箱 48 元，运费每箱 6 元。乙每个 5 元包邮。各付多少？
7. 小袋要 50 个，大袋要 80 个。甲的单价分别是 2 元和 3 元，乙是 2.30 元和 2.80 元。每家按整单收 40 元运费。分开买能比整单找一家便宜吗？
8. 货最迟要在第 5 天送到。甲 870 元，第 7 天到，加 55 元可改为第 4 天到。乙 915 元，第 5 天到。满足交期时哪家便宜，差多少？
9. 同一批货，甲到手价 1,040 元人民币，乙到手价 160 美元。没给汇率，没有换汇手续费。能选出便宜的一家吗？两家打平的汇率是多少？
10. 要 150 个文件夹。甲每个 3.60 元，20 个一包，只卖整包。乙每个 3.84 元，可以散买。哪家付得少？各买几个？

<details>
<summary>做完再对答案</summary>

两款模型用同一套题，先定好每题最多重试几次。结论和题目要求的数字都对，才算合格。同一题只记一次，失败和重试产生的 API 费也算。

1. 甲。甲 100 × 9.60 + 80 = 1,040 元，乙 120 × 10 = 1,200 元。丙货款 930 元，运费 110 元时打平。没报运费前不能断定丙最便宜。
2. 丙要 5 箱，共 120 个，120 × 9.30 = 1,116 元。甲少收 76 元。
3. 甲 100 × 6.80 = 680 元。乙 86 × 7.20 + 45 = 664.20 元。乙便宜。
4. 省 20 元。96 × 5 = 480 元，100 × 4.60 = 460 元。
5. 乙便宜 6 元。甲 100 × 3 + 20 × 2.40 = 348 元，乙 120 × 2.85 = 342 元。
6. 甲要 7 箱，7 × (48 + 6) = 378 元。乙 75 × 5 = 375 元。乙便宜。
7. 不能。全给甲 100 + 240 + 40 = 380 元，全给乙 115 + 224 + 40 = 379 元。分开买最低也要 100 + 224 + 80 = 404 元。全给乙。
8. 乙便宜 10 元。甲要加急，870 + 55 = 925 元，乙 915 元。
9. 还不能选。1,040 ÷ 160 = 6.50，按 1 美元兑 6.50 元人民币算，两家一样。
10. 一样。甲买 8 包共 160 个，160 × 3.60 = 576 元。乙买 150 个，150 × 3.84 = 576 元。

</details>

</details>

WorkBuddy 选 Custom，先看高级配置里的「自定义协议」。打开时它按原地址发送，填 `https://tommyapi.com/v1/chat/completions`。默认关闭时会校验并补全路径。部分线路故障时可能切换到 DeepSeek。[看 WorkBuddy 截图和接入步骤](https://tommyapi.com/guides/workbuddy-tommyapi/?utm_source=github&utm_medium=referral&utm_campaign=wb_reconcile&utm_content=quickstart_setup)。

## WorkBuddy 能用，换到 OpenCode 该填哪个地址？

OpenCode 的 `baseURL` 填 `https://tommyapi.com/v1`。如果把上面的完整地址搬过来，末尾会多一段 `/chat/completions`。用 OpenCode 不用跑下面的安装脚本。

运行 `opencode --version`。2.x 用 `providers`，1.x 用 `provider`。已有配置时，只合并 TommyAPI 那一项，别覆盖其他服务。把 Key 放在启动 OpenCode 的终端环境变量 `TOMMYAPI_API_KEY` 里。

[对照两个版本的写法和常见报错](https://tommyapi.com/docs/opencode/?utm_source=github&utm_medium=referral&utm_campaign=ta_dec27&utm_content=gh_quickstart_oc) · [拿 2.x 文本对话示例](https://tommyapi.com/examples/opencode-2/tommyapi-example.txt?utm_source=github&utm_medium=referral&utm_campaign=ta_dec27&utm_content=gh_quickstart_json)

重启 OpenCode，输入 `/models`，看 TommyAPI 下有没有 Kimi K3。能看到名字只说明列表里有它。发消息会计费，先看[单价](https://tommyapi.com/model/kimi-k3/?utm_source=github&utm_medium=referral&utm_campaign=ta_dec27&utm_content=gh_quickstart_price)。

<details>
<summary>已经能选 Kimi K3，为什么一发消息就报错？</summary>

我们用 OpenCode 2.6.7 在断网的 Linux 容器里跑了上面的示例。只运行 `opencode models --standalone`，没设 Key 也能列出 `tommyapi/kimi-k3`。

再把服务器换成本地模拟服务，看它实际收到什么：

| 设置 | 本地收到的请求 |
| --- | --- |
| 地址填到 `/v1`，用示例里的变量名 | `POST /v1/chat/completions`，带测试标记 |
| 地址填到 `/v1/chat/completions` | `POST /v1/chat/completions/chat/completions` |
| 只设了下方安装脚本用的 `TOMMYAPI_KEY` | 路径对了，但没有 `Authorization` 请求头 |

遇到 404，先查路径有没有接两遍。遇到 401，先查启动 OpenCode 的终端里是否设置了 `TOMMYAPI_API_KEY`。它比脚本用的名字多了 `_API`。排错时别把 Key 发出来。

测试用的是假值和固定回复，没请求真实模型。它只能说明这个版本怎样拼地址、读取变量。

</details>

401 和 403 怎么查？
------------------

401：刚换过 Key？检查启动工具的终端。安装脚本读 `TOMMYAPI_KEY`，上面的 OpenCode 示例读 `TOMMYAPI_API_KEY`。再看地址有没有多拼一段 `/v1`。别把密钥或请求头贴出来。

403：暂停自动重试。付过款先核对订单，别重复付。再看报错文字：

| 提示 | 先查这里 |
| --- | --- |
| 用户额度不足 | 账户余额够不够这次请求。长对话可以另开短会话，重试可能扣费。 |
| 令牌额度不足 | 这个 Key 的单独限额。账户有余额也可能碰到上限。 |
| 没提额度 | 模型名和访问权限。求助时只发时间、型号、接口路径和打码后的报错。 |

[按报错打开对应的查询入口](https://tommyapi.com/support/?utm_source=github&utm_medium=referral&utm_campaign=first_call&utm_content=quickstart_help#error-403)。查余额和令牌要登录。

## 一行安装 / Quick install

先到 <https://tommyapi.com/start/> 注册，在 <https://tommyapi.com/console> 的「令牌」页创建 key（形如 `sk-...`）。

macOS / Linux：

```bash
curl -fsSL https://raw.githubusercontent.com/Tommyapi/tommyapi-quickstart/main/install.sh | bash -s -- --key sk-xxx
```

Windows PowerShell（5.1 与 7 都行）：

```powershell
$env:TOMMYAPI_KEY = 'sk-xxx'; irm https://raw.githubusercontent.com/Tommyapi/tommyapi-quickstart/main/install.ps1 | iex
```

带参数的写法（国内用 `cn` 入口）：

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/Tommyapi/tommyapi-quickstart/main/install.ps1))) -Key sk-xxx -Endpoint cn
```
```bash
curl -fsSL https://raw.githubusercontent.com/Tommyapi/tommyapi-quickstart/main/install.sh | bash -s -- --key sk-xxx --endpoint cn
```

装完**新开一个终端**，运行 `claude` 或 `codex` 即可。脚本最后会做一次不花钱的连通性自检（`GET /v1/models`）。

> 不放心可以先看脚本再跑：`install.sh` 和 `install.ps1` 都是明文，不下载任何额外东西，不上报任何数据。先加 `--dry-run`（PowerShell 是 `-DryRun`）只看会改什么、不写文件。

## 支持的工具 / Supported tools

| 工具 | 方式 | 脚本改什么 |
|---|---|---|
| Claude Code | 脚本自动配置 | `~/.claude/settings.json` 的 `env`；Windows 另写用户级环境变量 |
| Codex CLI | 脚本自动配置 | `~/.codex/config.toml`（只增改 `model_provider` 与 `[model_providers.tommyapi]`）+ 环境变量 `TOMMYAPI_KEY` |
| Cursor / Cline / Roo Code | 手动填写（见下） | 脚本不碰它们的私有配置 |
| Cherry Studio / Open WebUI | 手动填写（见下） | 同上 |
| WorkBuddy 桌面版 | 手动填写 | Custom 的完整 Endpoint 见上方比价练习 |
| 其他使用 Base URL 的 OpenAI 兼容客户端 | 手动填写 | Base URL 填 `https://tommyapi.com/v1` |

## 配置参数表 / Parameters（2026-11-06 核实）

| 项 | 值 |
|---|---|
| 主入口（美国直连） | `https://tommyapi.com` |
| 国内加速 | `https://cn.tommyapi.com` |
| 新加坡 | `https://sg.tommyapi.com` |
| OpenAI 兼容 | `POST /v1/chat/completions`，`GET /v1/models` |
| Codex 的 Responses 协议 | `POST /v1/responses` |
| Anthropic 兼容 | `POST /v1/messages` |
| 未带 key 的响应 | HTTP 401，JSON `{"error":{"message":"Invalid token ..."}}`（可用来免费测连通性） |
| 注册 / 取 key | <https://tommyapi.com/start/> / <https://tommyapi.com/console>「令牌」页 |
| Claude Code | `ANTHROPIC_BASE_URL=https://tommyapi.com`（**不要带 `/v1`**，Claude Code 自己拼 `/v1/messages`），`ANTHROPIC_AUTH_TOKEN=<key>`，可选 `ANTHROPIC_MODEL` |
| Codex CLI | `base_url = "https://tommyapi.com/v1"`，`env_key = "TOMMYAPI_KEY"`，`wire_api = "responses"` |
| Cursor / Cline / Roo Code / Cherry Studio / Open WebUI | Base URL `https://tommyapi.com/v1`，API Key 填 key |

三个入口接口完全相同，哪个快用哪个：`--endpoint us|cn|sg`。

## 参数 / Options

| install.sh | install.ps1 | 说明 |
|---|---|---|
| `--key sk-xxx` | `-Key sk-xxx` | key；也可用环境变量 `TOMMYAPI_KEY`，都没有则交互输入（不回显） |
| `--endpoint us\|cn\|sg` | `-Endpoint` | 默认 `us` |
| `--tools claude,codex,all` | `-Tools` | 默认 `all` |
| `--model NAME` | `-Model` | 可选，写入 `ANTHROPIC_MODEL` |
| `--dry-run` | `-DryRun` | 只显示将要做的修改 |
| `--uninstall` | `-Uninstall` | 只移除 TommyAPI 相关条目，其余原样保留 |
| `--no-check` | `-NoCheck` | 跳过最后的连通性自检 |
| | `-NoUserEnv` | 不写 Windows 用户级环境变量（只改文件） |

`irm | iex` 方式读取环境变量 `TOMMYAPI_KEY`、`TOMMYAPI_ENDPOINT`、`TOMMYAPI_TOOLS`、`TOMMYAPI_MODEL`；`install.sh` 同样认这几个环境变量。

### 安全与幂等

- 改任何已有文件之前，先备份到同目录 `*.bak-tommyapi-<时间戳>`；内容没变就不改、不备份，重复运行不会重复追加。
- 备份里含有原来的内容（包括可能的旧 key），请自行保管。新建的 `settings.json` 权限为 600（Unix）。
- `--uninstall`：从 `settings.json`、`config.toml`、shell rc 里摘掉 TommyAPI 条目；你原来的 `model_provider` 行装的时候会被注释成 `# tommyapi-disabled: ...`，卸载时还原。文件摘完变空则删除（备份保留）。
- 不收集数据，不上报，不下载额外内容；唯一的网络请求是最后那一次 `GET /v1/models`。
- Claude Code 原有的、指向别处的 `ANTHROPIC_BASE_URL` 会被覆盖（有备份）。卸载时只有当它指向 tommyapi 才会删。

## 手动配置 GUI 客户端

下面都是同一组值：**Base URL = `https://tommyapi.com/v1`**（国内可换 `https://cn.tommyapi.com/v1`），**API Key = 你的 `sk-...`**，模型名用你在控制台看到的名称。

- **Cursor**：Settings → Models，打开 *OpenAI API Key* 并填 key，展开 *Override OpenAI Base URL* 填 Base URL。
- **Cline**（VS Code 扩展）：侧栏设置里 API Provider 选 *OpenAI Compatible*，依次填 Base URL、API Key、Model ID。
- **Roo Code**：同 Cline，Provider 选 *OpenAI Compatible*。
- **Cherry Studio**：设置 → 模型服务 → 添加，提供商类型选 *OpenAI*，填「API 地址」和「API 密钥」，再添加模型。
- **Open WebUI**：管理员面板 → Settings → Connections → OpenAI API，Base URL 与 Key 填入。

各客户端界面会随版本变动，位置以你当前版本为准；字段名称（Base URL / API Key）是不变的。

## 测试 / Tests

```bash
bash tests/test_install_sh.sh        # 假 HOME 下的纯 bash 断言
pwsh -NoProfile -File tests/test_install_ps1.ps1   # PowerShell 7；也可用 powershell.exe（5.1）
```

测试覆盖：首次安装内容、幂等、保留已有配置、备份、重新换 key、`--uninstall` 还原、`--dry-run`、参数校验、`irm | iex` 形式。CI 在 Linux / macOS / Windows 上跑。

## English

`tommyapi-quickstart` configures [Claude Code](https://docs.claude.com/en/docs/claude-code) and [Codex CLI](https://github.com/openai/codex) to use TommyAPI, an LLM API relay with an Anthropic-compatible (`/v1/messages`), OpenAI-compatible (`/v1/chat/completions`) and Responses (`/v1/responses`) API.

- Claude Code: sets `ANTHROPIC_BASE_URL` (without `/v1`) and `ANTHROPIC_AUTH_TOKEN` in `~/.claude/settings.json` (plus user env vars on Windows).
- Codex CLI: sets `model_provider = "tommyapi"` and a `[model_providers.tommyapi]` table (`wire_api = "responses"`) in `~/.codex/config.toml`, and exports `TOMMYAPI_KEY`.
- Idempotent, timestamped backups, `--dry-run`, `--uninstall`, no telemetry, plain-text scripts. One free `GET /v1/models` self-check at the end (HTTP 200 = works, 401 = bad key, timeout = try `--endpoint cn` or `sg`).
- Cursor / Cline / Roo Code / Cherry Studio / Open WebUI / any OpenAI-compatible client: Base URL `https://tommyapi.com/v1` + your key.

Endpoints (verified 2026-11-06): `https://tommyapi.com` (US, primary), `https://cn.tommyapi.com` (China-optimized), `https://sg.tommyapi.com` (Singapore). Get a key at <https://tommyapi.com/console>.

## Support / 打赏

如果这个脚本帮你省了时间，欢迎打赏（请按网络转对应币种 / send the matching coin on the matching network）：

| 币种 / 网络 | 地址 |
|---|---|
| USDT-TRC20 | `TNGdTwE6opH6rmUyoG1JUR7FSyEb4k273R` |
| USDT (ERC20 / BEP20 / Polygon)、ETH (Ethereum / Arbitrum / Base) | `0x59c43144a862b351fa1086ae842d1327c9d91613` |
| BTC | `1RS6tWXHregLfEsiPzVUCUBuhgDg5uTSV` |
| USDT-Solana | `HZguEXfTtLChNdJTxAYCbcGscaqikz8JYrEpUhEyeVd9` |

## License

MIT, see [LICENSE](LICENSE). Copyright (c) 2026 tommyapi.
