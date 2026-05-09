# 真实性核查 / 红旗信号库

2026 年技术招聘最大的噪声来源：**AI 一键生成的"假项目"**、**fork 改名包装**、**模板代码堆砌**。这份文档专门处理这一类。

每条信号给出：**触发条件 + 怎么核实 + 排除方法**。

---

## 一、AI 一键生成识别（最高优先级）

### 信号 1.1：commit 时间过度集中

**触发条件**：
- 单个 repo 的 80%+ commit 集中在 24 小时内
- 或：100+ commit 集中在一个工作日
- 或：commit 时间精确到秒级别有规律间隔（疑似脚本）

**怎么核实**：
```bash
curl -s "https://api.github.com/repos/{owner}/{repo}/commits?per_page=100" | \
  jq -r '.[] | .commit.author.date' | sort | uniq -c
```
看时间分布。

**排除方法**：
- 候选人在 README 里说明"这是一次性 hackathon 项目" → 给免责
- commit 内容显示真实学习曲线（先错后对）→ 给免责
- 候选人有其他时间跨度长的 repo → 这一个不扣分

---

### 信号 1.2：commit message 的 AI 完美感

**触发条件**：
- 所有 commit message 都符合 Conventional Commits 规范且无任何中英混用、无错别字、无人话
- 例如全部是 `feat: implement user authentication module with JWT and bcrypt`、`refactor: extract validation logic into separate utility`、`docs: update README with comprehensive installation instructions`
- 没有任何 "WIP"、"试一下"、"fix typo"、"日"、"操，又错了" 这类人类痕迹

**怎么核实**：
```bash
git -C /tmp/eval-{repo} log --pretty=format:'%s' | head -50
```
读 50 条，问自己：**有人会这么写吗？**

**关键判断**：
- 真人 commit 总会有几条丑陋的：拼错、骂自己、半句话、单词 fix。
- AI 生成的 commit 不会有这些——它在每一条 message 上都"用力过猛"。

**排除方法**：
- 候选人是英语母语者 + 大公司背景（Google / Meta），可能真有这么严的规范
- 但如果是中国候选人写出全英文且无任何中英混用的 commit log → 高度可疑

---

### 信号 1.3：README 的"营销文案感"

**触发条件**：
- 用了大量 emoji 装饰 + Badges 堆砌（`![License]`、`![Build]`、`![Coverage]`、`![Made with Love]`）
- 标题是 "🚀 Awesome XXX - The Modern Way to..."
- Features 列表用 ✨ ⚡ 🎯 等装饰
- 但代码与 README 描述脱节（README 说支持 5 种数据库，代码只连过 SQLite）

**怎么核实**：
- 把 README 复制到 ChatGPT / Claude，问"这个 README 是 AI 写的可能性多大"
- 对比同一作者其他 repo 的 README——风格突变是危险信号
- 检查 README 提到的 feature 是否真有对应代码

**排除方法**：
- 候选人是产品型工程师（这种装饰可能只是审美）
- 但代码实现配得上 README 的承诺

---

### 信号 1.4：技术栈过度堆砌

**触发条件**：
- 一个简单 demo 项目用了 10+ 个流行框架（Next.js + Supabase + Tailwind + Drizzle + tRPC + Stripe + Clerk + Upstash + Vercel AI SDK + Shadcn...）
- 但每个框架都只用了 5%
- package.json 里 50+ 依赖

**怎么核实**：
```bash
cat package.json | jq '.dependencies | keys | length'
# 然后看每个依赖在代码里是否真的被使用
```

**怎么解释**：
- AI 倾向于"塞所有热门技术给我看效果"
- 真人会按需选择，砍掉用不上的

**排除方法**：
- 项目本身就是 "tech showcase" / 学习目的（但这种不能算实战项目）

---

### 信号 1.5：没有"修 bug"的 commit

**触发条件**：
- 全部 commit 都是 "feat:" 或 "add:"
- 没有 "fix:"、"revert:"、"refactor:"
- 没有任何"我之前理解错了"的痕迹

**为什么是红旗**：
- 真人写代码必然犯错和回滚
- AI 一次性生成"完美代码"，没有错误演化历史

**怎么核实**：
```bash
git -C /tmp/eval-{repo} log --pretty=format:'%s' | grep -iE 'fix|bug|revert|wrong|mistake|sorry' | wc -l
```
如果 100 条 commit 中 0 条 "fix" → 强红旗。

---

### 信号 1.6：依赖 LLM API 但没有 prompt 管理痕迹

**触发条件**：
- 项目调用了 OpenAI / Anthropic API
- 但没有 `prompts/` 目录、没有 prompt template 文件、prompt 直接硬编码在代码里
- 或：prompt 是从某个开源项目原样复制的

**为什么是红旗**：
- 真做 AI 应用的工程师会反复 iterate prompt，留下 prompt 版本管理痕迹
- 一键生成的 AI 应用 prompt 都是 boilerplate

**怎么核实**：
- 全文搜 `system prompt`、`prompt`、`chat completion`
- 看 prompt 是否有针对业务场景的具体调优

---

## 二、Fork 改名 / 抄袭识别

### 信号 2.1：是 fork 但不显示

**触发条件**：
- 项目结构与某个知名开源项目高度相似
- 但 GitHub 没有 "forked from" 标记（说明是 clone 后重新建仓）

**怎么核实**：
- WebSearch 项目独特的目录结构 + 关键文件名
- 例如：`grep -r "{独特字符串}" .` 搜 README 中的独特表述
- 看有没有同名 / 名字相近 / 时间更早的开源项目

---

### 信号 2.2：完全模板项目

**触发条件**：
- `create-next-app` / `create-react-app` / `vue create` 等脚手架的默认页面还在
- 自己只改了 logo 和标题
- 主要内容都是脚手架自带

**怎么核实**：
- 看 README 是否还在讲 "Welcome to Next.js"
- 看 `pages/index.tsx` 或 `src/App.tsx` 是否是默认欢迎页

---

### 信号 2.3：fork 比原创多 3 倍以上

**触发条件**：
- 用户主页 50 个 repo，其中 40 个是 fork
- 自己原创的 repo 只有 README，没有代码

**怎么核实**：
```bash
curl -s "https://api.github.com/users/{user}/repos?per_page=100" | \
  jq '[.[] | {name, fork}] | group_by(.fork) | map({key: .[0].fork, count: length})'
```

**怎么解释**：
- fork 多本身不扣分（学习 / 准备贡献都是合理的）
- 但**原创太少**说明候选人没有自主项目能力

---

## 三、刷流量 / 包装识别

### 信号 3.1：Star 数量异常

**触发条件**：
- 项目有 1000+ stars
- 但 issue 数量为 0、forks 不足 10、real users 痕迹无

**怎么核实**：
- 看 stargazers 列表是否都是新账号（GitHub 上 "stargazers" 页面）
- 看 trending 历史（是否突然进入 trending）
- 用 https://github.com/marketplace/star-history 看曲线

**怎么解释**：
- 真火的项目会有真实的 issue / PR 流量
- 买 stars 不会买 issue

---

### 信号 3.2：贡献图刷亮

**触发条件**：
- 用户主页贡献热力图全绿
- 但仔细看具体 repo，每天的 commit 都是 "Update README.md" 这类无意义提交

**怎么核实**：
- 翻几个具体的"绿色日"，看那天到底 commit 了什么

**怎么解释**：
- GitHub 贡献图刷起来很容易（`echo "$(date)" >> log.md && git commit && git push`）
- 看具体 commit 内容才有意义

---

### 信号 3.3：所有项目都"刚好为求职准备"

**触发条件**：
- 所有项目创建时间集中在最近 2-3 个月
- 项目主题刚好对应当下面试热门（AI Agent / RAG / MCP / vector database）
- 项目深度不足，都停在 demo 阶段

**怎么核实**：
- 看用户的 GitHub 注册时间 vs 项目集中创建时间
- 看是否有更早的、稚嫩的、但是真实的项目

**怎么解释**：
- 这不一定是造假，但说明候选人**为了求职临时学的**
- 评估时要降低对这些项目的权重，多问"加入后还会不会持续投入这个领域"

---

## 四、真人但水平虚高识别

### 信号 4.1：所有"实现"实际是调用别人的 API

**触发条件**：
- README 写"实现了 XX"
- 看代码是 `from openai import...; openai.chat.completions.create(...)`
- 自己只写了几十行胶水代码

**怎么解释**：
- 这本身不是问题——很多产品就是聪明的 API 编排
- 但候选人简历如果写"研发了 XXX 算法"这就是夸大
- 评估时要区分**能力主张**和**实际能力**

---

### 信号 4.2：AI Coding 完全代写

**触发条件**：
- 代码风格统一到极致（说明是同一个 AI 生成）
- 所有变量命名都是教科书级别（`firstName`、`isUserAuthenticated`）
- 没有任何"用奇怪缩写赶时间"的痕迹

**怎么解释**：
- 2026 年用 AI 写代码是常态，不扣分
- 但要看候选人是否能解释代码的关键决策（面试时问）
- "用 AI 写"不是问题，"不能解释自己的代码"才是

**面试建议**：让候选人对着自己的代码讲为什么这一行用了 X 而不是 Y。

---

## 五、综合判断流程

收到一个 repo / 用户后，按这个顺序快速过：

1. **30 秒过滤**：commit 时间分布是否极端集中？→ 是 → 直接给真实性低分
2. **2 分钟核查**：commit message 是否全是 AI 完美感？是否没有 fix commit？→ 累积扣分
3. **5 分钟核查**：README 与代码是否对得上？依赖与使用是否对得上？→ 判断"主张"vs"实际"差距
4. **必要时**：抽 1-2 段代码让候选人在面试时讲清楚

## 输出真实性评分时的语言模板

```
真实性评分: 6/10

可信证据:
- ✅ commit 时间跨度 8 个月，符合自然学习节奏
- ✅ 有 12 条 fix / revert 类 commit，看到真实修 bug 痕迹
- ✅ README 在 v0.3 → v1.0 之间被重写过 3 次（演进可见）

可疑点:
- ⚠️ 全部 commit 都是英文且无中英混用，但候选人是中国大陆教育背景
- ⚠️ package.json 中 LangChain 列在依赖里但代码中无使用

建议面试切入: 让候选人讲一下 commit `a3f2b1` 这次修 bug 是怎么发现问题的、当时怎么调试的（追问 30 秒就能看出真假）
```

## 给 HR 的"翻译"

不要在给 HR 的报告中说"AI 一键生成"——这是技术黑话，HR 听不懂背景。改成：

- "这个项目的成长痕迹比较单薄，建议面试时让候选人详细讲一下做这个项目的过程中遇到的最大困难"
- "项目看起来完整度高，但缺少一些'走过弯路'的痕迹，可能是基于成熟模板快速完成的，不一定能完全代表候选人独立解决问题的能力"
