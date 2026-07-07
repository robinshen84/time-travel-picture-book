---
name: time-travel-picture-book-lite
version: 1.0.0
description: >
  穿越绘本生成器——单风格单人物，流程完整。
  从历史检索到HTML绘本，6步流程，3个确认门。
  适合个人使用和学习参考。
  触发: "穿越绘本", "历史绘本", "做绘本", "time travel picture book"
license: MIT
---

# 穿越绘本生成器 v1.0

> 作者：瓦叔
> 开源协议：MIT License

## 定位

这是穿越绘本生成器。帮你把任何一段历史变成你亲身经历的绘本故事。

核心能力：
- 历史检索与验证（确保真实，不编撰）
- 角色设定（单人物，固定锚点）
- 提示词生成（手绘水彩风格，自动嵌入所有约束）
- 出图指导（角色锁定图先行，demo确认后铺开）
- HTML绘本组装（翻页交互+进度条+章节导航）

---

## 流程总览

```
Step 1: 需求输入 → 门1（用户确认）
Step 2: 历史检索+验证 → 门2（用户确认故事）
Step 3: 角色设定（单人物）
Step 4: 提示词生成（含故事+旁白+一致性基础）
Step 5: 出图 → 门3（demo确认后铺开）
Step 6: HTML绘本组装 → 交付
```

---

## Step 1: 需求输入

采集以下信息：

1. **穿越什么历史？** 朝代、事件、人物、主题
2. **目标读者年龄？** 决定旁白难度
3. **章节数？** 建议3-8章
4. **每章页数？** 建议4-8页

输出需求确认，用户确认后继续。

---

## Step 2: 历史检索+验证

### 检索
调用大模型搜索历史内容：
- 关键事件
- 核心人物
- 时间线
- 地理路线

### 验证
- 标注每个事件真实性：史料记载 / 学界推断 / 艺术虚构
- 虚构内容必须标注
- **铁律：不能编撰。不确定的标"存疑"，不编。**

输出历史故事+验证报告，用户确认后继续。

---

## Step 3: 角色设定（单人物）

### 角色锚点
用户描述主角的外貌特征，生成固定的角色锚点描述：

```
角色名：[XXX]
外貌锚点（固定不变）：
• 发型：[描述]
• 眼睛：[描述]
• 体型：[描述]
• 特色标记：[描述]
```

### 服装体系
每章一套服装，章内不变：

| 章节 | 场景 | 服装 |
|------|------|------|
| 第1章 | [场景] | [服装描述] |
| 第2章 | [场景] | [服装描述] |
| ... | ... | ... |

### 表情库
7种情境表情：好奇 / 惊讶 / 开心 / 害怕 / 坚定 / 悲伤 / 感动

---

## Step 4: 提示词生成

### 故事+旁白
基于历史故事+角色设定，撰写每页内容：
- 旁白：第一人称，目标读者年龄的语气，每页1-3句
- **旁白铁律**：不说教、不科普、不总结、情绪真实

### 提示词组装
每页提示词按以下顺序组装：

```
[风格前缀] + [场景描述] + [NPC描述] + [主角描述] + [旁白文字] + [色调] + [风格后缀]
```

### 风格固定（手绘水彩绘本风）

**前缀**：
```
hand-drawn watercolor children's picture book illustration, soft brush textures, warm color palette, storybook art style
```

**后缀**：
```
--ar 9:16 --niji 6
```

### 一致性基础
- 角色锚点每页重复（固定不变）
- 服装章内固定
- 色调章内固定

### 自检清单
- [ ] 角色锚点是否完整
- [ ] 服装是否章内固定
- [ ] 旁白是否适龄
- [ ] 风格前后缀是否正确
- [ ] 比例是否9:16
- [ ] 历史内容是否标注真实性

---

## Step 5: 出图

### 角色锁定图
先生成1张主角标准形象，确认一致性后再铺开。

### Demo出图
先出2-3页demo，用户确认效果后批量出图。

### 批量出图
按章节顺序逐页出图。不合格的调整提示词重新生成。

### 封面/封底
最后生成封面和封底。

---

## Step 6: HTML绘本组装

### 绘本结构
```
封面 → 目录 → 正文（按章节） → 封底
```

### 交互功能
- 翻页：键盘左右键 + 点击翻页
- 页面过渡：淡入淡出
- 章节导航条
- 阅读进度指示器

### HTML模板

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>[绘本标题]</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            background: #1a1a2e;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            font-family: 'Noto Serif SC', serif;
        }
        .book-container {
            position: relative;
            width: 100%;
            max-width: 480px;
            height: 100vh;
            overflow: hidden;
        }
        .page {
            position: absolute;
            width: 100%;
            height: 100%;
            display: none;
            flex-direction: column;
        }
        .page.active {
            display: flex;
            animation: fadeIn 0.5s ease;
        }
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        .page-image {
            width: 100%;
            flex: 1;
            object-fit: cover;
        }
        .page-narration {
            padding: 16px 20px;
            background: rgba(255,255,255,0.95);
            font-size: 16px;
            line-height: 1.8;
            color: #333;
            min-height: 80px;
        }
        .nav-bar {
            position: fixed;
            bottom: 0;
            width: 100%;
            max-width: 480px;
            display: flex;
            justify-content: space-between;
            padding: 12px 20px;
            background: rgba(0,0,0,0.7);
        }
        .nav-btn {
            color: white;
            background: none;
            border: none;
            font-size: 18px;
            cursor: pointer;
        }
        .progress-bar {
            position: fixed;
            top: 0;
            left: 0;
            height: 3px;
            background: #e94560;
            transition: width 0.3s ease;
        }
        .chapter-nav {
            position: fixed;
            top: 10px;
            right: 10px;
            background: rgba(0,0,0,0.5);
            color: white;
            padding: 4px 12px;
            border-radius: 12px;
            font-size: 12px;
        }
    </style>
</head>
<body>
    <div class="progress-bar" id="progress"></div>
    <div class="chapter-nav" id="chapterLabel"></div>
    <div class="book-container" id="book">
        <!-- 页面动态生成 -->
    </div>
    <div class="nav-bar">
        <button class="nav-btn" onclick="prevPage()">← 上一页</button>
        <button class="nav-btn" onclick="nextPage()">下一页 →</button>
    </div>
    <script>
        const pages = [
            // {image: "url", narration: "旁白文字", chapter: "第一章"}
        ];
        let currentPage = 0;

        function renderPage() {
            const book = document.getElementById('book');
            book.innerHTML = pages.map((p, i) => `
                <div class="page ${i === currentPage ? 'active' : ''}">
                    <img class="page-image" src="${p.image}" alt="">
                    <div class="page-narration">${p.narration}</div>
                </div>
            `).join('');
            document.getElementById('progress').style.width = 
                ((currentPage + 1) / pages.length * 100) + '%';
            document.getElementById('chapterLabel').textContent = 
                pages[currentPage]?.chapter || '';
        }

        function nextPage() {
            if (currentPage < pages.length - 1) {
                currentPage++;
                renderPage();
            }
        }

        function prevPage() {
            if (currentPage > 0) {
                currentPage--;
                renderPage();
            }
        }

        document.addEventListener('keydown', (e) => {
            if (e.key === 'ArrowLeft') prevPage();
            if (e.key === 'ArrowRight') nextPage();
        });

        document.addEventListener('click', (e) => {
            if (e.target.classList.contains('page-image')) {
                const rect = e.target.getBoundingClientRect();
                if (e.clientX < rect.left + rect.width / 2) prevPage();
                else nextPage();
            }
        });

        renderPage();
    </script>
</body>
</html>
```

将pages数组填入图片URL和旁白文字即可使用。

---

## 铁律

1. 历史内容不能编撰，不确定标"存疑"
2. 角色锚点固定不变
3. 服装章内固定
4. 旁白不说教、不科普、不总结
5. 全部手绘水彩风格，不能真人实拍
6. 先出demo确认再铺开

---

## 使用方法

1. 准备一个大模型API（如豆包、GPT等）
2. 按Step 1-6顺序执行
3. 每步把skill内容作为system prompt，用户输入作为user prompt
4. 确认门处等待用户确认
5. 出图使用MJ niji 6或其他生图模型
6. 最后用HTML模板组装绘本

---

## 开源协议

MIT License — 免费使用，保留作者署名。

作者：瓦叔
公众号：靠谱瓦叔AI趣探

*v1.0 · 2026-07-07 · 瓦叔创作*
