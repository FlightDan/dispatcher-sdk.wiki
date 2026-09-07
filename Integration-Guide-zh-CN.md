# 接入指南

[English](Integration-Guide) | [简体中文](Integration-Guide-zh-CN) | [首页](Home-zh-CN)

选择满足应用需求的最少接入步骤。

| 目标 | 先读 | 可运行示例 |
| --- | --- | --- |
| 持久化执行函数 | [SDK](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SDK.md) 与[公共 API](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/PUBLIC_API.md) | [重开后执行排队任务](https://github.com/FlightDan/dispatcher-sdk/blob/main/examples/kernel_task.py) |
| 使用可重放身份提交任务 | [原子任务提交](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/TASK_SUBMISSION.md) | 该指南中的完整示例 |
| 执行脚本并通知 Agent | [脚本与唤醒](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SDK_SCRIPT_WAKEUPS.md)、[持久化收件箱](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/NOTIFICATION_INBOX.md) | [脚本回调](https://github.com/FlightDan/dispatcher-sdk/blob/main/examples/sdk_script_wakeup.py) |
| 编排任务依赖 | [SDK 操作](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SDK.md) | [依赖任务](https://github.com/FlightDan/dispatcher-sdk/blob/main/examples/dependent_tasks.py) |
| 核对中断的外部操作 | [恢复](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SDK_RECOVERY.md) | [Effect 恢复](https://github.com/FlightDan/dispatcher-sdk/blob/main/examples/effect_recovery.py) |
| 校验 LLM 输出并安排修复 | [输出契约](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SDK_OUTPUT_CONTRACTS.md) | 按该指南的应用校验流程接入 |
| 消费审计事件 | [接入 FAQ](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SDK_INTEGRATION_FAQ.md) | [持久化审计](https://github.com/FlightDan/dispatcher-sdk/blob/main/examples/durable_audit.py) |
| 使用远程执行 | [沙箱运行时](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SANDBOX_RUNTIME.md)、[适配器](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SANDBOX_ADAPTERS.md) | 按指南配置对应服务 |

## 接入实际业务前

保留固定数据库和日志路径，选择适用的隔离模式，为排队任务保留匹配的处理器部署。
每次决策使用稳定身份，保存原始请求以便重放。

回调在完成持久化接收和去重后应尽快返回，由消费者另行处理收件箱。
每个外部写入都需要自己的幂等或核对方案。进程执行本身不会限制文件或网络访问。

复用旧存储前先看[存储与升级](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/STORAGE_AND_UPGRADES.md)：
0.6 不会自动迁移旧 Orchestrator 数据库。
部署限制见 [Windows 状态](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/WINDOWS_RUNTIME.md)
和 [Linux 清理验证](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/PROCESS_CLEANUP_VALIDATION.md)。

由 Agent 实现接入时，请从英文 [DocsforAgents](https://github.com/FlightDan/dispatcher-sdk/blob/main/DocsforAgents/README.md) 开始。
