# DingTalk Notify

## 目标

当 Agent 执行耗时较长的任务、需要用户关注、任务完成或任务失败时，自动向钉钉机器人发送通知

---

## 适用场景

优先在以下场景发送通知：

* 长时间代码生成
* 大规模代码重构
* 自动修复 Bug
* 测试执行
* 构建任务
* 部署任务
* 文档生成
* 数据处理
* 项目分析
* Agent 完成全部工作
* Agent 被阻塞，需要人工决策

---

## 不适用场景

以下情况无需发送通知：

* 普通问答
* 简单解释
* 预计 30 秒内完成的任务
* 同一状态的重复通知
* 无实际价值的信息

---

## 配置要求

用户需提前配置钉钉机器人 Webhook

### 环境变量

读取本地环境变量 DINGTALK_WEBHOOK 的值作为 Webhook

---

## 钉钉安全设置

通知内容中必须包含以下关键词：

```text
codex
```

> 注意：该关键词用于通过钉钉机器人安全校验，必须保留，不得删除

---

## 通知内容要求

* 内容简洁明确
* 建议长度：20～100 字
* 仅发送有实际价值的状态变化通知

---

## 通知模板

### SUCCESS

```text
codex ✅任务完成

项目：{{project}}

状态：SUCCESS

摘要：
{{summary}}

时间：
{{time}}
```

### FAILED

```text
codex ❌任务失败

项目：{{project}}

状态：FAILED

错误：
{{summary}}

时间：
{{time}}
```

### ACTION_REQUIRED

```text
codex ⚠️需要处理

项目：{{project}}

设备：{{device}}

状态：ACTION_REQUIRED

原因：
{{summary}}

时间：
{{time}}
```

### WARNING

```text
codex ⚠️部分完成

项目：{{project}}

设备：{{device}}

状态：WARNING

说明：
{{summary}}

时间：
{{time}}
```

---

## 调用方式

### Linux / macOS

```bash
MESSAGE="codex ✅任务完成

项目：MyProject

状态：SUCCESS

摘要：
构建与测试全部通过

时间：
2026-05-30 18:00:00"

curl -s \
  -X POST "$DINGTALK_WEBHOOK" \
  -H "Content-Type: application/json" \
  -d "{\"msgtype\":\"text\",\"text\":{\"content\":\"${MESSAGE}\"}}"
```

### Windows PowerShell

```powershell
$MESSAGE = @"
codex ✅任务完成

项目：MyProject

状态：SUCCESS

摘要：
构建与测试全部通过

时间：
2026-05-30 18:00:00
"@

curl.exe -s `
  -X POST $env:DINGTALK_WEBHOOK `
  -H "Content-Type: application/json" `
  -d "{\"msgtype\":\"text\",\"text\":{\"content\":\"$MESSAGE\"}}"
```

---

## Agent 行为规范

Agent 应在以下时机主动发送通知：

| 状态              | 触发条件         |
| --------------- | ------------ |
| SUCCESS         | 任务全部完成       |
| FAILED          | 任务终止且无法继续    |
| ACTION_REQUIRED | 需要用户输入、确认或决策 |
| WARNING         | 任务部分完成或存在风险  |

### 通知原则

1. 避免重复通知同一状态
2. 通知内容必须包含 `codex`
3. 通知内容应聚焦结果，而非执行细节
4. 任务结束时必须发送最终状态通知（SUCCESS 或 FAILED）
