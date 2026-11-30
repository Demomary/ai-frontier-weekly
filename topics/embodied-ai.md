# 具身智能

## 跟踪范围
- VLA、机器人基础模型、动作表征与世界模型
- 人形/双足机器人、移动操作、工业机器人、灵巧手
- 视觉、触觉、力觉与本体感知融合
- 遥操作、数据采集、合成数据、仿真训练和 Sim-to-Real
- 实时控制、运动规划、安全、可靠性、能耗和维护
- 客户现场部署、产线节拍、任务成功率、规模化成本

## 重点核验
区分视频演示、受控实验、第三方复现、客户现场试运行和持续生产部署。记录任务定义、成功率统计口径、运行时长、人工干预与环境约束。

| 日期 | 公司/机构/项目 | 进展 | 证据与来源 |
|---|---|---|---|

## 2026-W48 更新

| 日期 | 公司/机构/项目 | 进展 | 证据与来源 |
|---|---|---|---|
| 2026-11-25/26 | SenseTime RoboRSI-27B | 模型与 Harness 协同迭代；公布 Piper/Piper X 真机小样本结果，RoboDojo 代码与复现指南开源 | [发布说明](https://www.sensetime.com/cn/news/sensenova-roborsi-27b-official-release-20261126-1025) / [GitHub](https://github.com/OpenSenseNova/SenseNova-RoboRSI) |
| 2026-11-24 | PyRUA-Dex | 多个 Coding Agent 在仿真中探索灵巧操作并蒸馏为冻结程序；22-DoF 双手真机实验 | [arXiv](https://arxiv.org/abs/2611.33144) |
| 2026-11-24 | SimPWM | 用显式模拟器状态检验视频世界模型是否遵循物体状态；代码开源 | [arXiv](https://arxiv.org/abs/2611.32786) / [GitHub](https://github.com/TingtingLiao/SimPWM) |
| 2026-11-24 | Zoomlion | bauma CHINA 展示 AI 挖掘机与工程机器人，属于展会演示而非已确认规模化部署 | [官方报道](https://en.zoomlion.com/news/news-detail-614209.htm) |
| 2026-11-29 | Samsung | Reuters 报道人形机器人原型内部展示及 CES 计划；公司未确认 | [Reuters](https://www.reuters.com/world/asia-pacific/samsung-electronics-gears-up-debut-its-first-humanoid-robot-2026-11-29/) |
| 2026-11-25 | XPENG Turing Physical AI / IRON | 发布三层 Physical AI 架构并公开展示 76-DoF 人形机器人；门店训练计划在 2027 Q1，非当前规模化部署 | [官方发布](https://www.xpeng.com/news/01a212b0d830a1e838d68a02a2110174) |

核验重点：真机试验次数、触觉/力控、跨本体迁移、仿真随机化覆盖率，以及演示到客户生产部署之间的差距。

### 2026-W48 评测口径补充

- SenseNova-RoboRSI-27B：商汤称同一份仿真训练权重仅做观测/状态/控制接口适配，未用真机数据训练或微调。真机每项任务 n=10。RoboDojo 对比表中 Opus 5.5 为 40.7、RoboRSI 为 34.7、GPT-6 Astra 为 27.6；GPT-6 Astra 成绩来自官方榜单，其他模型使用 seed 0 / layout 0 的通用 Harness，比较口径不完全一致。
- PyRUA-Dex：真机上展示冻结程序执行，但论文明确说明可靠性主要在校准仿真中统计，并未进行大量重复硬件试验；持续接触、力控制、滑移和触觉仿真仍是局限。新钢琴曲目通常需要 30 分钟至 1 小时迭代。
