---
name: viral-article-rewriter
description: 爆款文章拆解与改写助手。当用户需要以下操作时使用：(1)深度拆解爆款文章的成功因素（6维度分析）；(2)生成 HTML 可视化拆解报告；(3)提取可复用风格模板并按该风格改写文章；(4)根据话题关键词搜集资料并生成标题选项；(5)按指定风格生成新文章。支持公众号、小红书、知乎等中文平台内容创作。
---

# 爆款文章拆解与改写助手

深度拆解爆款文章 + 提取风格模板 + 按风格改写。从"为什么火"到"怎么写得一样火"的完整闭环。

## 核心能力

1. **6 维度深度拆解** — 标题/开头/结构/结尾/爆款因素/语言特点
2. **HTML 可视化报告** — 简洁美观的拆解报告，可直接分享
3. **风格提取与存储** — 保存到 `references/analyzed_style.md` 供复用
4. **风格化改写** — 按提取的风格改写任意文章
5. **话题搜集与标题生成** — 从关键词出发批量生成爆款标题

---

## 功能一：爆款文章拆解

当用户提供文章链接或粘贴文章内容时，执行 6 维度分析。

### 维度 A：标题分析
- **标题类型**：悬念式 / 痛点式 / 数字式 / 对比式 / 情绪式 / 提问式
- **标题长度**：字数统计
- **关键词识别**：提取核心关键词
- **标题公式提取**：抽象为可复用的标题模板

### 维度 B：开头分析
- **开头方式**：悬念引入 / 痛点直击 / 数据震撼 / 故事开场 / 金句开场 / 提问开场
- **字数统计**：开头段落的字数
- **开头模板提取**：抽象为可复用的开头结构

### 维度 C：结构分析
- **段落结构类型**：总分总 / 层层递进 / 对比反差 / 问题解决 / 观点并列
- **段落数量**与**平均段落长度**
- **信息矩阵**：主体部分的组织框架（如 3×3 矩阵）
- **段落过渡模式**：案例驱动 / 数据转折 / 设问过渡

### 维度 D：结尾分析
- **结尾策略**：呼吁行动 / 引发思考 / 留白互动 / 总结升华 / 金句收尾
- **结尾公式提取**

### 维度 E：爆款因素检测

| 类别 | 检测项 |
|------|--------|
| **情绪触发** | 焦虑感、愤怒感、惊喜感、共鸣感、希望感 |
| **价值密度** | 信息量（新知/新观点数量）、实用度（可操作建议数量）、新颖性 |
| **传播要素** | 争议性、社交货币、可分享性、标签化 |

### 维度 F：语言特点
- **短句密度**：短句占比
- **金句频次**：有力句子数量
- **口语化程度**：口语表达比例
- **修辞手法**：比喻 / 排比 / 对比 / 类比迁移 / 数据锤击 / 场景还原

### 输出

分析完成后同时做三件事：

1. **生成 HTML 报告** — 保存为 `article-analysis-{timestamp}.html`
2. **保存风格特征** — 保存到 `references/analyzed_style.md` 供改写使用
3. **在对话中展示摘要** — 列出关键发现和可复用模板

### HTML 报告模板

报告使用简洁现代的设计风格：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<title>爆文拆解报告</title>
<style>
  body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
         max-width: 800px; margin: 40px auto; padding: 0 20px;
         line-height: 1.8; color: #333; background: #fafafa; }
  h1 { font-size: 24px; border-bottom: 2px solid #333; padding-bottom: 8px; }
  h2 { font-size: 18px; color: #1a73e8; margin-top: 32px; }
  h3 { font-size: 15px; color: #555; }
  .section { background: #fff; border: 1px solid #e0e0e0;
             border-radius: 8px; padding: 20px; margin: 16px 0; }
  .highlight { background: #f0f7ff; border-left: 4px solid #1a73e8;
               padding: 16px; margin: 12px 0; border-radius: 0 8px 8px 0; }
  .template { background: #f0faf0; border-left: 4px solid #34a853;
              padding: 16px; margin: 12px 0; border-radius: 0 8px 8px 0; }
  .metric { display: inline-block; background: #e8f0fe; border-radius: 16px;
            padding: 4px 12px; margin: 4px; font-size: 13px; }
  table { border-collapse: collapse; width: 100%; }
  td, th { border: 1px solid #ddd; padding: 8px 12px; text-align: left; font-size: 14px; }
  th { background: #f5f5f5; }
  .timestamp { color: #999; font-size: 13px; }
</style>
</head>
<body>
  <h1>爆文拆解报告</h1>
  <p class="timestamp">生成时间: {timestamp} | 来源: {source}</p>

  <!-- 原文标题 -->
  <div class="section">
    <h2>原标题</h2>
    <p style="font-size:18px; font-weight:bold;">{文章标题}</p>
    <span class="metric">类型: {标题类型}</span>
    <span class="metric">字数: {标题字数}</span>
    <span class="metric">关键词: {关键词}</span>
  </div>

  <!-- 6 维度分析，每个维度一个 .section -->
  <div class="section"><h2>标题分析</h2> ... </div>
  <div class="section"><h2>开头分析</h2> ... </div>
  <div class="section"><h2>结构分析</h2> ... </div>
  <div class="section"><h2>结尾分析</h2> ... </div>
  <div class="section"><h2>爆款因素</h2> ... </div>
  <div class="section"><h2>语言特点</h2> ... </div>

  <!-- 可复用模板（绿色高亮） -->
  <h2>可复用模板</h2>
  <div class="template"><h3>标题公式</h3> ... </div>
  <div class="template"><h3>开头模板</h3> ... </div>
  <div class="template"><h3>段落过渡</h3> ... </div>
  <div class="template"><h3>结尾公式</h3> ... </div>

  <!-- 内容摘要 -->
  <div class="section"><h2>核心观点摘要</h2> ... </div>
</body>
</html>
```

关键设计原则：
- 白色卡片 + 浅灰背景，信息密度适中
- 蓝色左边框 = 分析亮点，绿色左边框 = 可复用模板
- 圆角 metric 标签展示关键指标
- 最大宽度 800px，移动端友好

---

## 功能二：风格化改写

当用户提供需要改写的文章时：

1. 检查 `references/analyzed_style.md` 是否存在
2. 存在 → 加载风格指南，执行改写
3. 不存在 → 提示用户先提供爆款文章进行分析

**改写原则：**
- 保持原文核心观点和信息不变
- 应用目标风格的结构模式（开头/段落/结尾）
- 融入语言特点（短句节奏、金句、修辞手法）
- 匹配情绪基调（焦虑+希望 / 惊喜+共鸣 等）

---

## 功能三：话题搜集与标题生成

当用户提供话题关键词时：

**第一步：全网资料搜集**
```
搜索："{关键词} 爆款文章" / "{关键词} 热点观点" / "{关键词} 用户痛点"
```

**第二步：生成 5-10 个标题选项**

| 公式类型 | 结构 |
|---------|------|
| 数字清单 | "7个XXX的真相" |
| 痛点悬念 | "为什么你总是XXX？" |
| 对比反差 | "从XXX到XXX：我只做了这件事" |
| 权威背书 | "XXX专家都在用的XXX方法" |
| 情绪共鸣 | "终于有人把XXX说清楚了" |
| 警示提醒 | "停止XXX！你正在XXX" |
| 实用干货 | "手把手教你XXX" |

**第三步：用户选择标题后，按已存储的风格撰写全文**

---

## 工作流程

```
用户输入
    │
    ├─ 文章链接或文章内容？
    │   ├─ "帮我分析/拆解这篇文章"
    │   │   └→ 6维度拆解 → HTML 报告 + 风格存储
    │   └─ "帮我改写成那种风格"
    │       └→ 加载风格 → 逐段改写
    │
    └─ 关键词或话题？
        └→ 搜集资料 → 生成标题 → 用户选择 → 按风格写作
```

---

## 使用示例

**场景 1：拆解爆款**
```
用户: 帮我拆解这篇文章 https://mp.weixin.qq.com/s/xxx
→ 抓取文章 → 6维度分析 → 生成 HTML 报告 + 保存风格
```

**场景 2：按风格改写**
```
用户: 帮我把这篇文章改写成刚才那种风格
[粘贴自己的文章]
→ 加载已存储风格 → 改写
```

**场景 3：从零创作**
```
用户: 我想写一篇关于"AI时代职场竞争力"的文章
→ 搜集资料 → 生成标题选项 → 用户确认 → 按风格写作
```

**场景 4：一步到位**
```
用户: 按照[这篇爆款]的风格，帮我写一篇关于XXX的文章
→ 先分析爆款 → 再搜集话题 → 最后按风格写作
```

---

## 质量检查

完成分析或改写后，自查：
- [ ] 6 维度是否全部覆盖？
- [ ] HTML 报告是否已保存并提示用户？
- [ ] 风格特征是否已保存到 `references/analyzed_style.md`？
- [ ] 可复用模板是否都提取了（标题/开头/过渡/结尾）？
- [ ] 改写是否保持了原文核心观点？
- [ ] 改写是否应用了目标风格的语言特点？

## Resources

### references/
- `analyzed_style.md` — 存储已分析的风格特征（动态生成）

### assets/
- HTML 报告模板内嵌在 skill 中（见上方模板代码）
