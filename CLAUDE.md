## 模型分工（agents-routing）
- 一般施工用 Sonnet；L3 或原因不明的問題用 Opus；規劃與判斷用 Opus。子代理在 .claude/agents/：planner（Opus，規劃、架構、查不明原因的 bug）、implementer（Sonnet，依需求卡施工、跑測試）；唯讀查找一律用 Explore（使用者層級 ~/.claude/agents/Explore.md，Haiku、唯讀）。
- 判斷值得用 Fable 時，先停下來建議並說明原因，由 Kang 決定；Fable 不放進任何自動流程。
- 需求卡標 turbo 時，整件工作用最強模型。
