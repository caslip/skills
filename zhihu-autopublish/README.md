# zhihu-autopublish

> 一个用于知乎答案自动发布的 Claude Skill，基于 Playwright 浏览器自动化。

## 功能

- 🔐 **Session 管理** — 一次登录，保存 cookies，30 天内免重复登录
- ✍️ **自动发布答案** — 正确处理知乎 Draft.js 富文本编辑器
- 📦 **批量发布 Pipeline** — 内置随机延迟 + 每日上限，规避风控
- ⚙️ **Celery 集成** — 可直接接入 Celery + Redis 任务队列
- 🛠️ **故障排查指南** — 覆盖常见问题（Session 过期、验证码、风控等）

## 安装

在 Claude Code 中安装此 skill：

```bash
claude skill install zhihu-autopublish.skill
```

或从源码：

```bash
git clone https://github.com/YOUR_USERNAME/zhihu-autopublish
```

## 快速开始

### 1. 安装依赖

```bash
pip install playwright python-dotenv
playwright install chromium
```

### 2. 首次登录（保存 Session）

```bash
python auth/save_session.py
```

浏览器会打开知乎登录页，完成手动登录后自动保存 `zhihu_auth.json`。

### 3. 发布答案

```python
import asyncio
from poster.post_answer import post_answer

result = asyncio.run(post_answer(
    question_url="https://www.zhihu.com/question/123456789",
    answer_text="你的回答内容...\n\n第二段..."
))
print(result)
# {"success": True, "message": "发布成功", "answer_url": "..."}
```

### 4. 批量发布

```python
import asyncio
from pipeline.run_batch import run_batch

tasks = [
    {"question_url": "https://www.zhihu.com/question/xxx", "answer_text": "回答1..."},
    {"question_url": "https://www.zhihu.com/question/yyy", "answer_text": "回答2..."},
]
asyncio.run(run_batch(tasks, daily_limit=6))
```

## 注意事项

| 项目 | 建议 |
|------|------|
| 发布频率 | 每天 ≤ 8 个回答，间隔 3~8 分钟 |
| Session 有效期 | 约 30 天 |
| 服务器部署 | 使用固定 IP（如 Oracle VPS） |
| 内容质量 | 避免过短或明显模板化的内容 |

## 文件结构

```
zhihu-autopublish/
├── SKILL.md                    # Claude Skill 主文件
└── references/
    └── troubleshooting.md      # 故障排查指南
```

## License

MIT
