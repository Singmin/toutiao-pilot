# Toutiao Pilot · 头条领航

**今日头条 AI 自媒体运营 Skill，覆盖热点选题、图文写作、事实核查、内容风险检测与发布复盘。** 把读者问题写成稿件，逐条核实证据，保存审核版本。遇到发布超时，先查作品管理，避免重复发文。

[下载 Skill ZIP](https://github.com/Singmin/toutiao-pilot/releases/latest) · [给 Muse 的单文件版](MUSE.md) · [Skill 入口](SKILL.md) · [运行示例](#一分钟离线试跑) · [来源与许可](SOURCES.md) · [English](docs/README.en.md)

| 想解决的问题 | 试试这句话 |
| --- | --- |
| 今天写什么 | 对照账号最近的作品，从产品更新里找三个适合普通人的选题，给我原始链接。 |
| 标题会不会误导 | 只做发布前审核，把文中的承诺逐一对照证据，指出哪一句要改。 |
| 已发还是没发 | 先查未决提交，再看作品管理，禁止盲目重试。 |
| 为什么阅读变少 | 用同龄文章分析展现、点击和阅读完成情况，下周只改一个变量。 |

~~~mermaid
flowchart LR
    A[热点与账号诊断] --> B[选题和来源表]
    B --> C[写稿与配图]
    C --> D{证据和语境}
    D -->|修订| C
    D -->|通过| E[预览与防重登记]
    E --> F[宿主提交与回读]
    F --> G[收益复盘]
    G --> A
~~~

## 先看一次拦稿

示例稿写着「这门课保证赚钱，月入过万。」开启商业场景扫描，脚本定位到两处收益承诺，且稿件没有证据。结果为 **HOLD**。如果这句话出现在反诈案例中，审稿者要解释引文用途、核对出处，并对终稿重新签记。修改封面同样会让旧审核失效。

## 使用方法

**Muse**　上传 [MUSE.md](MUSE.md)，让它按附件运行。若宿主能解压、读文件并执行 Python，上传完整项目以使用扫描器和 SQLite。单文件版只提供工作流程。Muse 原生第三方 Skill 安装和头条实发均未验证。

**其他 Agent**　把项目放入宿主支持的技能目录，文件夹名用 toutiao-pilot，让它读取 [SKILL.md](SKILL.md)。只审稿无需登录。示例指令如下。

> 先试跑头条领航。为普通手机用户找一个真实问题，写出有出处的短教程，并列出审稿结论。只做本地预览。

> 我授权你在当前唯一绑定的本人头条号按头条领航执行全自动运营。首次测试完成后，合格稿直接发布，不用逐篇问我。不合格跳过，只发周报和必要的异常通知。

## 一分钟离线试跑

Python 3.10+，无须安装第三方 Python 包。示例为模拟数据，无联网、登录或发文操作。

~~~bash
python scripts/feeds.py examples/demo.rss examples/demo.atom
python scripts/pilot.py rank examples/topics.json
python scripts/pilot.py report examples/metrics.json
python -m unittest discover -s tests -v
python scripts/pilot.py check examples/draft.json
~~~

依次看到两份订阅合并为一条、90 分选题、24 小时阅读中位数 1000、测试结果和拦稿报告。最后一条命令预期返回退出码 2。详见 [CLI 字段与状态](references/cli.md)。

## 谁负责哪一步

| 模块 | 实际执行方式 |
| --- | --- |
| 热点与搜索词 | 宿主打开公开来源，脚本合并 RSS / Atom、去重、排序 |
| 账号诊断、写作、事实核查 | Agent 读取原文并记录证据，保留修订依据 |
| 内容风险检测 | 内置预检引擎生成候选，Agent 结合上下文判断 |
| 自动发布 | 宿主浏览器在授权范围内操作。SQLite 负责版本、占位、频次和回执 |
| 收益复盘 | 同龄统计，只对已结算样本计算千次收益 |

自动模式依赖可用的浏览器、持久化台账、定时任务、平台允许及用户授权。仓库不含常驻调度服务、头条私有 API 或登录凭据。头条的[社区规范](https://baike.toutiao.com/detail/236/238/0)和[原创规则](https://baike.toutiao.com/detail/242/243/0?enter_from=left_navigation)以实际生效版本为准。风险扫描不能保证过审、流量或收益。

## 贡献与许可

欢迎提交可复现的误判、发布状态异常和 RSS 兼容样本。请用虚构数据，附运行命令、期望与实际结果，移除账号、Cookie 和私人稿件。如果这套流程帮你避免了一次误发，欢迎点 Star 或贡献一个回归用例。

项目新增代码与文档采用 [MIT](LICENSE)。收录模块及许可见 [十个上游项目清单](SOURCES.md)。
