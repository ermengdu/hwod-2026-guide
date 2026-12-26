# 2026 华为 OD 机考新题库刷题指南（213 题全考点图谱 + 力扣 Hot100 对照）

> **数据来源与在线评测平台**：[CodeSeeking 华为 OD 在线题库](https://www.codeseeking.com/?from=github)  
> **题库规模**：截至 **2026-12-23** 考期，共收录 **213 道 2026 真题**（100 分题 142 道 + 200 分题 71 道），按 **21 个算法考点** 分组，为 **138 道真题** 映射了力扣 Hot100 关联原题，每周随新考期同步更新。

[下载 Excel 版刷题指南](2026新题库考试题分析.xlsx) · [CSDN 真题拆解专栏](https://blog.csdn.net/be_Newcode/category_13224229.html) · [官网 21 考点目录](https://www.codeseeking.com/guide/?from=github) · [Hot100 对照表](https://www.codeseeking.com/guide/hot100.html?from=github)

## 项目简介

**CodeSeeking**（[www.codeseeking.com](https://www.codeseeking.com/?from=github)）是专注**华为 OD 机考**的在线判题平台（Online Judge），重点解决备考过程中的三类核心痛点：

1. **新题同步慢、缺乏真题判题环境**：覆盖 2026 最新考期真题（支持 **Core 核心代码模式** 与 **ACM 模式**），每题配备 **20 组严苛测试点**；全站题面与样例自测免费开放，普通用户每日可免费全量评测 3 题（累计最多 30 题）。
2. **刷题孤立、不知道和力扣对应关系**：本指南为每道真题标注了**考期、分值（100/200 分）、站内同类题**以及**力扣 Hot100 对应原题**，方便按专题集中突破。
3. **本地样例能过但提交 WA 难以定位**：支持 **Java / C++ / Python / JavaScript** 四语言提交与参考题解，并提供**失败测试点输入/期望输出对拍**与 **AI 错题分析**。

## 在线刷题与免费权益说明

| 功能模块 | 普通注册用户（免费） | 永久 VIP 用户（支付宝开通，一次开通永久有效） |
| :--- | :--- | :--- |
| **题面与样例自测** | 全站题面与样例自测**免费开放** | 同左，全站自由查看与自测 |
| **全量评测（20 组测试点）** | **每日最多 3 题、累计最多 30 题**（同题可重复提交），抢先题可免费试刷 1 道 | **不限题数**全量评测 + 解锁**新题抢先全量评测** |
| **高质量四语言题解** | **考期 8 周前**的历史真题题解**免费阅读** | 解锁按最新考期划定的**近 8 周**四语言题解（含坑点与多语言代码） |
| **AI 智能错题分析** | **每日免费 3 次**，精准定位错误代码行与改法 | **不设每日次数上限** |
| **失败测试点对拍** | 显示基础评测状态（AC / WA / TLE / RE） | 解锁失败测试点**输入 / 期望输出 / 实际输出**详细对拍 |

> 完整口径说明：全站题面与样例自测免费开放；普通用户免费全量评测（20 组测试点）每日最多 3 题、累计最多 30 题（同题可重复提交），抢先题可免费试刷 1 道，8 周前的历史题解免费阅读，每日免费 3 次 AI 错题分析。永久 VIP（支付宝开通，一次开通永久有效）：解锁不限题数的全量评测、新题抢先全量评测、近 8 周四语言题解、不设每日次数上限的 AI 错题分析，以及失败测试点输入/期望/实际输出对拍。

## 2026 华为 OD 机考考点分布统计（213 题）

结合题量和备考顺序划分为 **P0（高频基石）→ P1（重点拉分）→ P2（中频专题）→ P3（专项补齐）**，建议按专题顺序集中刷题：

| 考点分类 | 真题数 | 100 分题 | 200 分题 | 占比 | 备考优先级 | 关联 Hot100 题数 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 模拟 | 26 | 23 | 3 | 12.2% | P0 核心高频 | 11 |
| 数组和字符串 | 23 | 22 | 1 | 10.8% | P0 核心高频 | 7 |
| 位运算和数学 | 17 | 12 | 5 | 8.0% | P0 核心高频 | 6 |
| 哈希表 | 15 | 13 | 2 | 7.0% | P0 核心高频 | 12 |
| 滑动窗口和双指针 | 18 | 16 | 2 | 8.5% | P0 核心高频 | 18 |
| 图 | 13 | 4 | 9 | 6.1% | P1 重点必刷 | 10 |
| 排序算法 | 15 | 14 | 1 | 7.0% | P1 重点必刷 | 7 |
| 普通树 | 11 | 4 | 7 | 5.2% | P1 重点必刷 | 10 |
| 队列与栈 | 8 | 7 | 1 | 3.8% | P1 重点必刷 | 7 |
| 递归和分治 | 9 | 4 | 5 | 4.2% | P1 重点必刷 | 7 |
| 前缀和 | 8 | 6 | 2 | 3.8% | P2 中频专题 | 6 |
| 状压、计数 & 数位问题 | 6 | 0 | 6 | 2.8% | P2 中频专题 | 1 |
| 广度优先搜索 | 6 | 2 | 4 | 2.8% | P2 中频专题 | 6 |
| 二分查找 | 7 | 2 | 5 | 3.3% | P2 中频专题 | 1 |
| 线性 & 区间问题 | 6 | 2 | 4 | 2.8% | P2 中频专题 | 6 |
| 贪心算法 | 5 | 5 | 0 | 2.3% | P3 专项补齐 | 4 |
| 深度优先搜索 | 5 | 2 | 3 | 2.3% | P3 专项补齐 | 5 |
| 动态规划基础模型 | 9 | 1 | 8 | 4.2% | P3 专项补齐 | 8 |
| 链表 | 2 | 2 | 0 | 0.9% | P3 专项补齐 | 2 |
| 堆 | 2 | 1 | 1 | 0.9% | P3 专项补齐 | 2 |
| 树形、图上、概率 & 博弈问题 | 2 | 0 | 2 | 0.9% | P3 专项补齐 | 2 |
| **合计** | **213** | **142** | **71** | **100%** | — | **138** |

## 高效备考路线建议

1. **先打通 P0 核心专题（99 题，占比 46.5%）**：优先攻克「模拟（26）」、「数组和字符串（23）」、「位运算和数学（17）」、「哈希表（15）」、「滑动窗口和双指针（18）」，其中 100 分基础题占比高，是机考保底拿满的关键。
2. **再突破 P1 重点拉分专题（56 题，占比 26.3%）**：集中刷「图（13）」、「排序算法（15）」、「普通树（11）」、「队列与栈（8）」、「递归和分治（9）」，其中图、普通树、递归分治包含大量 200 分题。
3. **利用“Hot100 + 同类题”联动刷法**：遇到卡壳的 OD 真题，先做表格对应的力扣 Hot100 原题巩固模板，再顺着“站内同类题”连刷 2~3 道巩固手感。

---

## 2026 华为 OD 机考真题全量目录（按 21 个考点分类）

> 组内按最新考期降序排列。点击题目名称可前往 CodeSeeking 在线练题（支持题面查看、样例自测与免费全量评测额度），已核实的公开题解见「CSDN 题解」列。

### 数组和字符串（23 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [有效脉冲信号统计](https://www.codeseeking.com/problem/OD_1270?from=github) | 12-16 | 100分 | — | — |  |
| [矩阵中最大的同元素矩形面积](https://www.codeseeking.com/problem/OD_1248?from=github) | 11-18 | 200分 | [AI推理任务并行额度最大值](https://www.codeseeking.com/problem/OD_1217?from=github) / [物流仓库货物调配优化](https://www.codeseeking.com/problem/OD_1082?from=github) | [柱状图中最大的矩形](https://leetcode.cn/problems/largest-rectangle-in-histogram/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171081443) |
| [整理学生编号](https://www.codeseeking.com/problem/OD_1218?from=github) | 11-01 | 100分 | [简单 URL 路径提取器](https://www.codeseeking.com/problem/OD_1205?from=github) / [字符串分组求和](https://www.codeseeking.com/problem/OD_1204?from=github) | [字母异位词分组](https://leetcode.cn/problems/group-anagrams/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/170700375) |
| [字符串分组求和](https://www.codeseeking.com/problem/OD_1204?from=github) | 09-20 | 100分 | [整理学生编号](https://www.codeseeking.com/problem/OD_1218?from=github) | — |  |
| [查找幸运数](https://www.codeseeking.com/problem/OD_1189?from=github) | 09-02 | 100分 | [查找能被整除的最大整数](https://www.codeseeking.com/problem/OD_1093?from=github) | — |  |
| [小牛牛超市选品](https://www.codeseeking.com/problem/OD_1181?from=github) | 08-23 | 100分 | [基站低能耗时段统计](https://www.codeseeking.com/problem/OD_1177?from=github) / [基因序列最短包含片段](https://www.codeseeking.com/problem/OD_1277?from=github) | [最小覆盖子串](https://leetcode.cn/problems/minimum-window-substring/description/) |  |
| [最长不连续子串](https://www.codeseeking.com/problem/OD_1165?from=github) | 08-05 | 100分 | [美观的灯笼](https://www.codeseeking.com/problem/OD_1090?from=github) / [Skill执行链完整性检测](https://www.codeseeking.com/problem/OD_1106?from=github) | — |  |
| [语义化版本号对比](https://www.codeseeking.com/problem/OD_1163?from=github) | 08-02 | 100分 | [日期格式统一与排序](https://www.codeseeking.com/problem/OD_1148?from=github) | — |  |
| [不同Tag类型统计](https://www.codeseeking.com/problem/OD_1153?from=github) | 07-22 | 100分 | [循环内存存取计算](https://www.codeseeking.com/problem/OD_1091?from=github) | — |  |
| [日期格式统一与排序](https://www.codeseeking.com/problem/OD_1148?from=github) | 07-15 | 100分 | [语义化版本号对比](https://www.codeseeking.com/problem/OD_1163?from=github) / [准备生日礼物](https://www.codeseeking.com/problem/OD_1087?from=github) | — |  |
| [字符串压缩编码](https://www.codeseeking.com/problem/OD_1144?from=github) | 07-12 | 100分 | [API日志去重合并统计](https://www.codeseeking.com/problem/OD_1067?from=github) / [智能文本压缩解码](https://www.codeseeking.com/problem/OD_1249?from=github) | [字符串解码](https://leetcode.cn/problems/decode-string/description/) |  |
| [字符串处理](https://www.codeseeking.com/problem/OD_1123?from=github) | 06-17 | 100分 | [酒店服务记录分析](https://www.codeseeking.com/problem/OD_1150?from=github) | [划分字母区间](https://leetcode.cn/problems/partition-labels/description/) |  |
| [字符串格式调整](https://www.codeseeking.com/problem/OD_1120?from=github) | 06-14 | 100分 | [设备重排SN](https://www.codeseeking.com/problem/OD_1117?from=github) | — |  |
| [设备重排SN](https://www.codeseeking.com/problem/OD_1117?from=github) | 06-10 | 100分 | [整理学生编号](https://www.codeseeking.com/problem/OD_1218?from=github) / [字符串格式调整](https://www.codeseeking.com/problem/OD_1120?from=github) | — |  |
| [查找温度记录统计信息](https://www.codeseeking.com/problem/OD_1118?from=github) | 06-10 | 100分 | [数据中心最佳维护窗口](https://www.codeseeking.com/problem/OD_1124?from=github) / [小花获胜的奶茶](https://www.codeseeking.com/problem/OD_1186?from=github) | — |  |
| [内网IP有效性校验](https://www.codeseeking.com/problem/OD_1115?from=github) | 06-07 | 100分 | [IP地址分类识别](https://www.codeseeking.com/problem/OD_1096?from=github) / [IPv4 等长子网划分与自动分配系统](https://www.codeseeking.com/problem/OD_1167?from=github) | — |  |
| [Skill执行链完整性检测](https://www.codeseeking.com/problem/OD_1106?from=github) | 05-27 | 100分 | [美观的灯笼](https://www.codeseeking.com/problem/OD_1090?from=github) / [最长不连续子串](https://www.codeseeking.com/problem/OD_1165?from=github) | — |  |
| [简单表达式运算](https://www.codeseeking.com/problem/OD_1102?from=github) | 05-24 | 100分 | [信道资源分配与掩码运算](https://www.codeseeking.com/problem/OD_1175?from=github) / [日志规则逆波兰转换](https://www.codeseeking.com/problem/OD_1215?from=github) | — |  |
| [IP地址分类识别](https://www.codeseeking.com/problem/OD_1096?from=github) | 05-17 | 100分 | [内网IP有效性校验](https://www.codeseeking.com/problem/OD_1115?from=github) / [IPv4 等长子网划分与自动分配系统](https://www.codeseeking.com/problem/OD_1167?from=github) | — |  |
| [查找能被整除的最大整数](https://www.codeseeking.com/problem/OD_1093?from=github) | 05-13 | 100分 | [查找幸运数](https://www.codeseeking.com/problem/OD_1189?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/172160336) |
| [美观的灯笼](https://www.codeseeking.com/problem/OD_1090?from=github) | 05-10 | 100分 | [最长不连续子串](https://www.codeseeking.com/problem/OD_1165?from=github) / [Skill执行链完整性检测](https://www.codeseeking.com/problem/OD_1106?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/172096249) |
| [匹配命令行前缀的关键字](https://www.codeseeking.com/problem/OD_1081?from=github) | 05-06 | 100分 | [简单 URL 路径提取器](https://www.codeseeking.com/problem/OD_1205?from=github) | [实现 Trie (前缀树)](https://leetcode.cn/problems/implement-trie-prefix-tree/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/172033428) |
| [失灵的键盘](https://www.codeseeking.com/problem/OD_1066?from=github) | 04-15 | 100分 | [日志文件异常检测](https://www.codeseeking.com/problem/OD_1078?from=github) / [仓库盘点](https://www.codeseeking.com/problem/OD_1135?from=github) | [前 K 个高频元素](https://leetcode.cn/problems/top-k-frequent-elements/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171701517) |

### 哈希表（15 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [Token消耗排行榜](https://www.codeseeking.com/problem/OD_1246?from=github) | 11-18 | 100分 | [日志文件异常检测](https://www.codeseeking.com/problem/OD_1078?from=github) / [仓库盘点](https://www.codeseeking.com/problem/OD_1135?from=github) / [快递驿站计费系统](https://www.codeseeking.com/problem/OD_1187?from=github) | [前 K 个高频元素](https://leetcode.cn/problems/top-k-frequent-elements/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171046043) |
| [均衡调度](https://www.codeseeking.com/problem/OD_1210?from=github) | 09-27 | 100分 | [双系统资源类型调配](https://www.codeseeking.com/problem/OD_1119?from=github) / [终端设备档位差异统计](https://www.codeseeking.com/problem/OD_1129?from=github) | [两数之和](https://leetcode.cn/problems/two-sum/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171556490) |
| [简单 URL 路径提取器](https://www.codeseeking.com/problem/OD_1205?from=github) | 09-20 | 100分 | [空间占用计算](https://www.codeseeking.com/problem/OD_1084?from=github) / [匹配命令行前缀的关键字](https://www.codeseeking.com/problem/OD_1081?from=github) | [实现 Trie (前缀树)](https://leetcode.cn/problems/implement-trie-prefix-tree/description/) |  |
| [酒店服务记录分析](https://www.codeseeking.com/problem/OD_1150?from=github) | 07-19 | 100分 | [文档特征提取](https://www.codeseeking.com/problem/OD_1072?from=github) / [字符串处理](https://www.codeseeking.com/problem/OD_1123?from=github) | — |  |
| [谁没交卷](https://www.codeseeking.com/problem/OD_1147?from=github) | 07-15 | 100分 | — | [缺失的第一个正数](https://leetcode.cn/problems/first-missing-positive/description/) |  |
| [仓库盘点](https://www.codeseeking.com/problem/OD_1135?from=github) | 07-01 | 100分 | [日志文件异常检测](https://www.codeseeking.com/problem/OD_1078?from=github) / [失灵的键盘](https://www.codeseeking.com/problem/OD_1066?from=github) / [快递驿站计费系统](https://www.codeseeking.com/problem/OD_1187?from=github) | [前 K 个高频元素](https://leetcode.cn/problems/top-k-frequent-elements/description/) |  |
| [终端设备档位差异统计](https://www.codeseeking.com/problem/OD_1129?from=github) | 06-24 | 100分 | [均衡调度](https://www.codeseeking.com/problem/OD_1210?from=github) | [两数之和](https://leetcode.cn/problems/two-sum/description/) |  |
| [日志关键词统计](https://www.codeseeking.com/problem/OD_1126?from=github) | 06-22 | 100分 | [日志文件异常检测](https://www.codeseeking.com/problem/OD_1078?from=github) | — |  |
| [双系统资源类型调配](https://www.codeseeking.com/problem/OD_1119?from=github) | 06-10 | 200分 | [均衡调度](https://www.codeseeking.com/problem/OD_1210?from=github) | — |  |
| [小学生班长选举](https://www.codeseeking.com/problem/OD_1105?from=github) | 05-27 | 100分 | [小学生班长选举增强版](https://www.codeseeking.com/problem/OD_1074?from=github) | [多数元素](https://leetcode.cn/problems/majority-element/description/) |  |
| [日志文件异常检测](https://www.codeseeking.com/problem/OD_1078?from=github) | 04-29 | 100分 | [仓库盘点](https://www.codeseeking.com/problem/OD_1135?from=github) / [失灵的键盘](https://www.codeseeking.com/problem/OD_1066?from=github) / [快递驿站计费系统](https://www.codeseeking.com/problem/OD_1187?from=github) | [前 K 个高频元素](https://leetcode.cn/problems/top-k-frequent-elements/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171941843) |
| [文档特征提取](https://www.codeseeking.com/problem/OD_1072?from=github) | 04-22 | 100分 | [酒店服务记录分析](https://www.codeseeking.com/problem/OD_1150?from=github) | [字母异位词分组](https://leetcode.cn/problems/group-anagrams/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171863396) |
| [小学生班长选举增强版](https://www.codeseeking.com/problem/OD_1074?from=github) | 04-22 | 200分 | [小学生班长选举](https://www.codeseeking.com/problem/OD_1105?from=github) | [多数元素](https://leetcode.cn/problems/majority-element/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171891733) |
| [准备生日礼物](https://www.codeseeking.com/problem/OD_1087?from=github) | 04-08 | 100分 | [日期格式统一与排序](https://www.codeseeking.com/problem/OD_1148?from=github) | [两数之和](https://leetcode.cn/problems/two-sum/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171557096) |
| [空间占用计算](https://www.codeseeking.com/problem/OD_1084?from=github) | 04-01 | 100分 | [简单 URL 路径提取器](https://www.codeseeking.com/problem/OD_1205?from=github) / [部门绩效汇总](https://www.codeseeking.com/problem/OD_1185?from=github) / [告警抑制编排](https://www.codeseeking.com/problem/OD_1242?from=github) | [实现 Trie (前缀树)](https://leetcode.cn/problems/implement-trie-prefix-tree/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171556640) |

### 排序算法（15 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [充电站峰值负载预警](https://www.codeseeking.com/problem/OD_1276?from=github) | 12-23 | 100分 | [免打扰时段合并统计](https://www.codeseeking.com/problem/OD_1275?from=github) / [统计不重叠区间的个数](https://www.codeseeking.com/problem/OD_1133?from=github) / [设备ID区间合并](https://www.codeseeking.com/problem/OD_1264?from=github) | [合并区间](https://leetcode.cn/problems/merge-intervals/description/) |  |
| [装维任务调度](https://www.codeseeking.com/problem/OD_1269?from=github) | 12-13 | 200分 | [代码检视排班](https://www.codeseeking.com/problem/OD_1259?from=github) / [库存补货优先级排序](https://www.codeseeking.com/problem/OD_1240?from=github) | — |  |
| [设备ID区间合并](https://www.codeseeking.com/problem/OD_1264?from=github) | 12-09 | 100分 | [管线同类区段归并](https://www.codeseeking.com/problem/OD_1237?from=github) / [智能广播合并台号](https://www.codeseeking.com/problem/OD_1166?from=github) / [免打扰时段合并统计](https://www.codeseeking.com/problem/OD_1275?from=github) | [合并区间](https://leetcode.cn/problems/merge-intervals/description/) | [查看题解](https://blog.csdn.net/be_Newcode/article/details/172192902) |
| [代码检视排班](https://www.codeseeking.com/problem/OD_1259?from=github) | 12-02 | 100分 | [优化充电桩调度算法](https://www.codeseeking.com/problem/OD_1104?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171802208) |
| [近邻向量检索](https://www.codeseeking.com/problem/OD_1243?from=github) | 11-15 | 100分 | [分辨率排序](https://www.codeseeking.com/problem/OD_1070?from=github) / [库存补货优先级排序](https://www.codeseeking.com/problem/OD_1240?from=github) | [前 K 个高频元素](https://leetcode.cn/problems/top-k-frequent-elements/description/) |  |
| [管线同类区段归并](https://www.codeseeking.com/problem/OD_1237?from=github) | 11-11 | 100分 | [螳螂领地争霸](https://www.codeseeking.com/problem/OD_1190?from=github) / [智能广播合并台号](https://www.codeseeking.com/problem/OD_1166?from=github) / [设备ID区间合并](https://www.codeseeking.com/problem/OD_1264?from=github) | [合并区间](https://leetcode.cn/problems/merge-intervals/description/) |  |
| [工具慢调用均值](https://www.codeseeking.com/problem/OD_1238?from=github) | 11-11 | 100分 | [仓库盘点](https://www.codeseeking.com/problem/OD_1135?from=github) / [日志文件异常检测](https://www.codeseeking.com/problem/OD_1078?from=github) | — |  |
| [分组字符串排序](https://www.codeseeking.com/problem/OD_1224?from=github) | 10-14 | 100分 | [区分奇偶的数组排序](https://www.codeseeking.com/problem/OD_1156?from=github) / [货运装载顺序校验](https://www.codeseeking.com/problem/OD_1232?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171350424) |
| [库存补货优先级排序](https://www.codeseeking.com/problem/OD_1240?from=github) | 10-11 | 100分 | [分辨率排序](https://www.codeseeking.com/problem/OD_1070?from=github) / [省超足球比赛获胜队伍计算](https://www.codeseeking.com/problem/OD_1138?from=github) / [近邻向量检索](https://www.codeseeking.com/problem/OD_1243?from=github) / [小明养羊](https://www.codeseeking.com/problem/OD_1265?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171353686) |
| [螳螂领地争霸](https://www.codeseeking.com/problem/OD_1190?from=github) | 09-02 | 100分 | [统计不重叠区间的个数](https://www.codeseeking.com/problem/OD_1133?from=github) / [智能广播合并台号](https://www.codeseeking.com/problem/OD_1166?from=github) / [管线同类区段归并](https://www.codeseeking.com/problem/OD_1237?from=github) | [合并区间](https://leetcode.cn/problems/merge-intervals/description/) |  |
| [智能广播合并台号](https://www.codeseeking.com/problem/OD_1166?from=github) | 08-05 | 100分 | [螳螂领地争霸](https://www.codeseeking.com/problem/OD_1190?from=github) / [管线同类区段归并](https://www.codeseeking.com/problem/OD_1237?from=github) | [最长连续序列](https://leetcode.cn/problems/longest-consecutive-sequence/description/) |  |
| [区分奇偶的数组排序](https://www.codeseeking.com/problem/OD_1156?from=github) | 07-26 | 100分 | [链表数字游戏](https://www.codeseeking.com/problem/OD_1108?from=github) / [分组字符串排序](https://www.codeseeking.com/problem/OD_1224?from=github) | — |  |
| [最小极差分组](https://www.codeseeking.com/problem/OD_1132?from=github) | 06-28 | 100分 | — | — |  |
| [统计不重叠区间的个数](https://www.codeseeking.com/problem/OD_1133?from=github) | 06-28 | 100分 | [螳螂领地争霸](https://www.codeseeking.com/problem/OD_1190?from=github) / [最大化游戏试玩资格分发](https://www.codeseeking.com/problem/OD_1076?from=github) / [LLM推理批次最大化](https://www.codeseeking.com/problem/OD_1171?from=github) / [公路路灯覆盖](https://www.codeseeking.com/problem/OD_1261?from=github) | [合并区间](https://leetcode.cn/problems/merge-intervals/description/) |  |
| [分辨率排序](https://www.codeseeking.com/problem/OD_1070?from=github) | 04-19 | 100分 | [省超足球比赛获胜队伍计算](https://www.codeseeking.com/problem/OD_1138?from=github) / [库存补货优先级排序](https://www.codeseeking.com/problem/OD_1240?from=github) / [近邻向量检索](https://www.codeseeking.com/problem/OD_1243?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171749208) |

### 链表（2 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [手机桌面整理](https://www.codeseeking.com/problem/OD_1198?from=github) | 09-13 | 100分 | [操作历史管理器的撤销/重做能力](https://www.codeseeking.com/problem/OD_1079?from=github) | [LRU 缓存](https://leetcode.cn/problems/lru-cache/description/) |  |
| [操作历史管理器的撤销/重做能力](https://www.codeseeking.com/problem/OD_1079?from=github) | 04-29 | 100分 | [手机桌面整理](https://www.codeseeking.com/problem/OD_1198?from=github) | [LRU 缓存](https://leetcode.cn/problems/lru-cache/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171941862) |

### 深度优先搜索（5 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [矿区储量分析](https://www.codeseeking.com/problem/OD_1256?from=github) | 11-29 | 100分 | [炸弹人的雷区数量](https://www.codeseeking.com/problem/OD_1158?from=github) / [抗洪救灾](https://www.codeseeking.com/problem/OD_1182?from=github) | [岛屿数量](https://leetcode.cn/problems/number-of-islands/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171659332) |
| [魔法树能量收集](https://www.codeseeking.com/problem/OD_1253?from=github) | 11-25 | 100分 | [山区救援路线规划](https://www.codeseeking.com/problem/OD_1220?from=github) / [盘丝洞破阵寻珠](https://www.codeseeking.com/problem/OD_1134?from=github) | [路径总和 III](https://leetcode.cn/problems/path-sum-iii/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171440073) |
| [单词搜索计数](https://www.codeseeking.com/problem/OD_1188?from=github) | 08-30 | 200分 | [勇攀数字高峰](https://www.codeseeking.com/problem/OD_1086?from=github) | [单词搜索](https://leetcode.cn/problems/word-search/description/) |  |
| [抗洪救灾](https://www.codeseeking.com/problem/OD_1182?from=github) | 08-23 | 200分 | [炸弹人的雷区数量](https://www.codeseeking.com/problem/OD_1158?from=github) / [路由器网络连通性检测](https://www.codeseeking.com/problem/OD_1200?from=github) | [岛屿数量](https://leetcode.cn/problems/number-of-islands/description/) |  |
| [wifi设备网络规划](https://www.codeseeking.com/problem/OD_1071?from=github) | 04-19 | 200分 | [云服务安全策略最优选择](https://www.codeseeking.com/problem/OD_1131?from=github) / [智能家居模式调度优化](https://www.codeseeking.com/problem/OD_1176?from=github) | [N 皇后](https://leetcode.cn/problems/n-queens/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171863139) |

### 广度优先搜索（6 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [园区迷宫巡检](https://www.codeseeking.com/problem/OD_1274?from=github) | 12-20 | 100分 | [小菊的寻宝之旅](https://www.codeseeking.com/problem/OD_1208?from=github) / [迷宫相遇](https://www.codeseeking.com/problem/OD_1143?from=github) / [直捣黄龙](https://www.codeseeking.com/problem/OD_1089?from=github) | [腐烂的橘子](https://leetcode.cn/problems/rotting-oranges/description/) |  |
| [小菊的寻宝之旅](https://www.codeseeking.com/problem/OD_1208?from=github) | 09-23 | 100分 | [直捣黄龙](https://www.codeseeking.com/problem/OD_1089?from=github) / [迷宫相遇](https://www.codeseeking.com/problem/OD_1143?from=github) / [毕业旅行](https://www.codeseeking.com/problem/OD_1149?from=github) | [腐烂的橘子](https://leetcode.cn/problems/rotting-oranges/description/) |  |
| [软件依赖树](https://www.codeseeking.com/problem/OD_1146?from=github) | 07-12 | 200分 | [项目模块依赖构建顺序规划](https://www.codeseeking.com/problem/OD_1077?from=github) / [返回所有加载的AGENTS.md文件ID列表](https://www.codeseeking.com/problem/OD_1112?from=github) | [二叉树的层序遍历](https://leetcode.cn/problems/binary-tree-level-order-traversal/description/) |  |
| [迷宫相遇](https://www.codeseeking.com/problem/OD_1143?from=github) | 07-08 | 200分 | [直捣黄龙](https://www.codeseeking.com/problem/OD_1089?from=github) / [小菊的寻宝之旅](https://www.codeseeking.com/problem/OD_1208?from=github) / [园区迷宫巡检](https://www.codeseeking.com/problem/OD_1274?from=github) | [腐烂的橘子](https://leetcode.cn/problems/rotting-oranges/description/) |  |
| [社交网络相同爱好好友查询](https://www.codeseeking.com/problem/OD_1095?from=github) | 05-13 | 200分 | [社交网络消息转发](https://www.codeseeking.com/problem/OD_1216?from=github) / [小菊的寻宝之旅](https://www.codeseeking.com/problem/OD_1208?from=github) | [腐烂的橘子](https://leetcode.cn/problems/rotting-oranges/description/) |  |
| [直捣黄龙](https://www.codeseeking.com/problem/OD_1089?from=github) | 04-08 | 200分 | [小菊的寻宝之旅](https://www.codeseeking.com/problem/OD_1208?from=github) / [迷宫相遇](https://www.codeseeking.com/problem/OD_1143?from=github) | [腐烂的橘子](https://leetcode.cn/problems/rotting-oranges/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171701337) |

### 二分查找（7 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [智能仓储监控](https://www.codeseeking.com/problem/OD_1272?from=github) | 12-16 | 200分 | [港口运输](https://www.codeseeking.com/problem/OD_1231?from=github) / [末世分配资源包](https://www.codeseeking.com/problem/OD_1173?from=github) / [园区基站节能部署规划](https://www.codeseeking.com/problem/OD_1203?from=github) | — |  |
| [LLM模型路由请求统计](https://www.codeseeking.com/problem/OD_1268?from=github) | 12-13 | 100分 | — | [在排序数组中查找元素的第一个和最后一个位置](https://leetcode.cn/problems/find-first-and-last-position-of-element-in-sorted-array/description/) |  |
| [港口运输](https://www.codeseeking.com/problem/OD_1231?from=github) | 10-21 | 100分 | [末世分配资源包](https://www.codeseeking.com/problem/OD_1173?from=github) / [数据包分段传输的最小最大延迟](https://www.codeseeking.com/problem/OD_1128?from=github) / [园区基站节能部署规划](https://www.codeseeking.com/problem/OD_1203?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/170963329) |
| [坚果巧克力](https://www.codeseeking.com/problem/OD_1212?from=github) | 09-27 | 200分 | [园区基站节能部署规划](https://www.codeseeking.com/problem/OD_1203?from=github) / [相机对焦区域最优选择](https://www.codeseeking.com/problem/OD_1223?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171414146) |
| [园区基站节能部署规划](https://www.codeseeking.com/problem/OD_1203?from=github) | 09-16 | 200分 | [末世分配资源包](https://www.codeseeking.com/problem/OD_1173?from=github) / [数据包分段传输的最小最大延迟](https://www.codeseeking.com/problem/OD_1128?from=github) / [坚果巧克力](https://www.codeseeking.com/problem/OD_1212?from=github) | — |  |
| [末世分配资源包](https://www.codeseeking.com/problem/OD_1173?from=github) | 08-12 | 200分 | [数据包分段传输的最小最大延迟](https://www.codeseeking.com/problem/OD_1128?from=github) / [园区基站节能部署规划](https://www.codeseeking.com/problem/OD_1203?from=github) / [港口运输](https://www.codeseeking.com/problem/OD_1231?from=github) | — |  |
| [数据包分段传输的最小最大延迟](https://www.codeseeking.com/problem/OD_1128?from=github) | 06-22 | 200分 | [末世分配资源包](https://www.codeseeking.com/problem/OD_1173?from=github) / [园区基站节能部署规划](https://www.codeseeking.com/problem/OD_1203?from=github) / [港口运输](https://www.codeseeking.com/problem/OD_1231?from=github) | — |  |

### 普通树（11 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [山区救援路线规划](https://www.codeseeking.com/problem/OD_1220?from=github) | 11-01 | 200分 | [盘丝洞破阵寻珠](https://www.codeseeking.com/problem/OD_1134?from=github) / [魔法树能量收集](https://www.codeseeking.com/problem/OD_1253?from=github) | [路径总和 III](https://leetcode.cn/problems/path-sum-iii/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/170766025) |
| [深度奇偶前序筛选](https://www.codeseeking.com/problem/OD_1230?from=github) | 10-21 | 100分 | [盘丝洞破阵寻珠](https://www.codeseeking.com/problem/OD_1134?from=github) / [企业内部部门的最大层级](https://www.codeseeking.com/problem/OD_1109?from=github) | [二叉树的中序遍历](https://leetcode.cn/problems/binary-tree-inorder-traversal/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171081626) |
| [告警抑制编排](https://www.codeseeking.com/problem/OD_1242?from=github) | 10-11 | 200分 | [返回所有加载的AGENTS.md文件ID列表](https://www.codeseeking.com/problem/OD_1112?from=github) / [空间占用计算](https://www.codeseeking.com/problem/OD_1084?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171412476) |
| [部门绩效汇总](https://www.codeseeking.com/problem/OD_1185?from=github) | 08-26 | 200分 | [空间占用计算](https://www.codeseeking.com/problem/OD_1084?from=github) / [点亮战争迷雾](https://www.codeseeking.com/problem/OD_1179?from=github) | [二叉树的直径](https://leetcode.cn/problems/diameter-of-binary-tree/description/) |  |
| [获取二叉树第k层的数值](https://www.codeseeking.com/problem/OD_1172?from=github) | 08-12 | 100分 | [企业内部部门的最大层级](https://www.codeseeking.com/problem/OD_1109?from=github) / [返回所有加载的AGENTS.md文件ID列表](https://www.codeseeking.com/problem/OD_1112?from=github) | [二叉树的层序遍历](https://leetcode.cn/problems/binary-tree-level-order-traversal/description/) |  |
| [二叉树两节点间的最小跳数](https://www.codeseeking.com/problem/OD_1140?from=github) | 07-05 | 200分 | [企业内部部门的最大层级](https://www.codeseeking.com/problem/OD_1109?from=github) | [二叉树的最近公共祖先](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/description/) |  |
| [盘丝洞破阵寻珠](https://www.codeseeking.com/problem/OD_1134?from=github) | 06-28 | 200分 | [山区救援路线规划](https://www.codeseeking.com/problem/OD_1220?from=github) / [深度奇偶前序筛选](https://www.codeseeking.com/problem/OD_1230?from=github) / [魔法树能量收集](https://www.codeseeking.com/problem/OD_1253?from=github) | [路径总和 III](https://leetcode.cn/problems/path-sum-iii/description/) |  |
| [返回所有加载的AGENTS.md文件ID列表](https://www.codeseeking.com/problem/OD_1112?from=github) | 06-03 | 100分 | [获取二叉树第k层的数值](https://www.codeseeking.com/problem/OD_1172?from=github) / [软件依赖树](https://www.codeseeking.com/problem/OD_1146?from=github) / [告警抑制编排](https://www.codeseeking.com/problem/OD_1242?from=github) | [二叉树的层序遍历](https://leetcode.cn/problems/binary-tree-level-order-traversal/description/) |  |
| [企业内部部门的最大层级](https://www.codeseeking.com/problem/OD_1109?from=github) | 05-31 | 100分 | [获取二叉树第k层的数值](https://www.codeseeking.com/problem/OD_1172?from=github) / [二叉树两节点间的最小跳数](https://www.codeseeking.com/problem/OD_1140?from=github) | [二叉树的最大深度](https://leetcode.cn/problems/maximum-depth-of-binary-tree/description/) |  |
| [输出二叉树后序遍历结果](https://www.codeseeking.com/problem/OD_1098?from=github) | 05-17 | 200分 | — | [从前序与中序遍历序列构造二叉树](https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/description/) |  |
| [寻找重复子数据](https://www.codeseeking.com/problem/OD_1083?from=github) | 05-06 | 200分 | [部门绩效汇总](https://www.codeseeking.com/problem/OD_1185?from=github) | [对称二叉树](https://leetcode.cn/problems/symmetric-tree/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/172096106) |

### 图（13 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [受限并行度的流水线调度](https://www.codeseeking.com/problem/OD_1260?from=github) | 12-02 | 200分 | [流水线最短总时间](https://www.codeseeking.com/problem/OD_1245?from=github) / [项目模块依赖构建顺序规划](https://www.codeseeking.com/problem/OD_1077?from=github) | [课程表](https://leetcode.cn/problems/course-schedule/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171802396) |
| [流水线最短总时间](https://www.codeseeking.com/problem/OD_1245?from=github) | 11-15 | 200分 | [小花的AI Workflow设计](https://www.codeseeking.com/problem/OD_1228?from=github) / [项目模块依赖构建顺序规划](https://www.codeseeking.com/problem/OD_1077?from=github) / [受限并行度的流水线调度](https://www.codeseeking.com/problem/OD_1260?from=github) | [课程表](https://leetcode.cn/problems/course-schedule/description/) |  |
| [小花的AI Workflow设计](https://www.codeseeking.com/problem/OD_1228?from=github) | 10-18 | 100分 | [勇攀数字高峰](https://www.codeseeking.com/problem/OD_1086?from=github) / [项目模块依赖构建顺序规划](https://www.codeseeking.com/problem/OD_1077?from=github) / [流水线最短总时间](https://www.codeseeking.com/problem/OD_1245?from=github) | [课程表](https://leetcode.cn/problems/course-schedule/description/) | [查看题解](https://blog.csdn.net/be_Newcode/article/details/171137561) |
| [路由器网络连通性检测](https://www.codeseeking.com/problem/OD_1200?from=github) | 09-13 | 200分 | [炸弹人的雷区数量](https://www.codeseeking.com/problem/OD_1158?from=github) / [分析电网负载均衡](https://www.codeseeking.com/problem/OD_1122?from=github) / [计算碳排放减少量](https://www.codeseeking.com/problem/OD_1142?from=github) | [岛屿数量](https://leetcode.cn/problems/number-of-islands/description/) |  |
| [图的遍历](https://www.codeseeking.com/problem/OD_1196?from=github) | 09-09 | 100分 | [寻找孤立水站](https://www.codeseeking.com/problem/OD_1092?from=github) | — |  |
| [炸弹人的雷区数量](https://www.codeseeking.com/problem/OD_1158?from=github) | 07-26 | 200分 | [路由器网络连通性检测](https://www.codeseeking.com/problem/OD_1200?from=github) / [分析电网负载均衡](https://www.codeseeking.com/problem/OD_1122?from=github) / [计算碳排放减少量](https://www.codeseeking.com/problem/OD_1142?from=github) | [岛屿数量](https://leetcode.cn/problems/number-of-islands/description/) |  |
| [毕业旅行](https://www.codeseeking.com/problem/OD_1149?from=github) | 07-15 | 200分 | [小菊的寻宝之旅](https://www.codeseeking.com/problem/OD_1208?from=github) | — |  |
| [计算碳排放减少量](https://www.codeseeking.com/problem/OD_1142?from=github) | 07-08 | 100分 | [分析电网负载均衡](https://www.codeseeking.com/problem/OD_1122?from=github) / [炸弹人的雷区数量](https://www.codeseeking.com/problem/OD_1158?from=github) / [路由器网络连通性检测](https://www.codeseeking.com/problem/OD_1200?from=github) | [岛屿数量](https://leetcode.cn/problems/number-of-islands/description/) |  |
| [SQL记录拆分](https://www.codeseeking.com/problem/OD_1139?from=github) | 07-05 | 100分 | [路由器网络连通性检测](https://www.codeseeking.com/problem/OD_1200?from=github) / [炸弹人的雷区数量](https://www.codeseeking.com/problem/OD_1158?from=github) | [划分字母区间](https://leetcode.cn/problems/partition-labels/description/) |  |
| [分析电网负载均衡](https://www.codeseeking.com/problem/OD_1122?from=github) | 06-14 | 200分 | [计算碳排放减少量](https://www.codeseeking.com/problem/OD_1142?from=github) / [炸弹人的雷区数量](https://www.codeseeking.com/problem/OD_1158?from=github) / [路由器网络连通性检测](https://www.codeseeking.com/problem/OD_1200?from=github) | [岛屿数量](https://leetcode.cn/problems/number-of-islands/description/) |  |
| [资源二分类隔离判定](https://www.codeseeking.com/problem/OD_1113?from=github) | 06-03 | 200分 | — | — |  |
| [寻找孤立水站](https://www.codeseeking.com/problem/OD_1092?from=github) | 05-10 | 200分 | [社交网络消息转发](https://www.codeseeking.com/problem/OD_1216?from=github) / [图的遍历](https://www.codeseeking.com/problem/OD_1196?from=github) | [腐烂的橘子](https://leetcode.cn/problems/rotting-oranges/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/172160147) |
| [项目模块依赖构建顺序规划](https://www.codeseeking.com/problem/OD_1077?from=github) | 04-26 | 200分 | [软件依赖树](https://www.codeseeking.com/problem/OD_1146?from=github) / [魔法咒语组合](https://www.codeseeking.com/problem/OD_1141?from=github) / [流水线最短总时间](https://www.codeseeking.com/problem/OD_1245?from=github) / [受限并行度的流水线调度](https://www.codeseeking.com/problem/OD_1260?from=github) | [课程表](https://leetcode.cn/problems/course-schedule/description/) / [全排列](https://leetcode.cn/problems/permutations/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171941824) |

### 前缀和（8 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [水库水位监测](https://www.codeseeking.com/problem/OD_1273?from=github) | 12-20 | 100分 | [统计盈利目标区间](https://www.codeseeking.com/problem/OD_1111?from=github) / [魔法阵的能量收集](https://www.codeseeking.com/problem/OD_1110?from=github) | [和为 K 的子数组](https://leetcode.cn/problems/subarray-sum-equals-k/description/) |  |
| [账户流水查询](https://www.codeseeking.com/problem/OD_1252?from=github) | 11-25 | 100分 | — | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171440050) |
| [寻找服务器组的最小差值下标](https://www.codeseeking.com/problem/OD_1234?from=github) | 11-08 | 100分 | [查找最佳充电策略](https://www.codeseeking.com/problem/OD_1168?from=github) | [除自身以外数组的乘积](https://leetcode.cn/problems/product-of-array-except-self/description/) | [查看题解](https://blog.csdn.net/be_Newcode/article/details/170420597) |
| [相机对焦区域最优选择](https://www.codeseeking.com/problem/OD_1223?from=github) | 11-04 | 200分 | [坚果巧克力](https://www.codeseeking.com/problem/OD_1212?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/170653677) |
| [获取利润第K大的值](https://www.codeseeking.com/problem/OD_1219?from=github) | 11-01 | 100分 | [统计盈利目标区间](https://www.codeseeking.com/problem/OD_1111?from=github) / [仓库查询](https://www.codeseeking.com/problem/OD_1183?from=github) / [货运装载顺序校验](https://www.codeseeking.com/problem/OD_1232?from=github) | [数组中的第K个最大元素](https://leetcode.cn/problems/kth-largest-element-in-an-array/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/170703427) |
| [数据中心最佳维护时间窗](https://www.codeseeking.com/problem/OD_1211?from=github) | 09-27 | 100分 | [数据中心最佳维护窗口](https://www.codeseeking.com/problem/OD_1124?from=github) / [基于上报数据的实时最大值](https://www.codeseeking.com/problem/OD_1160?from=github) / [矿区最短开采段](https://www.codeseeking.com/problem/OD_1239?from=github) | [滑动窗口最大值](https://leetcode.cn/problems/sliding-window-maximum/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171413665) |
| [统计盈利目标区间](https://www.codeseeking.com/problem/OD_1111?from=github) | 06-03 | 100分 | [魔法阵的能量收集](https://www.codeseeking.com/problem/OD_1110?from=github) / [获取利润第K大的值](https://www.codeseeking.com/problem/OD_1219?from=github) / [水库水位监测](https://www.codeseeking.com/problem/OD_1273?from=github) | [和为 K 的子数组](https://leetcode.cn/problems/subarray-sum-equals-k/description/) |  |
| [魔法阵的能量收集](https://www.codeseeking.com/problem/OD_1110?from=github) | 05-31 | 200分 | [统计盈利目标区间](https://www.codeseeking.com/problem/OD_1111?from=github) / [水库水位监测](https://www.codeseeking.com/problem/OD_1273?from=github) | [和为 K 的子数组](https://leetcode.cn/problems/subarray-sum-equals-k/description/) |  |

### 滑动窗口和双指针（18 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [基因序列最短包含片段](https://www.codeseeking.com/problem/OD_1277?from=github) | 12-23 | 100分 | [小牛牛超市选品](https://www.codeseeking.com/problem/OD_1181?from=github) / [生鲜礼盒打包](https://www.codeseeking.com/problem/OD_1267?from=github) / [最长稳定监控时段](https://www.codeseeking.com/problem/OD_1255?from=github) | [最小覆盖子串](https://leetcode.cn/problems/minimum-window-substring/description/) |  |
| [温度采集站的最长稳定区间](https://www.codeseeking.com/problem/OD_1271?from=github) | 12-16 | 100分 | [最长稳定监控时段](https://www.codeseeking.com/problem/OD_1255?from=github) / [提交性能异常定位](https://www.codeseeking.com/problem/OD_1247?from=github) | [滑动窗口最大值](https://leetcode.cn/problems/sliding-window-maximum/description/) |  |
| [生鲜礼盒打包](https://www.codeseeking.com/problem/OD_1267?from=github) | 12-13 | 100分 | [最长稳定监控时段](https://www.codeseeking.com/problem/OD_1255?from=github) / [基站低能耗时段统计](https://www.codeseeking.com/problem/OD_1177?from=github) / [统计能源使用时段](https://www.codeseeking.com/problem/OD_1154?from=github) | [无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/description/) |  |
| [最长稳定监控时段](https://www.codeseeking.com/problem/OD_1255?from=github) | 11-29 | 100分 | [基站低能耗时段统计](https://www.codeseeking.com/problem/OD_1177?from=github) / [矿区最短开采段](https://www.codeseeking.com/problem/OD_1239?from=github) / [温度采集站的最长稳定区间](https://www.codeseeking.com/problem/OD_1271?from=github) | [无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171659151) |
| [提交性能异常定位](https://www.codeseeking.com/problem/OD_1247?from=github) | 11-18 | 100分 | [矿区最短开采段](https://www.codeseeking.com/problem/OD_1239?from=github) / [快递传送带分拣](https://www.codeseeking.com/problem/OD_1241?from=github) / [数据中心最佳维护时间窗](https://www.codeseeking.com/problem/OD_1211?from=github) | [滑动窗口最大值](https://leetcode.cn/problems/sliding-window-maximum/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171046130) |
| [矿区最短开采段](https://www.codeseeking.com/problem/OD_1239?from=github) | 11-11 | 200分 | [数据中心最佳维护时间窗](https://www.codeseeking.com/problem/OD_1211?from=github) / [基站低能耗时段统计](https://www.codeseeking.com/problem/OD_1177?from=github) / [快递传送带分拣](https://www.codeseeking.com/problem/OD_1241?from=github) | [滑动窗口最大值](https://leetcode.cn/problems/sliding-window-maximum/description/) |  |
| [HTTP 访问日志峰值请求数](https://www.codeseeking.com/problem/OD_1235?from=github) | 11-08 | 100分 | [基站低能耗时段统计](https://www.codeseeking.com/problem/OD_1177?from=github) / [统计能源使用时段](https://www.codeseeking.com/problem/OD_1154?from=github) | [无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/170426889) |
| [汽车出行路线重复检测](https://www.codeseeking.com/problem/OD_1221?from=github) | 11-04 | 100分 | [小学英语老师批改作文](https://www.codeseeking.com/problem/OD_1099?from=github) / [统计能源使用时段](https://www.codeseeking.com/problem/OD_1154?from=github) | [无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/170498176) |
| [快递传送带分拣](https://www.codeseeking.com/problem/OD_1241?from=github) | 10-11 | 100分 | [矿区最短开采段](https://www.codeseeking.com/problem/OD_1239?from=github) / [数据中心最佳维护时间窗](https://www.codeseeking.com/problem/OD_1211?from=github) / [提交性能异常定位](https://www.codeseeking.com/problem/OD_1247?from=github) | [滑动窗口最大值](https://leetcode.cn/problems/sliding-window-maximum/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171354068) |
| [小花获胜的奶茶](https://www.codeseeking.com/problem/OD_1186?from=github) | 08-30 | 100分 | [数据中心最佳维护窗口](https://www.codeseeking.com/problem/OD_1124?from=github) / [查找最佳充电策略](https://www.codeseeking.com/problem/OD_1168?from=github) | [找到字符串中所有字母异位词](https://leetcode.cn/problems/find-all-anagrams-in-a-string/description/) |  |
| [字符串回文判断](https://www.codeseeking.com/problem/OD_1184?from=github) | 08-26 | 100分 | — | [最长回文子串](https://leetcode.cn/problems/longest-palindromic-substring/description/) |  |
| [基站低能耗时段统计](https://www.codeseeking.com/problem/OD_1177?from=github) | 08-19 | 100分 | [统计能源使用时段](https://www.codeseeking.com/problem/OD_1154?from=github) / [小牛牛超市选品](https://www.codeseeking.com/problem/OD_1181?from=github) / [HTTP 访问日志峰值请求数](https://www.codeseeking.com/problem/OD_1235?from=github) | [无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/description/) |  |
| [查找最佳充电策略](https://www.codeseeking.com/problem/OD_1168?from=github) | 08-09 | 100分 | [数据中心最佳维护窗口](https://www.codeseeking.com/problem/OD_1124?from=github) / [小花获胜的奶茶](https://www.codeseeking.com/problem/OD_1186?from=github) / [寻找服务器组的最小差值下标](https://www.codeseeking.com/problem/OD_1234?from=github) | [找到字符串中所有字母异位词](https://leetcode.cn/problems/find-all-anagrams-in-a-string/description/) |  |
| [统计能源使用时段](https://www.codeseeking.com/problem/OD_1154?from=github) | 07-22 | 100分 | [小学英语老师批改作文](https://www.codeseeking.com/problem/OD_1099?from=github) / [基站低能耗时段统计](https://www.codeseeking.com/problem/OD_1177?from=github) / [HTTP 访问日志峰值请求数](https://www.codeseeking.com/problem/OD_1235?from=github) | [无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/description/) |  |
| [奇偶三数之和](https://www.codeseeking.com/problem/OD_1136?from=github) | 07-01 | 100分 | — | [三数之和](https://leetcode.cn/problems/3sum/description/) |  |
| [收集灵草](https://www.codeseeking.com/problem/OD_1137?from=github) | 07-01 | 200分 | [战士技能规划设计](https://www.codeseeking.com/problem/OD_1164?from=github) | [最大子数组和](https://leetcode.cn/problems/maximum-subarray/description/) |  |
| [数据中心最佳维护窗口](https://www.codeseeking.com/problem/OD_1124?from=github) | 06-17 | 100分 | [查找最佳充电策略](https://www.codeseeking.com/problem/OD_1168?from=github) / [小花获胜的奶茶](https://www.codeseeking.com/problem/OD_1186?from=github) / [数据中心最佳维护时间窗](https://www.codeseeking.com/problem/OD_1211?from=github) | [找到字符串中所有字母异位词](https://leetcode.cn/problems/find-all-anagrams-in-a-string/description/) |  |
| [小学英语老师批改作文](https://www.codeseeking.com/problem/OD_1099?from=github) | 05-20 | 100分 | [统计能源使用时段](https://www.codeseeking.com/problem/OD_1154?from=github) / [汽车出行路线重复检测](https://www.codeseeking.com/problem/OD_1221?from=github) | [无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/description/) |  |

### 队列与栈（8 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [河流水系流量评估](https://www.codeseeking.com/problem/OD_1222?from=github) | 11-04 | 100分 | [日志规则逆波兰转换](https://www.codeseeking.com/problem/OD_1215?from=github) | [字符串解码](https://leetcode.cn/problems/decode-string/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/170653113) |
| [日志规则逆波兰转换](https://www.codeseeking.com/problem/OD_1215?from=github) | 10-28 | 100分 | [简单表达式运算](https://www.codeseeking.com/problem/OD_1102?from=github) / [河流水系流量评估](https://www.codeseeking.com/problem/OD_1222?from=github) | [字符串解码](https://leetcode.cn/problems/decode-string/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/170766963) |
| [AI推理任务并行额度最大值](https://www.codeseeking.com/problem/OD_1217?from=github) | 10-28 | 200分 | [物流仓库货物调配优化](https://www.codeseeking.com/problem/OD_1082?from=github) / [矩阵中最大的同元素矩形面积](https://www.codeseeking.com/problem/OD_1248?from=github) | [柱状图中最大的矩形](https://leetcode.cn/problems/largest-rectangle-in-histogram/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/170810527) |
| [仓储货物有序出库](https://www.codeseeking.com/problem/OD_1192?from=github) | 09-06 | 100分 | [消消乐-能量对撞](https://www.codeseeking.com/problem/OD_1159?from=github) | — |  |
| [消消乐-能量对撞](https://www.codeseeking.com/problem/OD_1159?from=github) | 07-29 | 100分 | [仓储货物有序出库](https://www.codeseeking.com/problem/OD_1192?from=github) | [有效的括号](https://leetcode.cn/problems/valid-parentheses/description/) |  |
| [查找满足条件的数据包](https://www.codeseeking.com/problem/OD_1145?from=github) | 07-12 | 100分 | [数据包优先级窗口查找](https://www.codeseeking.com/problem/OD_1094?from=github) / [端口流量统计](https://www.codeseeking.com/problem/OD_1075?from=github) | [每日温度](https://leetcode.cn/problems/daily-temperatures/description/) |  |
| [数据包优先级窗口查找](https://www.codeseeking.com/problem/OD_1094?from=github) | 05-13 | 100分 | [端口流量统计](https://www.codeseeking.com/problem/OD_1075?from=github) / [查找满足条件的数据包](https://www.codeseeking.com/problem/OD_1145?from=github) | [每日温度](https://leetcode.cn/problems/daily-temperatures/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/172160495) |
| [端口流量统计](https://www.codeseeking.com/problem/OD_1075?from=github) | 04-26 | 100分 | [数据包优先级窗口查找](https://www.codeseeking.com/problem/OD_1094?from=github) / [查找满足条件的数据包](https://www.codeseeking.com/problem/OD_1145?from=github) | [每日温度](https://leetcode.cn/problems/daily-temperatures/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171891934) |

### 堆（2 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [仓库查询](https://www.codeseeking.com/problem/OD_1183?from=github) | 08-26 | 100分 | [优化充电桩调度算法](https://www.codeseeking.com/problem/OD_1104?from=github) | [数据流的中位数](https://leetcode.cn/problems/find-median-from-data-stream/description/) |  |
| [优化充电桩调度算法](https://www.codeseeking.com/problem/OD_1104?from=github) | 05-24 | 200分 | [路口等待时间](https://www.codeseeking.com/problem/OD_1161?from=github) / [仓库查询](https://www.codeseeking.com/problem/OD_1183?from=github) / [代码检视排班](https://www.codeseeking.com/problem/OD_1259?from=github) | [数组中的第K个最大元素](https://leetcode.cn/problems/kth-largest-element-in-an-array/description/) |  |

### 递归和分治（9 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [AI大模型任务分片](https://www.codeseeking.com/problem/OD_1258?from=github) | 12-02 | 100分 | — | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171801937) |
| [货运装载顺序校验](https://www.codeseeking.com/problem/OD_1232?from=github) | 10-21 | 200分 | [获取利润第K大的值](https://www.codeseeking.com/problem/OD_1219?from=github) / [分组字符串排序](https://www.codeseeking.com/problem/OD_1224?from=github) | [排序链表](https://leetcode.cn/problems/sort-list/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/170963940) |
| [递增差排列](https://www.codeseeking.com/problem/OD_1206?from=github) | 09-20 | 200分 | [魔法咒语组合](https://www.codeseeking.com/problem/OD_1141?from=github) | [全排列](https://leetcode.cn/problems/permutations/description/) |  |
| [统计特殊数字](https://www.codeseeking.com/problem/OD_1201?from=github) | 09-16 | 100分 | — | [组合总和](https://leetcode.cn/problems/combination-sum/description/) |  |
| [受限任务分配](https://www.codeseeking.com/problem/OD_1197?from=github) | 09-09 | 200分 | — | — |  |
| [智能家居模式调度优化](https://www.codeseeking.com/problem/OD_1176?from=github) | 08-16 | 200分 | [云服务安全策略最优选择](https://www.codeseeking.com/problem/OD_1131?from=github) / [wifi设备网络规划](https://www.codeseeking.com/problem/OD_1071?from=github) | [子集](https://leetcode.cn/problems/subsets/description/) |  |
| [魔法咒语组合](https://www.codeseeking.com/problem/OD_1141?from=github) | 07-08 | 100分 | [递增差排列](https://www.codeseeking.com/problem/OD_1206?from=github) / [项目模块依赖构建顺序规划](https://www.codeseeking.com/problem/OD_1077?from=github) | [全排列](https://leetcode.cn/problems/permutations/description/) |  |
| [云服务安全策略最优选择](https://www.codeseeking.com/problem/OD_1131?from=github) | 06-24 | 200分 | [wifi设备网络规划](https://www.codeseeking.com/problem/OD_1071?from=github) / [智能家居模式调度优化](https://www.codeseeking.com/problem/OD_1176?from=github) / [球队阵容规划](https://www.codeseeking.com/problem/OD_1263?from=github) | [子集](https://leetcode.cn/problems/subsets/description/) |  |
| [麻将基本胡牌型判断](https://www.codeseeking.com/problem/OD_1097?from=github) | 05-17 | 100分 | — | [组合总和](https://leetcode.cn/problems/combination-sum/description/) |  |

### 贪心算法（5 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [公路路灯覆盖](https://www.codeseeking.com/problem/OD_1261?from=github) | 12-06 | 100分 | [统计不重叠区间的个数](https://www.codeseeking.com/problem/OD_1133?from=github) | [合并区间](https://leetcode.cn/problems/merge-intervals/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171987060) |
| [视频监控系统](https://www.codeseeking.com/problem/OD_1214?from=github) | 10-25 | 100分 | — | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/170847974) |
| [LLM推理批次最大化](https://www.codeseeking.com/problem/OD_1171?from=github) | 08-12 | 100分 | [最大化游戏试玩资格分发](https://www.codeseeking.com/problem/OD_1076?from=github) / [统计不重叠区间的个数](https://www.codeseeking.com/problem/OD_1133?from=github) | [合并区间](https://leetcode.cn/problems/merge-intervals/description/) |  |
| [物流仓库货物调配优化](https://www.codeseeking.com/problem/OD_1082?from=github) | 05-07 | 100分 | [AI推理任务并行额度最大值](https://www.codeseeking.com/problem/OD_1217?from=github) / [矩阵中最大的同元素矩形面积](https://www.codeseeking.com/problem/OD_1248?from=github) | [柱状图中最大的矩形](https://leetcode.cn/problems/largest-rectangle-in-histogram/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/172033590) |
| [最大化游戏试玩资格分发](https://www.codeseeking.com/problem/OD_1076?from=github) | 04-26 | 100分 | [LLM推理批次最大化](https://www.codeseeking.com/problem/OD_1171?from=github) / [统计不重叠区间的个数](https://www.codeseeking.com/problem/OD_1133?from=github) | [合并区间](https://leetcode.cn/problems/merge-intervals/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171892114) |

### 位运算和数学（17 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [社交网络消息转发](https://www.codeseeking.com/problem/OD_1216?from=github) | 10-28 | 100分 | [寻找孤立水站](https://www.codeseeking.com/problem/OD_1092?from=github) / [社交网络相同爱好好友查询](https://www.codeseeking.com/problem/OD_1095?from=github) | [腐烂的橘子](https://leetcode.cn/problems/rotting-oranges/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/170807581) |
| [社区赢手机比赛](https://www.codeseeking.com/problem/OD_1229?from=github) | 10-18 | 200分 | [最小代价完成论文评审](https://www.codeseeking.com/problem/OD_1155?from=github) | [子集](https://leetcode.cn/problems/subsets/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171137443) |
| [世界杯徽章换购](https://www.codeseeking.com/problem/OD_1207?from=github) | 09-23 | 100分 | [物流运输队列调度优化](https://www.codeseeking.com/problem/OD_1227?from=github) | — |  |
| [受限序列重排](https://www.codeseeking.com/problem/OD_1199?from=github) | 09-13 | 100分 | [获取大写字母瓷砖拼出独特图案数量](https://www.codeseeking.com/problem/OD_1080?from=github) | [全排列](https://leetcode.cn/problems/permutations/description/) |  |
| [嵌入式传感器寄存器数据解析](https://www.codeseeking.com/problem/OD_1194?from=github) | 09-06 | 200分 | [8位LED控制器](https://www.codeseeking.com/problem/OD_1069?from=github) | — |  |
| [大整数位序反转](https://www.codeseeking.com/problem/OD_1178?from=github) | 08-19 | 100分 | [数字系统转换器](https://www.codeseeking.com/problem/OD_1157?from=github) | [两数相加](https://leetcode.cn/problems/add-two-numbers/description/) |  |
| [电池充电时间计算](https://www.codeseeking.com/problem/OD_1174?from=github) | 08-16 | 100分 | [计算电动车续航里程](https://www.codeseeking.com/problem/OD_1162?from=github) | — |  |
| [信道资源分配与掩码运算](https://www.codeseeking.com/problem/OD_1175?from=github) | 08-16 | 100分 | [8位LED控制器](https://www.codeseeking.com/problem/OD_1069?from=github) / [简单表达式运算](https://www.codeseeking.com/problem/OD_1102?from=github) | — |  |
| [IPv4 等长子网划分与自动分配系统](https://www.codeseeking.com/problem/OD_1167?from=github) | 08-05 | 200分 | [IP地址分类识别](https://www.codeseeking.com/problem/OD_1096?from=github) / [内网IP有效性校验](https://www.codeseeking.com/problem/OD_1115?from=github) | — |  |
| [计算电动车续航里程](https://www.codeseeking.com/problem/OD_1162?from=github) | 08-02 | 100分 | [电池充电时间计算](https://www.codeseeking.com/problem/OD_1174?from=github) | — |  |
| [数字系统转换器](https://www.codeseeking.com/problem/OD_1157?from=github) | 07-26 | 100分 | [大整数位序反转](https://www.codeseeking.com/problem/OD_1178?from=github) / [进制转换后自定义排序](https://www.codeseeking.com/problem/OD_1121?from=github) | [两数相加](https://leetcode.cn/problems/add-two-numbers/description/) |  |
| [最小代价完成论文评审](https://www.codeseeking.com/problem/OD_1155?from=github) | 07-22 | 200分 | [云南菌子加工](https://www.codeseeking.com/problem/OD_1170?from=github) / [无人机巡检航线规划](https://www.codeseeking.com/problem/OD_1191?from=github) / [社区赢手机比赛](https://www.codeseeking.com/problem/OD_1229?from=github) | [子集](https://leetcode.cn/problems/subsets/description/) |  |
| [预测新能源发电量](https://www.codeseeking.com/problem/OD_1127?from=github) | 06-22 | 100分 | — | — |  |
| [数组按二进制比特排序](https://www.codeseeking.com/problem/OD_1125?from=github) | 06-17 | 200分 | [矩阵螺旋遍历与二进制特征](https://www.codeseeking.com/problem/OD_1202?from=github) / [等距二进制判断](https://www.codeseeking.com/problem/OD_1100?from=github) | — |  |
| [进制转换后自定义排序](https://www.codeseeking.com/problem/OD_1121?from=github) | 06-14 | 100分 | [数字系统转换器](https://www.codeseeking.com/problem/OD_1157?from=github) | — |  |
| [等距二进制判断](https://www.codeseeking.com/problem/OD_1100?from=github) | 05-20 | 100分 | [数组按二进制比特排序](https://www.codeseeking.com/problem/OD_1125?from=github) | — |  |
| [8位LED控制器](https://www.codeseeking.com/problem/OD_1069?from=github) | 04-19 | 100分 | [嵌入式传感器寄存器数据解析](https://www.codeseeking.com/problem/OD_1194?from=github) / [信道资源分配与掩码运算](https://www.codeseeking.com/problem/OD_1175?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171748994) |

### 动态规划基础模型（9 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [拼豆跳塔](https://www.codeseeking.com/problem/OD_1266?from=github) | 12-09 | 200分 | [最长连续消息子序列](https://www.codeseeking.com/problem/OD_1257?from=github) / [瓷器展览布展方案](https://www.codeseeking.com/problem/OD_1250?from=github) | [最长递增子序列](https://leetcode.cn/problems/longest-increasing-subsequence/description/) | [查看题解](https://blog.csdn.net/be_Newcode/article/details/172192958) |
| [球队阵容规划](https://www.codeseeking.com/problem/OD_1263?from=github) | 12-06 | 200分 | [云服务安全策略最优选择](https://www.codeseeking.com/problem/OD_1131?from=github) | [子集](https://leetcode.cn/problems/subsets/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171987268) |
| [最长连续消息子序列](https://www.codeseeking.com/problem/OD_1257?from=github) | 11-29 | 200分 | [瓷器展览布展方案](https://www.codeseeking.com/problem/OD_1250?from=github) / [最小请求间隔限流策略](https://www.codeseeking.com/problem/OD_1103?from=github) / [拼豆跳塔](https://www.codeseeking.com/problem/OD_1266?from=github) | [最长递增子序列](https://leetcode.cn/problems/longest-increasing-subsequence/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171659523) |
| [搬家旧物大出清](https://www.codeseeking.com/problem/OD_1254?from=github) | 11-25 | 200分 | — | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171440089) |
| [瓷器展览布展方案](https://www.codeseeking.com/problem/OD_1250?from=github) | 11-22 | 100分 | [最小请求间隔限流策略](https://www.codeseeking.com/problem/OD_1103?from=github) | [最长递增子序列](https://leetcode.cn/problems/longest-increasing-subsequence/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171246937) |
| [商品计税金额计算](https://www.codeseeking.com/problem/OD_1251?from=github) | 11-22 | 200分 | [自由摄影师的最大收益](https://www.codeseeking.com/problem/OD_1209?from=github) / [最佳任务统筹](https://www.codeseeking.com/problem/OD_1116?from=github) | [分割等和子集](https://leetcode.cn/problems/partition-equal-subset-sum/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171246757) |
| [自由摄影师的最大收益](https://www.codeseeking.com/problem/OD_1209?from=github) | 09-23 | 200分 | [最佳任务统筹](https://www.codeseeking.com/problem/OD_1116?from=github) / [多模型版本的最优调度](https://www.codeseeking.com/problem/OD_1101?from=github) / [商品计税金额计算](https://www.codeseeking.com/problem/OD_1251?from=github) | [分割等和子集](https://leetcode.cn/problems/partition-equal-subset-sum/description/) |  |
| [最佳任务统筹](https://www.codeseeking.com/problem/OD_1116?from=github) | 06-07 | 200分 | [自由摄影师的最大收益](https://www.codeseeking.com/problem/OD_1209?from=github) / [多模型版本的最优调度](https://www.codeseeking.com/problem/OD_1101?from=github) / [商品计税金额计算](https://www.codeseeking.com/problem/OD_1251?from=github) | [分割等和子集](https://leetcode.cn/problems/partition-equal-subset-sum/description/) |  |
| [多模型版本的最优调度](https://www.codeseeking.com/problem/OD_1101?from=github) | 05-20 | 200分 | [最佳任务统筹](https://www.codeseeking.com/problem/OD_1116?from=github) / [自由摄影师的最大收益](https://www.codeseeking.com/problem/OD_1209?from=github) | [零钱兑换](https://leetcode.cn/problems/coin-change/description/) |  |

### 线性 & 区间问题（6 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [演出场馆档期排班收益](https://www.codeseeking.com/problem/OD_1278?from=github) | 12-23 | 200分 | [小明的顺风车](https://www.codeseeking.com/problem/OD_1152?from=github) / [最大化游戏试玩资格分发](https://www.codeseeking.com/problem/OD_1076?from=github) / [LLM推理批次最大化](https://www.codeseeking.com/problem/OD_1171?from=github) | [打家劫舍](https://leetcode.cn/problems/house-robber/description/) |  |
| [少儿爬山闯关积分游戏](https://www.codeseeking.com/problem/OD_1193?from=github) | 09-06 | 100分 | [直线冲刺](https://www.codeseeking.com/problem/OD_1180?from=github) / [充电桩最优布局规划](https://www.codeseeking.com/problem/OD_1107?from=github) | [爬楼梯](https://leetcode.cn/problems/climbing-stairs/description/) |  |
| [战士技能规划设计](https://www.codeseeking.com/problem/OD_1164?from=github) | 08-02 | 200分 | [收集灵草](https://www.codeseeking.com/problem/OD_1137?from=github) | [除了自身以外数组的乘积](https://leetcode.cn/problems/product-of-array-except-self/description/) |  |
| [小明的顺风车](https://www.codeseeking.com/problem/OD_1152?from=github) | 07-19 | 200分 | [最大化游戏试玩资格分发](https://www.codeseeking.com/problem/OD_1076?from=github) / [LLM推理批次最大化](https://www.codeseeking.com/problem/OD_1171?from=github) / [演出场馆档期排班收益](https://www.codeseeking.com/problem/OD_1278?from=github) | [打家劫舍](https://leetcode.cn/problems/house-robber/description/) |  |
| [充电桩最优布局规划](https://www.codeseeking.com/problem/OD_1107?from=github) | 05-27 | 200分 | [最小请求间隔限流策略](https://www.codeseeking.com/problem/OD_1103?from=github) / [少儿爬山闯关积分游戏](https://www.codeseeking.com/problem/OD_1193?from=github) | [打家劫舍](https://leetcode.cn/problems/house-robber/description/) |  |
| [最小请求间隔限流策略](https://www.codeseeking.com/problem/OD_1103?from=github) | 05-24 | 100分 | [充电桩最优布局规划](https://www.codeseeking.com/problem/OD_1107?from=github) / [瓷器展览布展方案](https://www.codeseeking.com/problem/OD_1250?from=github) | [最长递增子序列](https://leetcode.cn/problems/longest-increasing-subsequence/description/) |  |

### 状压、计数 & 数位问题（6 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [订单配送路径规划](https://www.codeseeking.com/problem/OD_1236?from=github) | 11-08 | 200分 | [无人机巡检航线规划](https://www.codeseeking.com/problem/OD_1191?from=github) / [云南菌子加工](https://www.codeseeking.com/problem/OD_1170?from=github) / [进化长廊展示](https://www.codeseeking.com/problem/OD_1233?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/170495660) |
| [进化长廊展示](https://www.codeseeking.com/problem/OD_1233?from=github) | 10-25 | 200分 | [无人机巡检航线规划](https://www.codeseeking.com/problem/OD_1191?from=github) / [云南菌子加工](https://www.codeseeking.com/problem/OD_1170?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/170909233) |
| [模减合并方案数](https://www.codeseeking.com/problem/OD_1226?from=github) | 10-14 | 200分 | — | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171180112) |
| [无人机巡检航线规划](https://www.codeseeking.com/problem/OD_1191?from=github) | 09-02 | 200分 | [订单配送路径规划](https://www.codeseeking.com/problem/OD_1236?from=github) / [云南菌子加工](https://www.codeseeking.com/problem/OD_1170?from=github) / [进化长廊展示](https://www.codeseeking.com/problem/OD_1233?from=github) | — |  |
| [云南菌子加工](https://www.codeseeking.com/problem/OD_1170?from=github) | 08-09 | 200分 | [无人机巡检航线规划](https://www.codeseeking.com/problem/OD_1191?from=github) / [最小代价完成论文评审](https://www.codeseeking.com/problem/OD_1155?from=github) / [进化长廊展示](https://www.codeseeking.com/problem/OD_1233?from=github) | — |  |
| [获取大写字母瓷砖拼出独特图案数量](https://www.codeseeking.com/problem/OD_1080?from=github) | 04-29 | 200分 | [受限序列重排](https://www.codeseeking.com/problem/OD_1199?from=github) | [全排列](https://leetcode.cn/problems/permutations/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/172033240) |

### 树形、图上、概率 & 博弈问题（2 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [点亮战争迷雾](https://www.codeseeking.com/problem/OD_1179?from=github) | 08-19 | 200分 | [部门绩效汇总](https://www.codeseeking.com/problem/OD_1185?from=github) | [二叉树中的最大路径和](https://leetcode.cn/problems/binary-tree-maximum-path-sum/description/) |  |
| [勇攀数字高峰](https://www.codeseeking.com/problem/OD_1086?from=github) | 04-01 | 200分 | [单词搜索计数](https://www.codeseeking.com/problem/OD_1188?from=github) / [小花的AI Workflow设计](https://www.codeseeking.com/problem/OD_1228?from=github) | [不同路径](https://leetcode.cn/problems/unique-paths/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171557082) |

### 模拟（26 题）

| 题目 | 考期 | 分值 | 站内同类题 | 力扣 Hot100 映射 | CSDN 题解 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [免打扰时段合并统计](https://www.codeseeking.com/problem/OD_1275?from=github) | 12-20 | 200分 | [设备ID区间合并](https://www.codeseeking.com/problem/OD_1264?from=github) / [管线同类区段归并](https://www.codeseeking.com/problem/OD_1237?from=github) / [智能广播合并台号](https://www.codeseeking.com/problem/OD_1166?from=github) / [充电站峰值负载预警](https://www.codeseeking.com/problem/OD_1276?from=github) | [合并区间](https://leetcode.cn/problems/merge-intervals/description/) |  |
| [小明养羊](https://www.codeseeking.com/problem/OD_1265?from=github) | 12-09 | 100分 | [库存补货优先级排序](https://www.codeseeking.com/problem/OD_1240?from=github) / [省超足球比赛获胜队伍计算](https://www.codeseeking.com/problem/OD_1138?from=github) | — | [查看题解](https://blog.csdn.net/be_Newcode/article/details/172192935) |
| [Agent推理服务器空闲监控](https://www.codeseeking.com/problem/OD_1262?from=github) | 12-06 | 100分 | — | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171987158) |
| [智能文本压缩解码](https://www.codeseeking.com/problem/OD_1249?from=github) | 11-22 | 100分 | [字符串压缩编码](https://www.codeseeking.com/problem/OD_1144?from=github) | [字符串解码](https://leetcode.cn/problems/decode-string/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171287499) |
| [卡车货物装载](https://www.codeseeking.com/problem/OD_1244?from=github) | 11-15 | 100分 | — | — |  |
| [乘车顺序](https://www.codeseeking.com/problem/OD_1213?from=github) | 10-25 | 100分 | — | [轮转数组](https://leetcode.cn/problems/rotate-array/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/170846775) |
| [物流运输队列调度优化](https://www.codeseeking.com/problem/OD_1227?from=github) | 10-18 | 100分 | [世界杯徽章换购](https://www.codeseeking.com/problem/OD_1207?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171179497) |
| [物流配送路线规划](https://www.codeseeking.com/problem/OD_1225?from=github) | 10-14 | 100分 | — | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171287740) |
| [矩阵螺旋遍历与二进制特征](https://www.codeseeking.com/problem/OD_1202?from=github) | 09-16 | 100分 | [数组按二进制比特排序](https://www.codeseeking.com/problem/OD_1125?from=github) | [螺旋矩阵](https://leetcode.cn/problems/spiral-matrix/description/) |  |
| [数列求值](https://www.codeseeking.com/problem/OD_1195?from=github) | 09-09 | 100分 | [计算数列位置N的值](https://www.codeseeking.com/problem/OD_1085?from=github) | — |  |
| [快递驿站计费系统](https://www.codeseeking.com/problem/OD_1187?from=github) | 08-30 | 100分 | [计费时段计算](https://www.codeseeking.com/problem/OD_1073?from=github) / [日志文件异常检测](https://www.codeseeking.com/problem/OD_1078?from=github) / [Token消耗排行榜](https://www.codeseeking.com/problem/OD_1246?from=github) | [前 K 个高频元素](https://leetcode.cn/problems/top-k-frequent-elements/description/) |  |
| [直线冲刺](https://www.codeseeking.com/problem/OD_1180?from=github) | 08-23 | 100分 | [少儿爬山闯关积分游戏](https://www.codeseeking.com/problem/OD_1193?from=github) | [跳跃游戏 II](https://leetcode.cn/problems/jump-game-ii/description/) |  |
| [灯带颜色变换](https://www.codeseeking.com/problem/OD_1169?from=github) | 08-09 | 100分 | — | [环形链表 II](https://leetcode.cn/problems/linked-list-cycle-ii/description/) |  |
| [基于上报数据的实时最大值](https://www.codeseeking.com/problem/OD_1160?from=github) | 07-29 | 100分 | [数据中心最佳维护时间窗](https://www.codeseeking.com/problem/OD_1211?from=github) | [滑动窗口最大值](https://leetcode.cn/problems/sliding-window-maximum/description/) |  |
| [路口等待时间](https://www.codeseeking.com/problem/OD_1161?from=github) | 07-29 | 200分 | [优化充电桩调度算法](https://www.codeseeking.com/problem/OD_1104?from=github) | — |  |
| [物流仓储多维度成本利润综合查询系统](https://www.codeseeking.com/problem/OD_1151?from=github) | 07-19 | 100分 | — | — |  |
| [省超足球比赛获胜队伍计算](https://www.codeseeking.com/problem/OD_1138?from=github) | 07-05 | 100分 | [分辨率排序](https://www.codeseeking.com/problem/OD_1070?from=github) / [库存补货优先级排序](https://www.codeseeking.com/problem/OD_1240?from=github) | — |  |
| [设计能量管理系统](https://www.codeseeking.com/problem/OD_1130?from=github) | 06-24 | 100分 | [计费时段计算](https://www.codeseeking.com/problem/OD_1073?from=github) | [合并区间](https://leetcode.cn/problems/merge-intervals/description/) |  |
| [网络数据包收发处理](https://www.codeseeking.com/problem/OD_1114?from=github) | 06-07 | 100分 | [配置操作失败数量统计](https://www.codeseeking.com/problem/OD_1088?from=github) | — |  |
| [链表数字游戏](https://www.codeseeking.com/problem/OD_1108?from=github) | 05-31 | 100分 | [区分奇偶的数组排序](https://www.codeseeking.com/problem/OD_1156?from=github) | [颜色分类](https://leetcode.cn/problems/sort-colors/description/) |  |
| [循环内存存取计算](https://www.codeseeking.com/problem/OD_1091?from=github) | 05-10 | 100分 | [不同Tag类型统计](https://www.codeseeking.com/problem/OD_1153?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/172096441) |
| [计费时段计算](https://www.codeseeking.com/problem/OD_1073?from=github) | 04-22 | 100分 | [快递驿站计费系统](https://www.codeseeking.com/problem/OD_1187?from=github) / [设计能量管理系统](https://www.codeseeking.com/problem/OD_1130?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171863559) |
| [API日志去重合并统计](https://www.codeseeking.com/problem/OD_1067?from=github) | 04-15 | 100分 | [字符串压缩编码](https://www.codeseeking.com/problem/OD_1144?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171701718) |
| [小猫钓鱼纸牌游戏](https://www.codeseeking.com/problem/OD_1068?from=github) | 04-15 | 200分 | — | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171748787) |
| [配置操作失败数量统计](https://www.codeseeking.com/problem/OD_1088?from=github) | 04-08 | 100分 | [网络数据包收发处理](https://www.codeseeking.com/problem/OD_1114?from=github) | — | [查看题解](https://blog.csdn.net/be_newcode/article/details/171557104) |
| [计算数列位置N的值](https://www.codeseeking.com/problem/OD_1085?from=github) | 04-01 | 100分 | [数列求值](https://www.codeseeking.com/problem/OD_1195?from=github) | [滑动窗口最大值](https://leetcode.cn/problems/sliding-window-maximum/description/) | [查看题解](https://blog.csdn.net/be_newcode/article/details/171556668) |

---

## 常见问题解答（FAQ）

### Q1：2026 年华为 OD 机考新题库一共有多少道题？
截至 **2026-12-23** 考期，CodeSeeking 已收录并验证 **213 道** 2026 年华为 OD 机考真题，其中 **100 分题 142 道、200 分题 71 道**，涵盖 21 个算法考点，后续新考场真题每周同步更新。

### Q2：CodeSeeking 刷题需要付费吗？
普通用户可以免费使用：全站题面与样例自测免费开放；普通用户免费全量评测（20 组测试点）每日最多 3 题、累计最多 30 题（同题可重复提交），抢先题可免费试刷 1 道，8 周前的历史题解免费阅读，每日免费 3 次 AI 错题分析。永久 VIP（支付宝开通，一次开通永久有效）：解锁不限题数的全量评测、新题抢先全量评测、近 8 周四语言题解、不设每日次数上限的 AI 错题分析，以及失败测试点输入/期望/实际输出对拍。

### Q3：支持哪些编程语言和做题模式？
支持 **Java、C++、Python、JavaScript** 四种主流语言。题目默认采用与当前机考高度贴近的 **Core 核心代码模式**，对于需要读取复杂命令流或自定义结构的题目则提供 **ACM 模式**，并支持四语言标准解题模板与参考实现。

### Q4：本地 IDE 样例全过，但提交 OJ 报 WA（答案错误）怎么办？
华为 OD 机考常见扣分点集中在空数组/单元素边界、整数溢出、排序稳定性与多关键字次序、特殊字符分隔及死循环上限处理。建议先使用每日免费的 **AI 错题分析**定位问题代码行，或对照**失败测试点输入与期望输出**进行边界对拍。

### Q5：表格里的「同类题」和「Hot100」怎么配合使用？
如果某道 200 分真题没有思路，建议先点击右侧对应的 **力扣 Hot100** 原题掌握核心算法模型（例如`合并区间`、`课程表`、`滑动窗口最大值`等），再回到 CodeSeeking 连续完成该题及其**站内同类题**，通常 2~3 道即可吃透同一考点的变形。
