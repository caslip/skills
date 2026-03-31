# 知乎自动发布 - 故障排查指南

## 1. Session 过期 / 登录失效

**症状**: `post_answer` 返回 `"Session 已过期"` 或页面跳转到 `/signin`

**解决**:
```bash
python auth/save_session.py
# 重新手动登录一次，更新 zhihu_auth.json
```

Session 通常有效期 30 天。建议把 `zhihu_auth.json` 的修改时间写入监控，提前提醒续期。

---

## 2. 找不到「写回答」按钮

**症状**: `TimeoutError: waiting for locator("button:has-text('写回答')")`

**可能原因**:
- 知乎改版，按钮文字或 DOM 结构变化
- 该问题已关闭回答
- 当前账号已回答过此问题

**排查步骤**:
```python
# 改成 headless=False 截图调试
await page.screenshot(path="debug.png")
# 或打印页面 HTML
content = await page.content()
print(content[:5000])
```

**修复**: 调整 locator，例如改用 CSS 选择器：
```python
# 备选 locator
write_btn = page.locator("[data-zop-hint='写回答']")
# 或
write_btn = page.locator(".QuestionMainAction button").first
```

---

## 3. 编辑器输入内容为空

**症状**: 点击发布后回答为空或只有部分内容

**原因**: 知乎使用 Draft.js 富文本编辑器，直接 `fill()` 无效，必须用 `click()` + `keyboard.type()`

**解决**:
```python
# 确保先 click 激活编辑器
await editor.click()
await page.wait_for_timeout(500)
# 用 keyboard.type 而不是 fill
await page.keyboard.type(text, delay=30)
```

如果内容包含特殊字符（如 `<`, `>`），用 clipboard 方式：
```python
await page.evaluate(f"navigator.clipboard.writeText({json.dumps(text)})")
await page.keyboard.press("Control+v")
```

---

## 4. 发布按钮点击无响应

**症状**: 点击「发布」后页面无变化

**可能原因**:
- 按钮处于 disabled 状态（内容为空时）
- 知乎弹出了验证码/滑块

**解决**:
```python
# 等待按钮可点击
await page.wait_for_selector("button:has-text('发布'):not([disabled])", timeout=10000)
# 检查是否有验证码弹窗
captcha = await page.query_selector(".Captcha")
if captcha:
    print("⚠️ 出现验证码，需要人工干预")
```

---

## 5. 触发风控 / 账号被限流

**症状**: 发布成功但回答被折叠，或账号收到警告

**风控触发因素**:
- 短时间内大量发布（> 10条/天）
- 内容高度相似或模板化
- 固定的间隔时间（过于规律）
- 与账号历史行为差异过大

**缓解措施**:
```python
# 1. 随机化延迟（关键！不要用固定间隔）
wait = random.uniform(180, 480)  # 3~8 分钟

# 2. 每天限制 5~8 条，而非更多
daily_limit = 6

# 3. 内容多样化，每篇结尾稍作变化
# 4. 偶尔模拟浏览行为（点赞、滚动页面）
```

---

## 6. Playwright 安装问题

```bash
# 如果 chromium 启动失败
playwright install-deps chromium

# 在 Ubuntu/Debian 服务器上
sudo apt-get install -y libnss3 libatk-bridge2.0-0 libdrm2 libxkbcommon0 libgbm1

# 验证安装
python -c "from playwright.sync_api import sync_playwright; print('OK')"
```

---

## 7. Oracle VPS 上运行

在无桌面环境的服务器上，必须用 `headless=True`（首次登录除外）。

首次登录需要在本地完成，然后把 `zhihu_auth.json` 上传到服务器：
```bash
scp zhihu_auth.json ubuntu@your-vps-ip:~/zhihu_autopublish/
```
