# Integration guide

[English](Integration-Guide) | [简体中文](Integration-Guide-zh-CN) | [Home](Home)

Choose the fewest integration steps that meet your application's needs.

| Goal | Start with | Working example |
| --- | --- | --- |
| Execute a function with persisted state | [SDK](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SDK.md) and [public API](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/PUBLIC_API.md) | [Queued work after reopen](https://github.com/FlightDan/dispatcher-sdk/blob/main/examples/kernel_task.py) |
| Submit a task with replayable identity | [Atomic task submission](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/TASK_SUBMISSION.md) | Complete example in that guide |
| Execute a script and notify an Agent | [Scripts and wakeups](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SDK_SCRIPT_WAKEUPS.md), [durable inbox](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/NOTIFICATION_INBOX.md) | [Script callback](https://github.com/FlightDan/dispatcher-sdk/blob/main/examples/sdk_script_wakeup.py) |
| Coordinate dependencies | [SDK operations](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SDK.md) | [Dependent tasks](https://github.com/FlightDan/dispatcher-sdk/blob/main/examples/dependent_tasks.py) |
| Reconcile an interrupted external operation | [Recovery](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SDK_RECOVERY.md) | [Effect recovery](https://github.com/FlightDan/dispatcher-sdk/blob/main/examples/effect_recovery.py) |
| Validate LLM output and request repairs | [Output contracts](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SDK_OUTPUT_CONTRACTS.md) | Follow the application validation flow in that guide |
| Consume an audit trail | [Integration FAQ](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SDK_INTEGRATION_FAQ.md) | [Durable audit](https://github.com/FlightDan/dispatcher-sdk/blob/main/examples/durable_audit.py) |
| Use remote execution | [Sandbox runtime](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SANDBOX_RUNTIME.md), [adapters](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/SANDBOX_ADAPTERS.md) | Follow the service setup in those guides |

## Before connecting real work

Use persistent database and log paths. Choose a supported isolation mode and keep
matching handler deployments available for queued work. Give each decision a
stable identity and retain its original request for replay.

Callbacks should return promptly after durably accepting and deduplicating a
notification. Process the inbox separately. Each external write needs its own
idempotency or reconciliation scheme. Process execution alone does not restrict
file or network access.

Check [storage and upgrades](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/STORAGE_AND_UPGRADES.md) before reusing old
stores; 0.6 does not automatically migrate old Orchestrator databases.
Review [Windows status](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/WINDOWS_RUNTIME.md) and
[Linux cleanup evidence](https://github.com/FlightDan/dispatcher-sdk/blob/main/docs/PROCESS_CLEANUP_VALIDATION.md) for deployment limits.

For an Agent implementing the integration, use the English
[DocsforAgents entry point](https://github.com/FlightDan/dispatcher-sdk/blob/main/DocsforAgents/README.md).
