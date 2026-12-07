# UGK Feishu Plugins

飞书机器人插件总仓库：把各个 Agent 工具的会话接到飞书群里，@ 机器人就在原话题回复。

每个 Agent 工具一个独立仓库，本仓库只做登记和索引，不放插件代码。

## 插件

| 插件 | Agent 工具 | 仓库 | 版本 | 许可 |
|---|---|---|---|---|
| **DSH Feishu** | DeepSeek Harness | [ds-feishu-plugin](https://github.com/ugk-feishu-plugins/ds-feishu-plugin) | 1.2.1 | MIT |
| **Codex Feishu** | Codex | [codex-feishu-plugin](https://github.com/ugk-feishu-plugins/codex-feishu-plugin) | 0.3.25 | MIT |

机器可读版本见 [`registry.json`](./registry.json)。

## 各插件的共同点

三个能力是所有插件都必须守住的，移植时不要简化：

**1. 投递指针，不投递内容。** 任务通知只带任务 id，群原文必须通过 `feishu_read_task`
读取。群里的文字不能直接进入对话上下文——否则任何人发一句话就能改变 agent 的行为。

**2. 三层确认互不替代。** 传输层 ACK（长连接协议要求）、agent 的「已收到」（群里可见）、
任务状态流转（内部记录），三者各管各的。收到即确认是可选的加速层，不能顶替另外两层。

**3. 附件按引用来源定位。** 飞书要求 `message_id` 与资源 key 属于同一条消息。用户习惯
「先发图到群里，再引用回复」时，附件在**父消息**上，下载必须用父消息 id，否则飞书回
`234003 File not in msg.`。

## 新增插件

1. 在本组织下新建仓库，命名 `<工具>-feishu-plugin`
2. 写 README：安装、配置、工具表、验证状态、已知边界
3. 在 `registry.json` 的 `plugins` 数组里加一项
4. 提 PR

## 凭据

App Secret 不进任何仓库。DSH 插件存在 DSH 凭据库的 `dsh-feishu/<sessionId>` 下；
Codex 插件存在系统钥匙串或 DPAPI 里。

如果发现仓库里出现真实 App ID 或 Secret，请立刻去飞书开放平台重置——公开仓库里的
密钥等于泄露。
