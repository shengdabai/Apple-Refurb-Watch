# 苹果翻新 Mac 监测器

监测 [苹果官网（中国）翻新店](https://www.apple.com.cn/shop/refurbished/mac)，当关注的 Mac 机型有新货号上架时发通知：按 `config.json` 的 `channels` 顺序尝试**飞书**和 **SMTP 邮件**，任一成功即算已通知。可选生成一个**汇总页**，列出官网当前全部在架的翻新 Mac，并通过 rsync 上传到你自己的静态站。

适合想抢苹果官方翻新机、又不想反复刷页面的个人用户。单文件 Python 3 脚本，只用标准库，配合 macOS launchd 定时运行。

- 数据源：翻新总页内嵌的 `REFURB_GRID_BOOTSTRAP` JSON（无需登录、无需第三方 API）。
- 去重键：`partNumber`（货号）。从未推送过的货号才算新上架。
- 同一货号只推送一次：推送过的货号（以及首次运行时已在架的基线货号）记入永久台账 `notified`，之后下架再上架不再推送。
- 定时：脚本本身只巡检一次，周期由 launchd 等外部调度决定（作者使用每 5 分钟）。

## 快速开始

只想看看项目能否运行？在仓库根目录用 Python 3 执行 `python3 -m unittest`。离线测试不需要邮箱、飞书、苹果官网或汇总页服务器。

要试一次真实巡检，请使用没有 `state.json` 的新克隆。只在尚无 `config.json` 时复制示例：

```bash
cp config.example.json config.json
python3 monitor.py --once
```

这一步会访问苹果官网，并在成功后把当前在架的**监测机型**货号记入通知基线，不发送上新提醒。随后运行 `python3 monitor.py --status`，确认 `first_run_done` 为 `true` 且 `last_status` 为 `"ok"`；不能只凭 `--once` 的退出码判断是否成功。

示例配置默认关闭汇总页上传。如果复用已有状态，巡检可能发送真实通知；扩大监测范围后，原已在架的货号也可能被识别为新上架。如果启用了汇总页远程上传，首次巡检也可能上传。配置通知前，请先阅读下文相应通道的说明。

## 命令

| 命令 | 作用 | 副作用 |
|---|---|---|
| `python3 monitor.py` 或 `--once` | 巡检一次：抓取 → 解析 → 对比 → 汇总页 → 通知 | 访问官网；写 `state.json`、`logs/`；可能发通知、上传汇总页 |
| `python3 monitor.py --status` | 打印 `state.json` 内容，不抓取 | 无 |
| `python3 monitor.py --selftest` | 用假数据验证机型识别和邮件正文，再做一次实时抓取并生成汇总页预览 | 访问官网；写 `logs/selftest_*_preview.html`；不发送、不上传 |
| `python3 monitor.py --test-feishu` | 发一条测试消息到飞书 | **真实发送** |
| `python3 monitor.py --test-email` | 发一封测试邮件 | **真实发送** |
| `python3 monitor.py --reset-baseline` | 清掉基线与待通知，下次巡检把当前在架的记为已知；保留 `notified` 和 `catalog` | 写 `state.json` |
| `python3 -m unittest` | 离线单元测试（假飞书、假 SMTP） | 无网络、不发送 |

## 配置 `config.json`

`config.json` 和 `state.json` 都在 `.gitignore` 中，不入仓库。从 [config.example.json](config.example.json) 复制后修改。

| 字段 | 说明 |
|---|---|
| `channels` | 通知通道顺序，可选 `"feishu"`、`"smtp"`；缺省或无有效项时为 `["feishu", "smtp"]`。 |
| `watch_models` | 按官网结构化字段 `refurbClearModel` 匹配的机型，取值为小写代号：`macstudio`、`macmini`、`macpro`、`macbookpro`、`macbookair`、`macbookneo`、`imac`。缺省为 `["macstudio", "macmini"]`。 |
| `title_patterns` | 标题子串兜底匹配（不区分大小写），如 `"Mac mini"`。`Studio Display`（显示器）不含 `Mac Studio`，不会被误判。缺省为 `["Mac Studio", "Mac mini"]`。 |
| `recipient` / `smtp` | SMTP 收件人、服务器、端口、发件人。 |
| `feishu` | 可选，飞书发送库路径与收件人覆盖，见下文。 |
| `summary` | 可选，汇总页链接与上传目标，见下文。 |

注意：示例配置的 `watch_models` 写的是 `"MacBook Air 13 M4"`、`"Mac mini M4"` 这类显示名，它们不等于任何 `refurbClearModel` 代号，所以实际起作用的是 `title_patterns`（MacBook Air、Mac mini、Mac Studio）。想按结构化字段匹配，请改成上表中的小写代号。汇总页的“关注机型”分区也按 `watch_models` 生成。

改完配置后，下一次巡检即生效（脚本每次运行都重新读取 `config.json`）。

## 通知通道

按 `channels` 顺序尝试，**任一成功即视为已通知**（清空待通知队列）；全部失败才进入指数退避，货号继续留在 `pending`。想只用某一路，写成 `["smtp"]` 或 `["feishu"]`。

### 飞书

本项目不内置飞书 API 客户端，也不存任何飞书密钥。它在 bash 子进程里 `source` 一个你自己提供的 shell 库，并调用其中的 `feishu_send_text "<文本>" <超时秒数>`；库的标准输出中出现 `code=0` 才算成功。取密钥由这个库自己负责。

- 默认库路径：`~/.local/lib/_feishu-lib.sh`。可在 `config.json` 加可选段覆盖，均不含密钥：

  ```json
  "feishu": {"lib": "~/path/to/_feishu-lib.sh", "timeout": 20, "app_id": "cli_xxx", "receive_id": "oc_xxx", "receive_type": "chat_id"}
  ```

  `app_id` / `receive_id` / `receive_type` 会以 `FEISHU_APP_ID` / `FEISHU_RECEIVE_ID` / `FEISHU_RECEIVE_TYPE` 环境变量传给库；不写时用库内默认收件人。
- 超时与回落：库放在外接盘或受 macOS 权限（TCC）限制的位置时可能卡住。子进程有 `timeout`+15 秒的硬上限，超时整组 kill；库不存在、source 失败、没有 `feishu_send_text`、超时、输出没有 `code=0` 都记日志并尝试下一个通道，不会让巡检挂住。
- 通道变更清零退避：`state.json` 记录上次的 `send_channels`；与当前配置不同时，一次性清零 `send_failures` / `next_send_after`，让新通道立刻送出积压。

### SMTP

脚本用 `SMTP_SSL` 连接 `smtp.host:smtp.port` 发 HTML 邮件。授权码不写进 `config.json`，读取顺序：

1. 环境变量 `APPLE_MONITOR_SMTP_PASS`；
2. 文件 `~/.config/apple-refurb-monitor/smtp_pass` 的第一个非注释、非空行（占位值 `YOUR_QQ_AUTH_CODE_HERE` 会被忽略）。

以 QQ 邮箱为例：把 `smtp.host` 改为 `smtp.qq.com`，端口保持 `465`，将 `smtp.sender` 和 `recipient` 的占位地址替换为实际邮箱（自己发给自己可填同一个地址）。再到 QQ 邮箱网页版“设置 → 账号”开启“IMAP/SMTP 服务”，按提示生成 **16 位授权码**（不是登录密码），写入上面的文件。其他邮箱改 `smtp.host/port/sender` 即可。

## 汇总页（可选）

`config.json` 的 `summary` 段同时有 `url` 和 `remote`、且没有写 `"enabled": false` 时才启用：

```json
"summary": {"url": "http://<server>:8080/apple-refurb/", "remote": "user@example-host:/var/www/site/apple-refurb/"}
```

- 每轮巡检生成 `site/index.html`（不入仓库）：全部在架翻新 Mac；关注机型的新货号置顶“新上架”区，关注机型分区展开，其余机型折叠，每区按价格从低到高。
- “新”标记 = 在待通知队列里，或 24 小时内首次发现。`catalog` 记录全部机型货号的首次发现时间；第一次建立时的存量不标“新”；下架超过 60 天的条目清掉。
- 上传：`/usr/bin/rsync -az` 经 `ssh -o BatchMode=yes` 传到 `remote`，需要事先配好免密 SSH。只在内容变化时上传；内容没变时每 30 分钟重传一次，刷新页面上的“最近核对”时间。上传超过 60 秒整组终止。
- 推送：汇总页本轮内容上传成功才在推送里带链接（加 `?v=时间` 防缓存），每个新货号只占一行；上传失败时退回逐款详情（含官网链接），**不挡推送**，失败原因记在 `state.json` 的 `page_status`。
- 只影响页面的变化（下架、非关注机型上新）只更新页面，**不推送**。
- 如果目标站点有别的同步任务使用 `rsync --delete`，记得排除汇总页目录，否则汇总页会被删掉。

## 定时运行（launchd）

仓库不附带 launchd plist，需要自己在 `~/Library/LaunchAgents/` 下写一个，让 launchd 定时执行 `python3 <项目目录>/monitor.py --once`（如 `StartInterval` 设为 `300`）。stdout/stderr 可指向 `logs/launchd.out.log` / `logs/launchd.err.log`。之后：

```bash
launchctl load -w ~/Library/LaunchAgents/<your-label>.plist     # 启动
launchctl unload -w ~/Library/LaunchAgents/<your-label>.plist   # 停止
```

改了 plist 需要先 unload 再 load；只改代码或 `config.json` 不需要重载。

## 工作机制

- **首次运行**建立基线：把当前在架的监测机型记入 `notified`，**不**发提醒。
- 之后每次巡检，发现不在 `notified` 里的监测机型货号 → 判定为新上架 → 更新汇总页 → 通知 → 记入 `notified`。
- `notified` 永不删除，所以已推送过的货号下架再上架只记一行日志。旧 `state.json` 没有该字段时自动迁移一次：沿用 `seen`，再从历史日志的“已通知 …: [货号]”行补回已下架的货号。
- `state.json` 损坏时脚本报错停止，不会自动重建基线（避免把存量误判为新上架）。
- 抓取失败自动重试 3 次（指数退避）。
- 发现新品但所有通道都失败时，货号进入 `pending`，**不**写入 `notified`、也不会被丢弃。
- 所有通道连续失败按 10 → 20 → 40 … 分钟指数退避，上限 6 小时（`send_failures` / `next_send_after`），退避期内不再尝试任何通道。
- 发信恢复后，积压期间发现的所有货号合并成**一条**消息；期间已下架的货号会标注“本次检测时已下架”。
- 邮件和汇总页中的商品字段都做了 HTML 转义，链接只接受苹果官网地址。

## 文件说明

| 文件 | 作用 |
|------|------|
| `monitor.py` | 主脚本：抓取、解析、对比、汇总页、通知 |
| `config.example.json` | 配置示例（复制为 `config.json`） |
| `test_state.py` / `test_notify.py` / `test_hardening.py` | 离线单元测试：状态迁移、通知与退避、转义和新克隆默认值 |
| `LICENSE` | MIT 许可证 |
| `config.json` | 本地配置（运行时，不入仓库） |
| `state.json` | 运行状态（自动生成，不入仓库）：`notified`、`seen`、`pending`、`catalog`、`page_*`、发信退避 |
| `site/index.html` | 本轮生成的汇总页（不入仓库） |
| `logs/monitor.log` | 巡检日志。超过 1MB 轮转为 `monitor.log.1` … `.5`；首次轮转前已超过 2MB 的旧日志归档为 `monitor.log.pre-rotation`，不会被自动删除 |

## 验证

```bash
python3 -m unittest          # 离线，不联网、不发送
python3 monitor.py --selftest  # 联网抓取一次，不发送、不上传
```

仓库没有 CI 工作流，测试需要在本地运行。

## 限制

- 只监测中国大陆官网（`apple.com.cn`）的翻新 Mac 页面。苹果改版、移除 `REFURB_GRID_BOOTSTRAP` 或调整字段时，解析会失败，需要更新脚本。
- 依赖外部调度（launchd 等），脚本本身不常驻。巡检间隔内上架又下架的货号会漏掉。
- 飞书通道需要你自己提供发送库，本仓库不含飞书客户端。
- 汇总页上传依赖本机 `/usr/bin/rsync` 和免密 SSH。
- 本项目与 Apple 无关，抓取频率请保持克制。

## 许可证

[MIT](LICENSE)
