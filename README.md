# 牵牛花自动化技能 (Qianniuhua Automation Skills)

美团牵牛花系统 (qnh.meituan.com) 的 OpenClaw 自动化技能包。

## 功能

- 📊 **订单导出** - 自动导出指定门店、日期范围的订单数据
- 💰 **毛利分析** - 查看门店毛利、毛利率等财务数据
- 📈 **每日汇报** - 自动生成门店订单数环比/同比汇报

## 适用场景

- 美团闪购商家
- 多门店管理
- 日常数据分析和汇报

## 安装

### 方式 1: 克隆到技能目录

```bash
git clone https://github.com/a1103364300-oss/qianniuhua-skills.git ~/.openclaw/skills/qianniuhua-skills
```

然后在 `openclaw.json` 中添加技能目录：

```json
{
  "skills": {
    "load": {
      "extraDirs": ["~/.openclaw/skills/qianniuhua-skills"]
    }
  }
}
```

### 方式 2: 直接复制

将 `skills/` 目录下的技能文件夹复制到你的 OpenClaw 技能目录。

## 技能列表

### qianniuhua

牵牛花系统操作指南，包含：
- 系统登录
- 订单导出完整流程
- 毛利分析页面操作
- 门店切换
- 数据字段说明

### qianniuhua-daily-report

每日门店订单汇报自动化：
- 自动获取昨日各门店订单数
- 计算环比（vs昨日）和同比（vs上周）
- 生成汇报文字发送到 Telegram/QQ

## 前置条件

1. 已安装 [OpenClaw](https://github.com/openclaw/openclaw)
2. 有牵牛花系统账号和权限
3. 浏览器已登录牵牛花（cookies 有效）

## 使用示例

```
# 导出订单
请帮我导出世纪华联长宁店昨天的订单数据

# 查看毛利
查看易惠达超市本周的毛利情况

# 生成日报
执行牵牛花日报，获取昨日各门店订单数据
```

## 配置

### Cookies 保存位置

`~/.openclaw/workspace/meituan_cookies.json`

### 定时任务（可选）

每天早上 7 点自动生成日报：

```json
{
  "schedule": { "kind": "cron", "expr": "0 7 * * *", "tz": "Asia/Shanghai" },
  "payload": { "kind": "agentTurn", "message": "执行牵牛花日报" },
  "sessionTarget": "isolated"
}
```

## 贡献

欢迎提交 Issue 和 PR！

## 许可证

MIT License

## 作者

- Metrotopeace
- Metroll (AI Assistant)
