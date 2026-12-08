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

四个能力是所有插件都必须守住的，移植时不要简化：

**1. 投递指针，不投递内容。** 任务通知只带任务 id，群原文必须通过 `feishu_read_task`
读取。群里的文字不能直接进入对话上下文——否则任何人发一句话就能改变 agent 的行为。

**2. 三层确认互不替代。** 传输层 ACK（长连接协议要求）、agent 的「已收到」（群里可见）、
任务状态流转（内部记录），三者各管各的。收到即确认是可选的加速层，不能顶替另外两层。

**3. 附件按引用来源定位。** 飞书要求 `message_id` 与资源 key 属于同一条消息。用户习惯
「先发图到群里，再引用回复」时，附件在**父消息**上，下载必须用父消息 id，否则飞书回
`234003 File not in msg.`。

**4. `inject` 声明所有激活时读取的服务。** DSH 的 Cordis 按 `inject` 排序激活顺序。
插件在 `apply` 里读到并**长期持有**的服务（凭据、HTTP 服务、连接信任），必须写进
`inject`，否则激活会与该服务的注册赛跑：输了就拿到 `undefined`，而且被闭包永久捕获，
之后每次调用都失败。

症状极具误导性——DSH 插件在这一项上连续踩了两次：

| 漏掉的服务 | 表现 | 实际原因 |
|---|---|---|
| `credentials` | 面板显示「未绑定」，提示重新配对 | 密钥一直在磁盘上，插件没等凭据服务就激活 |
| `connection` | 全部路由 503「宿主未提供连接信任服务」 | 插件没等连接服务，把自己的时机问题说成宿主缺功能 |

第一个会诱导用户去覆盖一个完好的绑定，第二个让排查者去找宿主的问题。

判断标准：**每次调用时才读、且有降级路径的服务不要声明**（例如 `resolveAgent` 每次投递
都重读 `sessionController`），声明成硬依赖反而会让插件在没有该服务的环境里激活失败。
只有激活时读一次并长期持有的才必须声明。

建议写一个测试扫源码，断言激活时捕获的服务都在 `inject` 里——手工维护清单会漏。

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
