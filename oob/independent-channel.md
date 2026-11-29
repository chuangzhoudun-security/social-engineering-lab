# 独立通道：设计原则与判定点

> 本文件只写**流程设计原则与防守判定点**。不含话术、诱导材料、伪装方法、冒充步骤、钓鱼模板或任何针对第三方人员的操作指导。

## 为什么它是最后一道闸

前四段（请求进入、身份与授权核实、场所与接触记录、事后告知）都能在系统侧留下日志、工单或门禁记录；唯独「这个请求是不是真的」不能由请求自身的通道回答。带外核实因此是人因边界上最后一道、也是最关键的一道闸。

## 三条设计原则

| 原则 | 要落到记录里的字段 | 常见失败 |
|---|---|---|
| 通道事先约定 | 通道类别、启用日期、审批人 | 临时决定用哪个渠道，事后无法复核 |
| 联系人来源不来自请求 | 联系人清单版本、变更单编号 | 用请求里给的电话或链接回拨，等于没有第二条通道 |
| 结论留痕 | 确认人、结论、时间戳、误报排除 | 只有「已核实」标记，没有渠道与结论记录 |

CISA《Avoiding Social Engineering and Phishing Attacks》明确建议：对未经请求的电话、来访或询问内部信息的邮件保持怀疑；可疑请求直接向组织核实；不要使用请求网站或请求里给的联系方式。《Phishing Guidance: Stopping the Attack Cycle at Phase One》把同一件事放在攻击链起点讨论，强调组织侧流程与上报。

## 判定点（对应 VP-03）

```
stage: independent-confirmation
channel: pre-agreed-independent
expected_signal: approval-mismatch
false_positive: scheduled-maintenance
retest: same-request-before-after
owner: process-owner
```

- `approval-mismatch`：请求的批准链与独立确认结果不一致，算未通过独立确认。
- `scheduled-maintenance`：已排期的正常变更会触发同类信号，须在记录里排除，避免误报淹没流程有效性判断。
- `same-request-before-after`：修复前后用同一类请求、同一核实点、同一 tag 各跑一次。

## 术语边界（必须写清）

NIST SP 800-63B 定义的 out-of-band authenticator 是**数字身份认证器**术语：通过独立于主通道的第二通信通道接收认证器输出，且该通道须受保护。本仓库的「带外核实」是**组织流程侧**动作：用事先约定的第二条通道与第二个联系人，核实业务请求的批准链是否成立。两者都强调「通道独立」，但对象不同（认证器输出 vs 批准链），不能互相替代，也不能用认证器术语去证明流程结论。

## 与 ATT&CK 的关系

MITRE ATT&CK 的 Initial Access（TA0001）、Phishing（T1566）、Phishing for Information（T1598）、Valid Accounts（T1078）等公共编号只用于**防守侧覆盖映射**：核对哪些动作能留下记录、哪些是空白。编号是尺子，不是操作说明，不构成评测名次。

## 回验

见 `checklist/retest-record.md`。命中从有到无才能写「已处置」；没有重跑只能写「已修复，待回验」。
