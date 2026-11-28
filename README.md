# Short Drama Shot List

独立的中文分镜技能。将短剧、漫剧剧本拆成逐镜表，支持局部改镜、声画时间轴估算，以及可选的 30 秒生成分镜 TXT 和 XLSX 时长表。

## 如何使用

- 支持 Agent Skills 的智能体可以把整个 `short-drama-shot-list` 目录复制到其技能目录。
- 其他智能体可以读取 [SKILL.md](short-drama-shot-list/SKILL.md)，将其作为该次任务的工作说明，并提供待拆分的剧本。

普通分镜可以在聊天中交付。TXT 和 XLSX 交付需要智能体能够写文件，并具备 XLSX 生成能力。技能正文包含分镜和核算规则。

## 调用示例

> 用 short-drama-shot-list 把下面的剧本拆成分镜，保留原台词，估算每镜秒数。

> 用 short-drama-shot-list 按 30 秒生成分镜格式处理下文，交付 TXT 和 XLSX。
