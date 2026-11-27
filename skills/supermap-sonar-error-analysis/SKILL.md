---
name: supermap-sonar-error-analysis
description: |
  分析 SonarQube 质量门失败原因并提供改进建议。

  Use this skill when:
  - 用户提供 Sonar URL 或项目 key 并询问质量门状态
  - 需要排查 Sonar 质量门失败原因
  - 需要分析代码质量指标（覆盖率、重复率、问题等）
---

# SonarQube 质量门分析 Skill

## 使用前提

1. **环境变量**: 必须设置 `SUPERMAP_SONAR_TOKEN` 环境变量
   ```bash
   # Windows
   set SUPERMAP_SONAR_TOKEN=your_token_here

   # Linux/Mac
   export SUPERMAP_SONAR_TOKEN=your_token_here
   ```

2. **网络访问**: 需要能够访问 SonarQube 服务器

3. **工具依赖**: 需要 `curl` 命令可用

## 工作流程

### Step 1: 解析输入

从用户提供的 URL 或项目 key 中提取：
- **Sonar Base URL**: Sonar 服务器地址（默认 `http://sonar.ispeco.com:9001`）
- **Project Key**: 项目唯一标识（如 `com.supermap.cloud:ispeco-dashboard-api`）
- **Pull Request ID** (可选): PR 编号

支持的输入格式：
- Sonar 项目 URL: `http://sonar.ispeco.com:9001/dashboard?id=com.supermap.cloud:ispeco-dashboard-api`
- Sonar PR URL: `http://sonar.ispeco.com:9001/dashboard?id=com.supermap.cloud:ispeco-dashboard-api&pullRequest=3099`
- 纯项目 key: `com.supermap.cloud:ispeco-dashboard-api`
- 带 PR 号: `com.supermap.cloud:ispeco-dashboard-api#3099` 或 `com.supermap.cloud:ispeco-dashboard-api PR:3099`

### Step 2: 认证方式

SonarQube 使用 **Basic Auth** 认证：
- 用户名: Token 值
- 密码: 空

```bash
curl -u "${SUPERMAP_SONAR_TOKEN}:" "http://sonar.ispeco.com:9001/api/qualitygates/project_status?projectKey=..."
```

### Step 3: 查询质量门状态

调用 Sonar API：
```bash
# 普通分支
curl -u "${SUPERMAP_SONAR_TOKEN}:" \
  "http://sonar.ispeco.com:9001/api/qualitygates/project_status?projectKey={projectKey}"

# Pull Request
curl -u "${SUPERMAP_SONAR_TOKEN}:" \
  "http://sonar.ispeco.com:9001/api/qualitygates/project_status?projectKey={projectKey}&pullRequest={pr}"
```

### Step 4: 处理质量门状态

#### 通过 (status = OK)

输出简洁成功信息：
```
✓ Sonar 质量门通过
  项目: com.supermap.cloud:ispeco-dashboard-api
  分支: master (或 PR #3099)
  覆盖率: 78.5%
  重复率: 2.3%
```

#### 失败 (status = ERROR)

进入详细分析流程（Step 5）

### Step 5: 获取详细指标

调用 API 获取失败的详细指标：
```bash
curl -u "${SUPERMAP_SONAR_TOKEN}:" \
  "http://sonar.ispeco.com:9001/api/measures/component?component={projectKey}&metricKeys=coverage,new_coverage,duplicated_lines_density,new_duplicated_lines_density,bugs,vulnerabilities,code_smells"
```

关键指标说明：
| 指标 | 说明 | 质量门关联 |
|------|------|-----------|
| coverage | 整体覆盖率 | 代码覆盖率要求 |
| new_coverage | 新代码覆盖率 | 新代码覆盖率阈值 |
| duplicated_lines_density | 整体重复率 | 代码重复率要求 |
| new_duplicated_lines_density | 新代码重复率 | 新代码重复率阈值 |
| bugs | 可靠性问题 | 可靠性评级 |
| vulnerabilities | 安全漏洞 | 安全性评级 |
| code_smells | 代码异味 | 可维护性评级 |

### Step 6: 获取问题列表

调用 API 获取问题详情：
```bash
# 获取 blocker 和 critical 级别的问题
curl -u "${SUPERMAP_SONAR_TOKEN}:" \
  "http://sonar.ispeco.com:9001/api/issues/search?componentKeys={projectKey}&severities=BLOCKER,CRITICAL&statuses=OPEN&ps=20"
```

### Step 7: 生成分析报告

输出格式：
```
✗ Sonar 质量门未通过
  项目: com.supermap.cloud:ispeco-dashboard-api
  分支: PR #3099

【失败原因】
1. 新代码覆盖率 {actual}% < 要求 {required}% （差距 {gap}%）
2. 新代码重复率 {actual}% > 要求 {required}%
3. 发现 {bugs} 个可靠性问题
4. 发现 {vulnerabilities} 个安全漏洞

【问题统计】
- Blocker: X
- Critical: Y
- Major: Z
- Minor: W
- Info: V

【主要问题】
1. [Blocker] 问题描述
   文件: src/main/java/.../File.java:行号
   规则: 规则名称

2. [Critical] 问题描述
   ...

【改进建议】
1. 添加单元测试覆盖新代码，目标达到 {required}% 覆盖率
2. 提取重复代码到公共方法/类
3. 修复 Blocker 和 Critical 级别的问题
4. ...

【参考链接】
- http://sonar.ispeco.com:9001/dashboard?id=com.supermap.cloud:ispeco-dashboard-api&pullRequest=3099
```

## 进阶：覆盖率门禁专项分析

质量门里 `new_coverage` 失败是最常见的情况。不要直接假设是当前 PR 的改动导致，按下面四步查。

### 1. 先确认新代码口径（判断责任归属）

```bash
curl -s -u "${SUPERMAP_SONAR_TOKEN}:" \
  "http://sonar.ispeco.com:9001/api/new_code_periods/show?project={projectKey}&pullRequest={pr}"
```

返回 `{"type":"NUMBER_OF_DAYS","value":"7"}` 表示新代码按「最近 7 天」统计。

**坑**：若 CI 构建日志出现 `SCM Publisher is disabled`，Sonar 拿不到提交日期，会退化为「自上次分析以来变化的文件」。此时**已合入 master 的他人改动也会被计入这个 PR 的新代码**。

实测案例：PR 相对 master 只有 1 个提交，但 Sonar 统计 `new_lines = 3281`，其中 86% 的分母来自他人已合入的其它需求改动。正确结论应是「本次改动只贡献 1 行未覆盖」，而不是「本次改动导致门禁失败」。

判断方法 —— 先按文件列出待覆盖行，再对照 git 确认每个文件的来源提交：

```bash
curl -s -u "${SUPERMAP_SONAR_TOKEN}:" \
  "http://sonar.ispeco.com:9001/api/measures/component_tree?component={projectKey}&pullRequest={pr}&metricKeys=new_coverage,new_uncovered_lines,new_lines_to_cover&strategy=leaves&qualifiers=FIL&ps=100"
```

```bash
git log --oneline -2 -- <文件路径>   # 区分「我的改动」与「他人已合入的改动」
```

### 2. 覆盖率要按「行 + 分支条件」加权算

Sonar 的 `new_coverage` **不是行覆盖率**：

```
new_coverage = (covered_lines + covered_conditions) / (lines_to_cover + conditions_to_cover)
             = ((new_lines_to_cover - new_uncovered_lines)
                + (new_conditions_to_cover - new_uncovered_conditions))
               / (new_lines_to_cover + new_conditions_to_cover)
```

只看 `new_line_coverage` 会误判过线。实测：

| 指标 | 值 |
|---|---|
| `new_line_coverage` | 81.1% |
| `new_branch_coverage` | 75.0% |
| **`new_coverage`** | **78.9%**（阈值 79%，未通过） |

一次查全部所需指标：

```bash
curl -s -u "${SUPERMAP_SONAR_TOKEN}:" \
  "http://sonar.ispeco.com:9001/api/measures/component?component={projectKey}&pullRequest={pr}&metricKeys=new_line_coverage,new_branch_coverage,new_coverage,new_lines_to_cover,new_uncovered_lines,new_conditions_to_cover,new_uncovered_conditions"
```

估算补多少才能过线：

```
目标覆盖率 = errorThreshold / 100       # 从 project_status 的 conditions 里取
需要补的单元数 = ceil(目标 × (lines_to_cover + conditions_to_cover) - 已覆盖单元数)
```

实测：553/701 = 78.89%；补 1 行 → 554/701 = 79.03%（余量仅 0.03%）；补 1 行 + 删 1 个不可达条件 → 554/700 = 79.14%。

余量低于 0.2% 时不要只补 1 行，换覆盖率最弱的文件多补几行。

### 3. 定位到具体哪一行未覆盖

```bash
# key = {projectKey}:{文件相对路径}，整体 URL 编码
curl -s -u "${SUPERMAP_SONAR_TOKEN}:" \
  "http://sonar.ispeco.com:9001/api/sources/lines?key={编码后的key}&from={起始行}&to={结束行}&pullRequest={pr}"
```

返回里每行有 `lineHits`，`lineHits = 0` 或缺失即为未覆盖。`code` 字段带 HTML 高亮标签，不是纯源码。

### 4. API 参数速查

| 用途 | 端点 | 注意 |
|---|---|---|
| 质量门状态 | `/api/qualitygates/project_status?projectKey={k}&pullRequest={n}` | 返回 `conditions` 数组，逐条看 `status` |
| 项目级度量 | `/api/measures/component?component={k}&metricKeys=...` | — |
| 文件级度量 | `/api/measures/component_tree?component={k}&qualifiers=FIL&strategy=leaves&ps=100` | `qualifiers` 只接受 `UTS`/`FIL`/`DIR`/`TRK`，传 `FILE` 报错 |
| 行级覆盖 | `/api/sources/lines?key={含文件路径的完整 key}&pullRequest={n}` | **必须用 `key`**；用 `component=` 报 `The 'key' parameter is missing` |
| 新代码口径 | `/api/new_code_periods/show?project={k}&pullRequest={n}` | — |
| PR 列表 | `/api/project_pull_requests/list?project={k}` | 能看到 `branch -> base` |

本地用 jacoco 复现时：报告在 `target/site/jacoco-ut/jacoco.xml`，`mvn test -P jacoco` 生成。解析 `<line nr="68" mi="0" ci="2"/>`，`mi` 是未覆盖指令数、`ci` 是已覆盖指令数，`mi=0 && ci>0` 才算已覆盖；`mb`/`cb` 是未覆盖/已覆盖分支数。

## 平台兼容性

自动检测当前平台并提供对应命令：

| 平台 | 环境变量设置 | 路径分隔符 |
|------|-------------|-----------|
| Windows | `set VAR=value` | `\` |
| macOS | `export VAR=value` | `/` |
| Linux | `export VAR=value` | `/` |

## 错误处理

| 错误场景 | 处理方式 |
|---------|---------|
| SUPERMAP_SONAR_TOKEN 未设置 | 提示设置环境变量 |
| Token 无效 | 提示检查 Token 是否过期或权限是否足够 |
| 项目不存在 | 提示检查 project key 是否正确 |
| 服务器不可达 | 提示检查网络或 Sonar 服务器状态 |
| API 响应异常 | 输出原始错误信息供排查 |

## 示例

### 输入
```
http://sonar.ispeco.com:9001/dashboard?id=com.supermap.cloud:ispeco-dashboard-api&pullRequest=3099
```

### 输出（质量门通过）
```
✓ Sonar 质量门通过
  项目: com.supermap.cloud:ispeco-dashboard-api
  分支: PR #3099
  覆盖率: 78.5%
  重复率: 2.3%
```

### 输出（质量门失败）
```
✗ Sonar 质量门未通过
  项目: com.supermap.cloud:ispeco-dashboard-api
  分支: PR #3099

【失败原因】
1. 新代码覆盖率 65.2% < 要求 80% （差距 14.8%）
2. 发现 3 个 Blocker 级别问题

【问题统计】
- Blocker: 3
- Critical: 5
- Major: 12

【主要问题】
1. [Blocker] 空指针异常风险
   文件: src/main/java/com/supermap/cloud/dashboard/service/AnalysisService.java:142
   规则: java:S2259 - 空指针解引用

2. [Blocker] 资源未关闭
   文件: src/main/java/com/supermap/cloud/dashboard/util/FileUtil.java:89
   规则: java:S2095 - 资源应该在使用后关闭

【改进建议】
1. 为新代码添加单元测试，补充缺失的 14.8% 覆盖率
2. 修复所有 Blocker 级别问题
3. 优先处理 Critical 级别的安全漏洞

【参考链接】
- http://sonar.ispeco.com:9001/dashboard?id=com.supermap.cloud:ispeco-dashboard-api&pullRequest=3099
```
