# AI WeChat cc-connect Setup Notes

## 怎么用

普通微信消息 = Codex

/claude 你的问题 = Claude Code

/codex 你的问题 = 明确调用 Codex

例子：

帮我看看当前目录有什么文件
/claude 只回复一句话：你是谁？
/codex 帮我写一个 Python 脚本

## 关键路径

cc-connect 配置：
C:\Users\徐瑞涛\.cc-connect\config.toml

工作目录：
C:\Users\徐瑞涛\wechat-agent-workspace

cc-connect 程序：
C:\Users\徐瑞涛\AppData\Roaming\npm\node_modules\cc-connect\bin\cc-connect.exe

## 当前架构

只用一个微信入口：微信ClawBot。

不要给 Claude Code 再绑定第二个 Weixin platform。
同一个微信号重复扫码两个项目会导致：

weixin: session paused after gateway error

当前稳定方案：

微信普通消息 -> Codex
微信 /claude ... -> Claude Code
微信 /codex ... -> Codex

## 配置重点

config.toml 里应保留：

[[commands]]
name = "claude"
exec = 'claude -p --permission-mode auto --output-format text "{{1*:请用一句话说明你是 Claude Code，并告诉我可以在微信里用 /claude 后面接问题来调用你。}}"'
work_dir = "C:\\Users\\徐瑞涛\\wechat-agent-workspace"

[[commands]]
name = "codex"
prompt = "{{1*}}"

[[projects]]
name = "codex-wechat"
admin_from = "o9cq805Y4zsHoGaiU5v6DsvKMwC0@im.wechat"
reset_on_idle_mins = 0

[projects.agent]
type = "codex"

[projects.agent.options]
work_dir = "C:\\Users\\徐瑞涛\\wechat-agent-workspace"
mode = "full-auto"
reasoning_effort = "minimal"

## 重启 cc-connect

Get-Process cc-connect -ErrorAction SilentlyContinue | Stop-Process -Force
Start-Process -FilePath "C:\Users\徐瑞涛\AppData\Roaming\npm\node_modules\cc-connect\bin\cc-connect.exe" -ArgumentList "--force" -WindowStyle Hidden

## 测试

微信里发：

只回复两个字：收到

/claude 只回复一句话：你是谁？

/codex 只回复一句话：你是谁？

## 安全

只允许这个微信 ID 控制：

o9cq805Y4zsHoGaiU5v6DsvKMwC0@im.wechat

allow_from 和 admin_from 都不要长期设置成 *。
