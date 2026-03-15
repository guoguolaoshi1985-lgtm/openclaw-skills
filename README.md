# OpenClaw Skills for 老郭

> 🦞 老郭的专属 OpenClaw Skills，经过实战验证的培训行业 AI 助手技能包

---

## 📦 包含 Skills

### 1. 📰 智慧日报（feishu-wisdom-daily）

**功能：** 每天早上 7:00 自动生成行业资讯报告

**核心特性：**
- ✅ Tavily + browser 组合搜索
- ✅ 跨学科知识关联（历史/科学/心理学/文学/商业）
- ✅ 精心设计的开场白和结尾
- ✅ 所有信息都有追溯链接
- ✅ 飞书文档 + 消息通知

**触发方式：**
- 定时：每天早上 7:00
- 手动：说"生成智慧日报"

**配置要求：**
- Tavily API Key（免费，1000 次/月）
- browser 工具
- 飞书文档工具

**安装位置：**
```
skills/feishu-wisdom-daily/
```

---

### 2. 🌱 智慧发酵（feishu-wisdom-fermentation）

**功能：** 基于老郭的表达，进行跨学科知识关联和深度发酵

**核心特性：**
- ✅ Get 笔记"种子模式"启发
- ✅ 提取核心观点（3-6 个种子）
- ✅ 跨学科关联（历史人物/科学研究/心理学理论/文学作品/商业案例）
- ✅ 生成 Aha 金句
- ✅ 多视角金句回响
- ✅ 教练觉察和建议

**触发方式：**
- 定时：每天晚上 23:00
- 手动：说"发酵一下"

**使用角色：** 【🧭 教练】专属

**配置要求：**
- 飞书消息读取权限
- web_search 工具
- browser 工具
- 飞书文档工具

**安装位置：**
```
skills/feishu-wisdom-fermentation/
```

---

## 📥 安装方法

### 方式 1：Git 克隆（推荐）

```bash
# 克隆到你的 OpenClaw workspace
cd C:\Users\22689\.openclaw\workspace\skills
git clone https://github.com/guoguolaoshi1985-lgtm/openclaw-skills.git temp
# 复制 Skills
cp -r temp/skills/* ./
# 清理
rm -rf temp
# 重启 OpenClaw
openclaw gateway restart
```

### 方式 2：手动下载

1. 下载 ZIP 文件
2. 解压到 `skills/` 目录
3. 重启 OpenClaw

### 方式 3：作为 Git 子模块

```bash
cd C:\Users\22689\.openclaw\workspace\skills
git submodule add https://github.com/guoguolaoshi1985-lgtm/openclaw-skills.git openclaw-skills
```

---

## 🚀 快速开始

### 1. 配置环境变量

**智慧日报需要 Tavily API Key：**

编辑 `.env` 文件：
```bash
TAVILY_API_KEY=tvly-dev-your-key-here
```

**获取 API Key：**
- 访问 https://tavily.com
- 注册免费账号（1000 次/月）
- 复制 API Key 到 `.env`

### 2. 测试安装

**测试智慧日报：**
```
说："生成智慧日报"
```

**测试智慧发酵：**
```
说："发酵一下"
```

### 3. 查看文档

每个 Skill 都有详细说明：
- `skills/feishu-wisdom-daily/SKILL.md`
- `skills/feishu-wisdom-fermentation/SKILL.md`

---

## 🔄 更新方法

### 手动更新

```bash
cd C:\Users\22689\.openclaw\workspace\skills\openclaw-skills
git pull origin main
openclaw gateway restart
```

### 自动更新（推荐）

配置 cron 任务，每周日自动检查更新。

---

## 📊 版本历史

### v1.0.0 (2026-03-15)

**首次发布：**
- ✅ 智慧日报 1.0.0
- ✅ 智慧发酵 1.0.0

**核心特性：**
- Tavily + browser 组合搜索
- Get 笔记种子模式
- 飞书文档集成
- 定时任务支持

---

## 🎯 使用场景

### 智慧日报适合

- 📰 每天早上的行业资讯
- 🔍 快速了解 AI、科技、培训趋势
- 💡 获取课程/产品/市场启发
- ✅ 每日行动建议
- 🤔 引发深度思考的问题

### 智慧发酵适合

- 🌱 深度思考后的知识扩展
- 📚 跨学科知识关联
- ✨ Aha 瞬间和金句提炼
- 🧭 教练视角的观察和建议
- 💬 多视角金句回响

---

## 🛠️ 故障排查

### 问题 1：Skill 不生效

**检查：**
1. Skill 文件夹是否在 `skills/` 目录
2. 是否重启了 Gateway
3. 查看错误日志

**解决：**
```bash
openclaw gateway restart
```

### 问题 2：Tavily API 报错

**检查：**
1. API Key 是否配置
2. 额度是否用完

**解决：**
```bash
# 检查 .env 文件
cat .env

# 如额度用完，改用 browser 工具
```

### 问题 3：定时任务不执行

**检查：**
```bash
# 查看 cron 任务
Get-Content ~/.openclaw/cron/jobs.json
```

**解决：**
```bash
# 重启 Gateway
openclaw gateway restart
```

---

## 📞 技术支持

**文档位置：**
- 智慧日报：`skills/feishu-wisdom-daily/SKILL.md`
- 智慧发酵：`skills/feishu-wisdom-fermentation/SKILL.md`

**问题反馈：**
- GitHub Issues: https://github.com/guoguolaoshi1985-lgtm/openclaw-skills/issues
- 飞书联系：可乐 🦞

---

## 📝 开发说明

### 创建新 Skill

参考现有 Skill 结构：
```
skill-name/
├── SKILL.md          # 详细说明
├── README.md         # 快速开始
└── templates/        # 模板文件（可选）
    └── template.md
```

### 发布新 Skill

1. 在 `skills/` 目录创建新文件夹
2. 编写 SKILL.md 和 README.md
3. 提交到 Git 仓库
4. 更新版本历史

---

## 📄 许可证

MIT License

---

## 🌟 Star History

如果这个 Skill 包对你有帮助，请给个 Star！⭐

---

_创建日期：2026-03-15_

_维护者：可乐 🦞_

_版本：v1.0.0_
