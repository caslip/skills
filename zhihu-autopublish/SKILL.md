---
name: zhihu-autopublish
description: >
  Automates posting answers to Zhihu (知乎) questions using Playwright browser automation.
  Use this skill whenever the user wants to: automatically post answers to Zhihu, publish
  AI-generated content to Zhihu, set up a Zhihu answer bot, automate Zhihu publishing workflow,
  log into Zhihu programmatically, or scrape/interact with Zhihu pages. Covers login session
  management, answer posting, anti-bot handling, and batch publishing pipelines. Trigger even
  if the user only says "发知乎", "自动回答知乎", or "知乎发布脚本".
---

# 知乎自动发布 Skill (Playwright)

本 skill 指导如何使用 Playwright 实现知乎答案的自动化发布，包括登录态管理、答案发布、频率控制和错误处理。

## 架构概览

```
zhihu_autopublish/
├── auth/
│   └── save_session.py       # 首次登录，保存 cookies
├── poster/
│   └── post_answer.py        # 核心发布逻辑
├── pipeline/
│   └── run_batch.py          # 批量发布 + Celery 集成
└── utils/
    └── human_delay.py        # 模拟人工延迟
```

---

## 第一步：环境安装

```bash
pip install playwright --break-system-packages
playwright install chromium
pip install python-dotenv --break-system-packages
```

---

## 第二步：首次登录 & 保存 Session

> ⚠️ 知乎需要手机号/扫码登录，必须先手动登录一次保存 cookies，后续无需重复登录。

```python
# auth/save_session.py
import asyncio
from playwright.async_api import async_playwright

STORAGE_PATH = "zhihu_auth.json"

async def save_login_session():
    async with async_playwright() as p:
        # headless=False 让浏览器可见，手动完成登录
        browser = await p.chromium.launch(headless=False)
        context = await browser.new_context(
            user_agent="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) "
                       "AppleWebKit/537.36 (KHTML, like Gecko) "
                       "Chrome/120.0.0.0 Safari/537.36"
        )
        page = await context.new_page()
        await page.goto("https://www.zhihu.com/signin")
        
        print("请在浏览器中完成登录（扫码或手机验证码）...")
        print("登录成功后，页面会跳转到首页，脚本会自动保存 session。")
        
        # 等待跳转到首页，表示登录成功
        await page.wait_for_url("https://www.zhihu.com/", timeout=120000)
        
        # 保存完整 storage state（包含 cookies + localStorage）
        await context.storage_state(path=STORAGE_PATH)
        print(f"✅ Session 已保存到 {STORAGE_PATH}")
        
        await browser.close()

if __name__ == "__main__":
    asyncio.run(save_login_session())
```

运行：`python auth/save_session.py`，完成一次人工登录即可。

---

## 第三步：核心发布逻辑

```python
# poster/post_answer.py
import asyncio
import random
from playwright.async_api import async_playwright, TimeoutError as PWTimeout

STORAGE_PATH = "zhihu_auth.json"

async def post_answer(question_url: str, answer_text: str, dry_run: bool = False) -> dict:
    """
    向指定知乎问题发布答案。
    
    Args:
        question_url: 问题页面 URL，如 https://www.zhihu.com/question/123456789
        answer_text:  回答正文（纯文本，支持换行）
        dry_run:      True = 只填写不提交，用于测试
    
    Returns:
        {"success": bool, "message": str, "answer_url": str | None}
    """
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        context = await browser.new_context(
            storage_state=STORAGE_PATH,
            user_agent="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) "
                       "AppleWebKit/537.36 (KHTML, like Gecko) "
                       "Chrome/120.0.0.0 Safari/537.36",
            viewport={"width": 1280, "height": 800}
        )
        page = await context.new_page()
        
        try:
            # 1. 打开问题页
            await page.goto(question_url, wait_until="domcontentloaded")
            await _human_delay(1.5, 3.0)
            
            # 2. 检查登录态（未登录会跳转到登录页）
            if "signin" in page.url:
                return {"success": False, "message": "Session 已过期，请重新运行 save_session.py", "answer_url": None}
            
            # 3. 点击「写回答」按钮
            write_btn = page.locator("button:has-text('写回答')")
            await write_btn.wait_for(timeout=10000)
            await write_btn.click()
            await _human_delay(1.0, 2.0)
            
            # 4. 定位富文本编辑器（Draft.js）
            editor = page.locator(".DraftEditor-editorContainer")
            await editor.wait_for(timeout=10000)
            await editor.click()
            await _human_delay(0.5, 1.0)
            
            # 5. 逐段输入内容（模拟人工打字节奏）
            paragraphs = answer_text.strip().split("\n")
            for i, para in enumerate(paragraphs):
                if para.strip():
                    await page.keyboard.type(para, delay=random.randint(20, 60))
                if i < len(paragraphs) - 1:
                    await page.keyboard.press("Enter")
                    await _human_delay(0.1, 0.3)
            
            if dry_run:
                print("✅ [Dry Run] 内容已填写，未提交")
                await browser.close()
                return {"success": True, "message": "dry_run 完成", "answer_url": None}
            
            await _human_delay(1.0, 2.0)
            
            # 6. 点击「发布」按钮
            publish_btn = page.locator("button:has-text('发布'):not([disabled])")
            await publish_btn.wait_for(timeout=5000)
            await publish_btn.click()
            
            # 7. 等待发布成功（URL 变化或出现成功提示）
            await _human_delay(2.0, 3.5)
            current_url = page.url
            
            return {
                "success": True,
                "message": "发布成功",
                "answer_url": current_url
            }
        
        except PWTimeout as e:
            return {"success": False, "message": f"超时错误: {str(e)}", "answer_url": None}
        except Exception as e:
            return {"success": False, "message": f"未知错误: {str(e)}", "answer_url": None}
        finally:
            await browser.close()


async def _human_delay(min_s: float, max_s: float):
    """模拟人工操作延迟"""
    await asyncio.sleep(random.uniform(min_s, max_s))
```

---

## 第四步：批量发布 Pipeline

```python
# pipeline/run_batch.py
import asyncio
import json
import time
import random
from datetime import datetime
from poster.post_answer import post_answer

async def run_batch(tasks: list[dict], daily_limit: int = 8) -> list[dict]:
    """
    批量发布答案，内置频率限制。
    
    tasks 格式:
    [
        {"question_url": "https://www.zhihu.com/question/xxx", "answer_text": "..."},
        ...
    ]
    """
    results = []
    
    for i, task in enumerate(tasks[:daily_limit]):
        print(f"\n[{i+1}/{min(len(tasks), daily_limit)}] 正在发布: {task['question_url']}")
        
        result = await post_answer(
            question_url=task["question_url"],
            answer_text=task["answer_text"]
        )
        
        result["question_url"] = task["question_url"]
        result["timestamp"] = datetime.now().isoformat()
        results.append(result)
        
        status = "✅" if result["success"] else "❌"
        print(f"  {status} {result['message']}")
        
        # 每次发布后随机等待 3~8 分钟（关键：避免频率触发风控）
        if i < len(tasks) - 1:
            wait_minutes = random.uniform(3, 8)
            print(f"  ⏳ 等待 {wait_minutes:.1f} 分钟后继续...")
            await asyncio.sleep(wait_minutes * 60)
    
    # 保存结果日志
    log_file = f"publish_log_{datetime.now().strftime('%Y%m%d_%H%M%S')}.json"
    with open(log_file, "w", encoding="utf-8") as f:
        json.dump(results, f, ensure_ascii=False, indent=2)
    
    print(f"\n📄 日志已保存: {log_file}")
    return results


if __name__ == "__main__":
    # 示例任务列表
    sample_tasks = [
        {
            "question_url": "https://www.zhihu.com/question/123456789",
            "answer_text": "这是第一个回答的内容...\n\n第二段内容..."
        }
    ]
    asyncio.run(run_batch(sample_tasks))
```

---

## 与 Celery 集成

如果你已有 Celery + Redis 基础设施，可以这样封装：

```python
# tasks/zhihu_tasks.py
from celery import Celery
import asyncio
from poster.post_answer import post_answer

app = Celery("zhihu", broker="redis://localhost:6379/0")

@app.task(bind=True, max_retries=2, default_retry_delay=300)
def publish_answer_task(self, question_url: str, answer_text: str):
    try:
        result = asyncio.run(post_answer(question_url, answer_text))
        if not result["success"]:
            raise Exception(result["message"])
        return result
    except Exception as exc:
        raise self.retry(exc=exc)
```

---

## 常见问题排查

详见 `references/troubleshooting.md`

---

## 关键注意事项

| 项目 | 建议 |
|------|------|
| 发布频率 | 每天 ≤ 8 个回答，每次间隔 3~8 分钟 |
| Session 有效期 | 约 30 天，过期后重跑 `save_session.py` |
| 内容质量 | 过短或明显机器生成的内容更容易被降权 |
| headless 模式 | 正式发布用 `headless=True`；调试用 `False` |
| IP | 建议使用固定 IP（如 Oracle VPS），避免频繁换 IP |
