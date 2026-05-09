# Example A — 看似稀疏的 maintainer（虚构案例）

> ⚠️ **本案例完全虚构**——人物、组织、项目均为杜撰，仅用于演示 `github-as-resume` 在"组织级核查"路径下的工作方式。
> 任何与现实人物或组织的相似都是巧合。

---

## 触发场景

候选人：`@bridge-keeper`（虚构）

输入：用户在 Claude Code 里说"评估候选人 https://github.com/bridge-keeper"

## Step 1：抓数据（GitHub API）

返回的 user.json 关键字段：

```json
{
  "login": "bridge-keeper",
  "name": null,
  "bio": "https://relayhub.io",
  "company": "@relayhub-team",
  "location": "Hangzhou",
  "blog": "",
  "followers": 187,
  "following": 23,
  "public_repos": 12,
  "created_at": "2017-08-21T..."
}
```

repos.json：12 个 repos，**11 个是 fork，1 个是 README only 的 placeholder repo**。

events.json：最近 90 天 0 个公开 event。

## Step 2：准入门槛检查

- 原创 repo < 2 ❌
- 最早 commit < 90 天 ❌（最早 commit 在 2017 年，但近期 events 为 0）
- followers ≥ 50 ✅（187）
- bio 有实质内容 ✅（项目链接）

→ **不触发 thin mode**（bio 有线索 + followers 足够）

## Step 3：身份链推断

**第一印象画像**：低调员工 + 有项目链接 = 疑似 maintainer 画像

**画像 vs 项目主题对齐性检查**：
- bio 是 `https://relayhub.io` —— 暴露 relayhub 是核心项目
- company 是 `@relayhub-team` GitHub 验证 —— 是该 org 成员
- 但个人 namespace 全是 fork —— **典型 maintainer 画像，工作产出在组织仓库**

→ **必须做组织级核查**

## Step 4：组织级核查

```bash
curl -s "https://api.github.com/repos/relayhub-team/router/contributors?per_page=50"
curl -s "https://api.github.com/search/issues?q=author:bridge-keeper+org:relayhub-team+type:pr&per_page=100"
```

虚构核查结果：
- 在 `relayhub-team/router` contributor 排名 **#5**（412 commits）
- 在 relayhub-team org 共 **89 个 PR**，**87 merged（97% merge 率）**
- 关键 PR：`#42 v0.3.0 Release`、`#118 v0.5.0 Release`、`#287 Refactor: extract proxy layer`
- 多次 revert 同事 PR（说明有 maintainer 权限）

## Step 5：身份链总结

```
- 真实姓名：未公开
- 位置：杭州
- 个人品牌：无 blog / Twitter
- GitHub 注册：2017-08（约 9 年）
- followers / following：187 / 23（专业小圈层认可）
- 组织级核查：
  - relayhub-team/router contributor #5（412 commits）
  - org 总 89 PR / 97% merge 率
  - 多次主导版本 release
- 身份猜测（未证实）：relayhub 项目核心 maintainer，杭州本地工程师
- 当前状态推断：在职（最后 PR 在 2 个月内）
- 接触策略建议：高级技术专家挖角难度高，先做意向探测
```

---

## 双视角报告（节选）

### 一、HR 视角（90 秒读完）

**推荐度：🟢 强烈推荐（接触难度高）**

⚠️ 判断陷阱：个人 GitHub 看起来"几乎空"——0 原创 + 11 fork + 90 天没活动。**这是错的**——bio 一句 `https://relayhub.io` 就足够暴露身份信号。所有产出都在 `relayhub-team` 组织仓库下。

**三句话画像**：
1. relayhub 项目核心 maintainer（contributor 排名 #5），杭州本地，9 年 GitHub 老用户
2. 优势：代码协作能力（97% PR merge 率）+ 多次主导版本 release + 在 relayhub 项目内部有 maintainer 权限
3. 短板：没有公开个人品牌（无 blog / 无 Twitter），可能不擅长对外输出；也没有 C 端产品经验

**接触策略**：
- 不要走标准 HR 流程——会被忽略
- 通过 relayhub 中文社区 / 杭州本地技术圈引荐
- 邮件接触可以，提到具体 PR（"我看了 router 的 v0.5.0 release..."）
- 薪资期望应该是杭州资深工程师水平起步

### 二、技术视角（评分卡）

| 维度 | 得分 | 关键证据 |
|---|---|---|
| 潜力 / 学习曲线 | 7/10 | 9 年时间跨度但近期没看到新方向探索 |
| 工程素养 / 协作 | 9/10 | 97% PR merge 率 + 多次 release manager + maintainer 级权限 |
| 产品思维 / 商业感 | 6/10 | B 端开发者视角强，但纯 infra 派 |
| 真实性 | 10/10 | relayhub-team org GitHub 验证 + 公开 contributor 排名 |

**综合评分（按"资深"权重）**：8.30 / 10

---

## 这个例子展示了什么

1. **个人 namespace 稀疏 ≠ 候选人差**——产出可能在组织仓库
2. **bio 一行字能省 30 分钟评估时间**——`https://relayhub.io` 就是身份链推断的关键钩子
3. **组织级核查必须做**——光看个人页会漏掉宝藏候选人
4. **触达难度 ≠ 不可触达**——但需要切换"建立合作关系"思维而不是"评估候选人"思维
