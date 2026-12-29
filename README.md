# company-cron

> 用 GitHub Actions 免费跑公司的定时小任务，不占自己的服务器。

**状态：已跑通测试**（最后更新：2026-12-29，手动运行 #1 成功）

## 这是干什么的

公开仓库的 GitHub Actions 运行免费。把「每天都要做的小事」写成工作流，让它按时在云端自动执行，例如：

- 每天抓取 arXiv 上 agent 自进化方向的新论文；
- 监控活动页、价格、域名等变化；
- 定时同步备份笔记。

## 现在在跑什么

`.github/workflows/daily.yml`（工作流名 `daily`）：

- 触发：每天 UTC 00:00（北京时间 08:00）自动运行，也可在 Actions 页面手动 `Run workflow`。
- 动作：请求 arXiv API，搜索 `self-evolving agent`，取最新 5 条，结果存为运行环境里的 `papers.xml`。
- 已验证：2026-12-29 手动触发运行 #1 成功（约 13 秒）。

## 已知短板（下次先改这里）

1. **结果没留下来**：`papers.xml` 只存在于那次运行的临时环境，跑完就没了，没有提交回仓库，也没有生成 Artifact。所以现在它证明了「能跑」，但还没真正产出可用清单。
2. 没有去重：每天抓到的可能和昨天重复。
3. 没有推送：抓到了也不会通知任何人。

## 下一步

1. 把结果提交回仓库（或存为 Artifact），按日期归档，例如 `data/2026-12-30.md`。
2. 加去重：只保留没出现过的论文 ID。
3. 和分工对齐：cron 负责「定时抓原始清单」，`company-agent` 负责「初筛」，ggbond 负责「核证据、定精读」。
4. 新增任务时一个工作流做一件事，文件名说清用途。

## 安全

- 本仓库公开，代码和产出所有人可见。
- 密钥、Token、密码只能放仓库 Settings → Secrets，**绝不能写进代码或 README**。
- 不要在这里跑需要保密数据的任务。

## 相关仓库

- [`company-agent`](https://github.com/Noniinbond/company-agent)：Railway 上的科研初筛小员工。
- [`memory-admission-exp`](https://github.com/Noniinbond/memory-admission-exp)：记忆准入实验。
