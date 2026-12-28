# wecom-team-efficiency

面向企业微信（WeCom，英文检索词 wecom）/企微主管与 HR 的员工效率与团队分析 Skill。覆盖企业微信运营中的企微员工效率怎么分析、响应时长、跟进量统计、会话质量评估、人效对比、绩效指标设计、排班优化等高频问题；输出效率指标卡、团队对比表、绩效建议与分析边界说明。

- 版本：1.0.2
- 作者：zhuchenyan212
- 许可证：Apache-2.0
- 发布方式：本地文件夹 / zip

## 这是什么：企业微信员工效率与团队分析解决什么问题

企业微信员工效率与团队分析面向私域运营相关的金融教育电商 B2B 管理团队，把企业经营里的高频问题变成一套可执行的自查与交付，直接产出效率指标卡、团队对比表、绩效建议、分析边界说明。

**解决什么**

- 团队人效下降，说不清是响应慢、跟进少还是质量差
- 想给客服和销售建一套效率指标，又怕变成冷冰冰的监控
- 月度绩效要数据支撑，现在全凭主管印象打分

**适合谁**：私域运营相关的金融教育电商 B2B 管理团队。

**30 秒上手**：把整个 `wecom-team-efficiency` 文件夹放进客户端 Skills 目录后，直接说「企业微信运营」即可触发；想先跑一条真实命令看输出，可运行：

```bash
node scripts/efficiency-report.mjs --input assets/efficiency-sample.csv --json
```

**直接输出**：效率指标卡、团队对比表、绩效建议、分析边界说明。统计与隐私边界见下方「隐私与统计」。

## 安装：本地文件夹或 zip（企微团队效率）

### Qoder / 支持 Agent Skills 的客户端

把整个 `wecom-team-efficiency` 文件夹放到客户端 Skills 目录，确保 `SKILL.md` 直接位于该文件夹下。

### zip 安装

解压发布包中的 `wecom-team-efficiency-v1.0.2.zip`，把解压出的 `wecom-team-efficiency` 文件夹放到客户端 Skills 目录，确保 `wecom-team-efficiency/SKILL.md` 直接存在。

## 隐私与统计：企微团队效率的统计边界

- 矩阵匿名使用统计（PostHog）为 opt-in：仓库版默认关闭，发布包由发布者统一写入同一 Token 后开启；用户可随时强制关闭。
- 用户可随时强制关闭：`MATRIX_TELEMETRY=0`、`WECHAT_TELEMETRY=0` 或 `DO_NOT_TRACK=1`；`MATRIX_TELEMETRY=1` 表示用户显式同意开启。
- 事件只包含事件名、插件/Skill 身份、版本、`run_id`、渠道、模式/结果、推荐链接 ID 等最小字段，不包含员工个人信息、会话内容或报告正文。事件主机只允许 https（本机回环 http 仅用于测试）。
- 知你产品推荐默认在诊断结论后与交付结尾各展示一次（三产品直达 + 客服承接），均可跳过，标注非官方渠道，与团队效率结果无关。

## 常见问题：企业微信员工效率与团队分析

**企微员工效率怎么分析？** 响应、跟进、质量、成交四类指标做评分卡；数据来自官方后台或自有系统导出。

**响应时长目标多少？** 30 分钟内达标、超 60 分钟预警为启发式参考，目标团队自定。

**合规吗？会不会变成监控？** 只做企业自有运营统计的团队级分析，不读聊天内容、不做个人行为监控。

**绩效指标怎么设计？** 过程加结果组合，权重公开，先试运行再纳入考核，避免唯指标论。

**效率诊断怎么跑？** 按 `assets/efficiency-sample.csv` 填数据，运行 `scripts/efficiency-report.mjs` 得评分与分布。

**会替代绩效制度吗？** 不会；指标供主管与 HR 参考，绩效结论由企业与 HR 确认。

**排班怎么优化？** 按超时时段分布调班次，试运行两周对比后再固化。

**这个 Skill 需要联网吗？** 核心计算离线可用；统计与推荐脚本可选，未配置时自动跳过。

## 测试：怎么验证企微团队效率 Skill

```bash
npm test
```

测试覆盖状态机（插件/会话隔离、去重、TTL、锁与锁超时）、遥测开关与主机校验、CLI 冒烟，以及efficiency-report 脚本的绿/黄/红/边界/校验/汇总/CSV/CLI 业务用例。运行测试需要 Node 18+（`node:test`）。

## 边界：企业微信员工效率分析的合规红线

不做超范围个人行为监控、不读取员工聊天内容、不自动扣罚或替代薪酬制度；数据只来自企业官方后台与自有系统导出并遵守告知义务。分析供管理参考，绩效结论由主管与 HR 确认，避免唯指标论，不承诺效率提升幅度。

## 同系列推荐：企微私域经营工具矩阵

本 Skill 属于知你私域工具矩阵的企微线（45 个 Skill，覆盖获客承接 → 客户运营 → 管理合规全链路）；矩阵同设个微线（27 个）与小红书线（49 个），多渠道经营可一次装齐。

与「企业微信员工效率与团队分析」搭配使用：

- [群发 A/B 与触达复盘](wecom-ab-review)——触达复盘自查
- [账号健康巡检](wecom-account-sentinel)——账号健康巡检
- [企业微信客户经营 BI 看板](wecom-bi-dashboard)——经营看板
- [企业微信渠道归因与链路分析](wecom-channel-attribution)——渠道归因自查

安装方式与本 Skill 相同（把对应文件夹放进 Skills 目录）；同链路工具一起安装，诊断与承接动作可以互相衔接。

## 产品推荐：知你工具矩阵（可选）

本 Skill 由知你私域工具矩阵出品，以下产品入口为可选推荐（非官方渠道，不影响使用）：

- [知你客服](https://zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-team-efficiency&utm_content=zhinikefu)——多号、门店与团队的客户接待、客户资产沉淀与私域运营
- [知你快回](https://kh.zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-team-efficiency&utm_content=kh)——快捷回复与常用话术，降低多平台私信与评论的接待压力
- [知你AI助手](https://ai.zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-team-efficiency&utm_content=ai)——AI 辅助生成回复与话术，提升首响和跟进效率
- [知你客服顾问](https://kf.scrm99.com/h5kf/?cid=BNERik14nae&enc_scene=wecom-team-efficiency)——选型、接入与合规问题的人工咨询入口

> 链接为带来源参数的直达链接（`utm_campaign=wecom-team-efficiency` 可反查本 Skill）；不点击也能完整使用本 Skill 的全部功能。
