# 跨部门协作 · 首单与授权

**会上都说可以，第一单却停在谁手里？**

[打开即用](https://swu04263.github.io/jinhua-workplace/lab/team.html) · [下载 v0.9.0 独立包](https://github.com/swu04263/cross-functional-collaboration-skill/raw/main/cross-functional-collaboration-skill.zip) · [八个判断分支与模板](skills/cross-functional-collaboration-skill/references/cases.md)

从最近一笔应当发生的业务开始。先核适用机会，再核触发、交件、接收、实际办结与留痕。零使用可能是没有新单、漏记或没有权限，先不归责。

判断阻力。动力看先做的人会不会受损；能力看是否能独立处理例外；精力看峰值负荷、重复劳动与等待。若无人有权批准，先请有权者决定授权人、适用范围、额度与例外升级，指定一名最终拍板人。不要让协调人自行授权或许诺豁免。

按用户位置交付。决策者亲自明确取舍与资源；操盘手拿一单请求裁决；执行人说明卡点和安全的下一步。优先给一句当面能说的话，附上触发条件、谁接、逾期找谁、客户结果怎么核。只有机会、权责、资源、支持均具备且反复未履约，才依据记录讨论责任。

## 首单协作约定

> 由____在____发生时交齐____，____于____确认接手，若缺项一次退回说明。超出____权限时暂停并请____裁决。首单后对照交接耗时、客户结果与异常去向，再定是否扩围。

|现场问题|交付与验证|
|---|---|
|会后没人行动，周一要不要点名？|复盘真实首单起止时间、退回理由、结果。|
|两边都完成，客户却还在等？|把最长空档写入接收约定并核实下一单。|
|我没有管理权怎么推项目？|申请明确决定人、期限与越界处理。|
|支援别的部门自己会被扣分？|请规则负责人确认过渡方案，首单后查两边考核。|
|培训后还是没人敢做？|在授权内独立完成一笔，越界能及时升级。|
|两个项目争用一名专家？|记录推迟哪项、影响谁和替代日期。|
|对方总不回消息怎么办？|到期只升级未决定事项，说明业务影响。|
|例会越开越多怎么办？|两周后比较等待决定的天数和遗漏件数。|

## 安装

```bash
npx skills add swu04263/cross-functional-collaboration-skill --skill cross-functional-collaboration-skill
```

也可先解压 ZIP，把完整的 `cross-functional-collaboration-skill` 目录放在项目的 `.agents/skills/` 下，另开对话。试问“会后没人行动，周一要不要点名？”再给出一条相反事实，检查建议是否改变。若客户端未提示启用，可明确指定 `cross-functional-collaboration-skill`。不收集本地对话。

SHA-256 · `c39e84e92dd4580b13f8a47ce64f0e0a0e0abf39dbf66504ec19a743f8682e4c`

## 方法来源

吴涛《进化：AI时代HR的价值突围》第八章（变革意愿与推动力）、第六章（流程交接与等待）、第九章（组织承载）。场景为方法应用，独立编制。[十章导读](https://github.com/swu04263/jinhua-workplace/blob/main/BOOK.md) · 参照 [Atlassian · DACI](https://www.atlassian.com/team-playbook/plays/daci) · [使用反馈](https://swu04263.github.io/jinhua-workplace/lab/team.html#jh9)
