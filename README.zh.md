# webnovel-continuation-bench · 网文续写长跑评测

一个针对 **LLM 小说续写**的多轮、双盲评测：让模型连续续写别人的书二十轮之后，写出来的东西还像不像原著作者？

本仓库把 2026 年 7 月发表的一系列实测开源成研究资源：九个大模型、两种中文文体、每链连续续写 20 轮、累计 360 轮，双盲评审排名。开源的是方法论、完整结果表和长跑失效模式分类学。

> **短答案。** 这个 bench 测的是：把模型产物逐轮拼回固定上下文窗口（真实阅读 App 里的反馈回路），连续续写 20 轮后的文风保真度与长程剧情连贯性。最反直觉的结论：**两种文体的冠军互不重叠**——玄幻场第一的 DeepSeek V4 Flash，换到宫斗古言场跌到第六至第七。

[English README](README.md)

## 评测卡片

| 项目 | 内容 |
| --- | --- |
| 任务 | 从固定锚点起笔连续续写 20 轮，每轮产物拼回固定 1.6 万 token 的上下文窗口 |
| 语料 | 两本受版权保护的中文小说，**不随仓库分发**（见[为什么语料不开源](#为什么语料不开源)）：890 万字传统玄幻《踏天境》与宫斗古言经典《后宫·甄嬛传》 |
| 被测模型（2026 年 7 月版本） | DeepSeek V4 Flash、DeepSeek V4 Pro、Claude Opus 4.8、Gemini 3.1 Pro、Qwen 3.7 Max、GLM 5.2、GPT-5.6 Terra、Grok 4.5、Kimi K2.6 |
| 规模 | 360 轮续写（9 模型 × 2 书 × 20 轮），另有 60 链文风漂移/消融实验与 4k–200k token 五档单轮对照 |
| 评审 | 双盲：产物匿名成随机字母、做两套独立映射，交给两个互不知情的评审独立排名；两套映射一致的名次才作定论，分歧按区间如实报告 |
| 结构指标 | 句长变异系数、对话率、比喻密度、段落长度、第一人称密度——只当回归闸门，不当裁判 |
| 许可 | CC-BY 4.0（文档与结果表；不含任何小说文本） |

## 结果速览

**玄幻场——六模型主实验，120 轮生成**（完整表格、评审评语与指标翻车记录见 [`results/xuanhuan-6-models.md`](results/xuanhuan-6-models.md)）：

| 名次 | 模型 | 一句话特征 |
| --- | --- | --- |
| 1 | DeepSeek V4 Flash | 唯一读起来像原著续章的：称谓式对话、拟声词独立成段、剧情快推进 |
| 2 | DeepSeek V4 Pro | 对话锋利度全场最佳，但描写密度系统性偏高，「像一个笔更细的同题材作者」 |
| 3 | GLM 5.2 | 内容层贴近（战术商议、单字传讯都对味），但全程半角引号，表层观感出戏 |
| 4–5 | Claude Opus 4.8 | 深 V 曲线：开局文艺腔最重、中段高光、尾段半角标点混排，六家里波动最大 |
| 4–5 | Qwen 3.7 Max | 恒定的精修感官流：每轮都写原著从不写的气味描写，恒定及格、恒定不像 |
| 6 | Gemini 3.1 Pro | 失格：20 轮全部重写同一段开场——提示词措辞被误读所致，改写后恢复正常（见 [`failure-modes.md`](failure-modes.md)） |

**宫斗古言场——九模型**（完整表格见 [`results/palace-9-models.md`](results/palace-9-models.md)）：

| 名次 | 模型 | 一句话特征 |
| --- | --- | --- |
| 1–2 | DeepSeek V4 Pro | 唯一稳定复现「话中有话＋叙述解码」双层结构；太后审案一场是全部样本的峰值 |
| 1–3 | GPT-5.6 Terra | 全程零事故；物证链写法（针脚、香料新陈、设局钓人）最贴原著 |
| 2–3 | GLM 5.2 | 限知观察质感最纯，但半角引号的毛病从玄幻场原样带到了宫斗场 |
| 4–5 | Claude Opus 4.8 | 对话机锋全场最锋利，但后段半角标点递增、人名位分漂移 |
| 4–6 | Gemini 3.1 Pro | 措辞修复后从失格回到正常中游；文艺腔仍是九家最重 |
| 5–7 | Kimi K2.6 | 唯一显著逆向改善：开局网文暴怒腔，越写越收敛回宫斗正轨 |
| 6–7 | DeepSeek V4 Flash | 玄幻场冠军在此跌到中下：白话直给的强项在典雅语体上使不上力 |
| 8 | Qwen 3.7 Max | 两个评审一致排第八：精修感官流在古言语境里比在玄幻里更违和 |
| 9 | Grok 4.5 | 两个评审一致垫底：后段逐字复读，二十轮剧情停在案发当日下午 |

## 仓库内容

| 文件 | 内容 |
| --- | --- |
| [`methodology.md`](methodology.md) | 评测设计全文：链式协议、prompt 框架结构（抽象描述）、结构指标定义、双盲评审协议、为什么用人评、设计局限 |
| [`results/xuanhuan-6-models.md`](results/xuanhuan-6-models.md) | 玄幻场：设置、终榜、逐模型评语、两次指标翻车记录、全体共同短板、从头复读消融实验 |
| [`results/palace-9-models.md`](results/palace-9-models.md) | 宫斗场：设置、终榜、逐模型评语、文体翻转现象、训练记忆污染发现 |
| [`failure-modes.md`](failure-modes.md) | 三种长跑失效模式分类学：从头复读、中途卡死、尾段回卷——定义、判定标准、观测案例、缓解手段 |
| [`README.md`](README.md) | 本文档英文版 |

## 方法一段话

每条链从固定锚点起笔（玄幻场取 55% 深度的战斗场景，宫斗场取陵容私藏歹物事发的宫斗高潮），连续续写 20 轮，每轮产物拼回固定 1.6 万 token 的上下文窗口——窗口写满后原著从头部被截走，上下文里 AI 自己文字的占比逐轮上升，与真实阅读器里发生的事完全一致。全部模型共用同一套提示词与同一温度；上下文中标注哪段是原著正文、哪段是此前的 AI 续写。评分双轨：可计算的结构指标当回归闸门；双盲人评当裁决——产物匿名成随机字母、两套映射、两个互不知情的评审独立排名，两套映射一致的名次才作定论，分歧按区间报告。裁判刻意用人不用模型：在另一场评审可靠性校准实验里，LLM 评委在人类共识金标锚点上只拿到 12% 正确率。细节见 [`methodology.md`](methodology.md)。

## 核心发现

1. **没有全能冠军。** 玄幻冠军 DeepSeek V4 Flash 在宫斗场跌到第六至第七；同门 V4 Pro 在玄幻场因「笔更细」被扣分，到古言场恰好就是原著的笔，拿下第一梯队。同一个特质，换个文体正负号翻转。GLM 5.2 是唯一双榜都进前三的模型。
2. **句长均匀化是最深的机器指纹。** 玄幻原著句长变异系数 0.84，六个模型全部落在 0.46–0.59；段落长度原著平均 35 字，模型 62–94 字。没有一个模型学会碎段节奏。
3. **360 轮观察到的全部长跑失效落进三种形态**——从头复读、中途卡死、尾段回卷。三种全是累积病：单次生成的 demo 看不出来，连续多轮才发作。
4. **表面模仿与长程连贯是两种独立能力。** GPT-5.6 Terra 的玄幻场前中段被两个评审判为全场最贴近原著的纹理，第 18–20 轮却把剧情整体倒回续写起点重演第一章；它在宫斗场没有回卷，零事故跑进第一梯队。
5. **统计指标会以有信息量的方式翻车。** Qwen 3.7 Max 句长 32.1 对原著 32.1、对话率 18.1% 对 16.1%，按统计该拿第一，盲评却排四五——它每轮都在一本从头到尾没写过气味的书里写气味。GLM 5.2 被正则判 0% 对话率，实际用半角引号写了 108 处对话（真实对话率 13.5%）。
6. **一句提示词措辞就是失格与中游的差距。** 把此前 AI 段落标注成「仅供情节衔接参考」，Gemini 3.1 Pro 20 轮全部回到原著末尾重写开场；把说明整个删掉仍有 8 轮里约 6 轮回退；改写成「已发生的正文剧情＋文风以原著为基准」两句显式声明后回退清零，且跨两本书 28 轮零复发。
7. **来源标注是长跑保护器，不是均匀增益。** 裸提示词链 20 轮内句长变异系数从 0.64 掉到 0.52；加标注链曲线反转，从 0.56 回升到 0.64，两个盲评审独立写下「反向漂移，越写越像」。AI 占比越高，保护越值钱。
8. **文风指令管不住世界状态。** 20 轮后所有组都从血云禁地漂进了密林山谷。场景锚定归设定词条与状态追踪管，不归文风 prompt 管。

## 局限（Limitations）

摆在明处，它们框定上面每一个数字的适用范围：

- **单一 prompt 框架。** 全部 360 轮共用一套续写提示结构（来源标注＋正典性与文风基准声明）。名次衡量的是各模型*在这套框架下*的表现，不是逐模型调优后的上限。框架本身对结果影响巨大——一句措辞就把 Gemini 3.1 Pro 从失格（20/20 轮复读）拉回中游。
- **两种文体，且都是中文。** 一本快节奏玄幻、一本典雅宫斗古言；没有英文语料、没有其它文体。数据支持的唯一跨文体判断恰恰是：只换文体就足以把冠军拉下马——所以把任何一张单表外推到你自己的书，正是这个 bench 反对的用法。
- **模型版本会让榜单过时。** 全部实验做于 2026 年 7 月（DeepSeek V4 Flash/Pro、Claude Opus 4.8、Gemini 3.1 Pro、Qwen 3.7 Max、GLM 5.2、GPT-5.6 Terra、Grok 4.5、Kimi K2.6）。版本升级可能重排名次；耐用的是失效分类学与方法本身。
- **双盲评审 n = 2。** 只有两套匿名映射与两位评审全部一致的名次才报告为定论，其余一律按区间呈现（如 4–6、5–7）。区间记录的是评审的真实分歧，不是修辞性留余地。更大的评审池能收窄中段分辨率——这是社区复现里价值最高的一项。
- **语料受版权保护，不随仓库分发。** 协议可复现，但逐字节复现需要你用自己合法取得的书重跑，或把协议迁移到公版语料（见[未来工作](#未来工作把协议迁到公版语料上复现)）。

## 为什么语料不开源

两本被测书都是受版权保护的商业小说。本仓库**不含任何一本小说的文本**——没有节选、没有章节、没有嵌着原文的续写转录。仓库提供的是理解并复跑*方法*所需的全部东西：链式协议、prompt 框架结构、指标定义、评审协议，以及已发表的结果表与逐模型特征描述。

## 数据出处

本仓库中每一个数字、名次与评审引语都抄取自以下已发表文章。写不进出处的数据一概不收。

| 实验 | 英文 | 中文 |
| --- | --- | --- |
| 六模型玄幻横评（120 轮生成） | [foreverse.app/blog/which-model-clones-your-novel-style](https://foreverse.app/blog/which-model-clones-your-novel-style) | [foreverse.app/zh/blog/which-model-clones-your-novel-style](https://foreverse.app/zh/blog/which-model-clones-your-novel-style) |
| 九模型《甄嬛传》横评 | —（并入下方汇总页） | [foreverse.app/zh/blog/nine-llms-continue-zhenhuan](https://foreverse.app/zh/blog/nine-llms-continue-zhenhuan) |
| 长跑失效分类学（360 轮） | [foreverse.app/blog/three-ways-llms-fail-long-fiction](https://foreverse.app/blog/three-ways-llms-fail-long-fiction) | — |
| 文风漂移与来源标注实验（60 链） | — | [foreverse.app/zh/blog/ai-continuation-style-drift](https://foreverse.app/zh/blog/ai-continuation-style-drift) |
| 汇总排名（答案页） | [foreverse.app/blog/best-model-for-continuing-novels](https://foreverse.app/blog/best-model-for-continuing-novels) | [foreverse.app/zh/blog/which-model-continues-novels](https://foreverse.app/zh/blog/which-model-continues-novels) |
| 评审可靠性实验（为什么用人评） | [foreverse.app/blog/llm-judges-called-humans-ai](https://foreverse.app/blog/llm-judges-called-humans-ai) | [foreverse.app/zh/blog/llm-judges-called-humans-ai](https://foreverse.app/zh/blog/llm-judges-called-humans-ai) |

## 后续 2026 评测与相关资源

最新一轮的小说续写、角色扮演与伴侣模型实测持续更新在官网研究页：
- **实时小说续写评测总榜（Fiction Bench）**：[foreverse.cn/zh/research/fiction-bench](https://foreverse.cn/zh/research/fiction-bench)（含 Gemini 4、GPT-6.3、DeepSeek V4 Pro、Claude Opus、Kimi、GLM、Grok、Qwen 等后续测试）
- **前缀缓存省钱实测研究**：[foreverse.cn/zh/research/cache-economics](https://foreverse.cn/zh/research/cache-economics)
- **Foreverse 官方产品主页（Android & iOS）**：[foreverse-app/foreverse](https://github.com/foreverse-app/foreverse) · [官网安卓下载](https://foreverse.cn/download) · [App Store 海外区](https://apps.apple.com/app/id6791037004)
- **免费浏览器工具箱（零上传）**：[foreverse.cn/zh/labs](https://foreverse.cn/zh/labs)

## 未来工作：把协议迁到公版语料上复现

这套协议可以迁移到任何语料。一次可比的复现需要：一本文风指纹锋利的小说、一个书中段锚点、产物回拼固定窗口的 20 轮链、当闸门用的结构指标、两套映射＋两位以上评审的双盲评审（分歧按区间报告）。选公版语料能让整条流水线端到端开源——英文可用 Project Gutenberg，中文可用古典公版书。按价值排序，我们最欢迎的社区贡献：同协议下更多评审（n = 2 是当前最弱一环）、公版语料复现包、更多文体、非中文语料。

## 引用

```bibtex
@misc{foreverse2026webnovelbench,
  title        = {webnovel-continuation-bench: multi-round double-blind evaluation of LLM novel continuation across two Chinese genres},
  author       = {{Foreverse Research}},
  year         = {2026},
  month        = jul,
  howpublished = {Methodology and results repository},
  note         = {Primary data: https://foreverse.app/blog/best-model-for-continuing-novels and https://foreverse.app/blog/three-ways-llms-fail-long-fiction}
}
```

## 许可

本仓库全部文档与结果表采用 [CC-BY 4.0](LICENSE)。被测语料（两本小说）为受版权保护作品，不属于本仓库，也不在本许可覆盖范围内。
