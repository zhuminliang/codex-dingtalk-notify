# DingTalk Notify SKILL

用于在 Agent 任务结束后，或需要通知用户时，发送钉钉推送通知

## Features

- **快速使用：** 配置 Webhook 后即可通过环境变量发送通知
- **支持多种状态：** 任务完成、失败、需要处理、部分完成
- **钉钉原生推送：** 直接发送到钉钉机器人

## 使用说明

### 1. 配置钉钉机器人

在钉钉群中创建机器人并使用自定义关键词 `codex`

### 2. 配置环境变量

配置 DINGTALK_WEBHOOK 的值为 https://oapi.dingtalk.com/robot/send?access_token=xxxxxxxx