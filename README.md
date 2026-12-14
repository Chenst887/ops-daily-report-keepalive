# 运维日报服务保活

本仓库仅包含 GitHub Actions 工作流，用于每 5 分钟向运维日报托管服务发送一次 `health` GET，防止按需唤醒的托管服务在夜间休眠，保障每日 9:00–9:30 的日报推送链路可用。

- 工作流：`.github/workflows/keepalive.yml`（cron `*/5 * * * *`，UTC，即北京时间每 5 分钟）
- 请求地址：`https://ops-daily-report-94313.app.workbuddy.host/api/health?sharecode=<OPS_SHARECODE>`
- 密钥：`OPS_SHARECODE` 通过仓库 Secrets 注入，**不得**写入仓库文件。

> 安全提示：本仓库严禁放入 `ops-daily-report/data/webhook-url.txt` 或其它任何密钥文件。

公开仓库 60 天无提交活动会自动禁用定时任务；workflow 仅在默认分支运行。
