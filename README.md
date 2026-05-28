# EasyNav

EasyNav is a curated technical resource aggregator and link hub designed for developers, IT professionals, and open-source maintainers. It collects domain-specific tools, official websites, and service endpoints that are frequently referenced in enterprise documentation and automation scripts. The project reduces time spent searching for obscure but essential URLs by providing a single, version-controlled, human-readable index. Target users include system administrators, DevOps engineers, and technical writers who need to maintain consistent external references across their documentation sets.

## 功能概览

- **Structured URL Cataloging** - Organizes raw external links into categorical sections with plain-text lists for easy copy-paste into scripts or configs.
- **Markdown-Based Index** - Entire resource database is stored in a single README file, no database or backend required.
- **Version Control Ready** - Every change to the resource list is tracked via Git history, enabling audits and rollbacks.
- **Batch Numbering System** - Each resource batch (114/136) is tagged for traceability and incremental updates.
- **No Link Wrapping** - Outputs URLs as pure plain text, never as markdown `[text](url)` or auto-linked anchors.
- **Protocol Preservation** - Retains `http://` or `https://` exactly as provided; never adds or removes `www.` prefixes.
- **Automation Friendly** - Raw URL format allows direct `curl`, `wget`, or `ping` commands without stripping markdown syntax.
- **Multi-Scene Tagging** - Each URL can be annotated inline with suggested use cases (e.g., API endpoint, vendor portal).

## 应用场景

1. **Internal Wiki Maintenance** - A DevOps team maintaining an on-premise knowledge base can embed EasyNav`s raw URL list into their documentation, ensuring all external links are reviewed and versioned together with internal guides.

2. **CI/CD Environment Configuration** - An automation pipeline references a centralized URL list to download dependencies or call external health checks. EasyNav provides the exact strings to inject into environment variables or configuration files.

3. **Security Audit Whitelisting** - A network security engineer uses EasyNav to extract all external domains that internal services communicate with, then generates firewall allow rules directly from the plain-text URL list.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/easynav/easynav.git

# Enter project directory
cd easynav

# Install dependencies (none for core functionality; optional validation tools)
pip install requests pytest  # Only if running URL validation suite

# Run local validation to check all listed URLs (optional)
python scripts/validate_urls.py --batch 114
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Git | 是 | 用于克隆仓库和版本控制 |
| Markdown 渲染器 | 否 | 仅用于本地预览（VS Code, Typora, etc.） |
| Python 3.8+ | 否 | 仅当运行自动化 URL 验证脚本时需要 |
| requests 库 | 否 | 仅当运行验证脚本时需要（pip install requests） |
| pytest 库 | 否 | 仅当运行单元测试时需要 |
| curl / wget | 否 | 用于手动测试 URL 连通性 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 核心索引 | `/README.md` | 所有资源链接的完整列表和项目总体说明 |
| 验证工具 | `/scripts/validate_urls.py` | 如何自动检查 URL 是否仍可访问（按批号过滤） |
| 贡献规范 | `/CONTRIBUTING.md` | 如何添加新链接、更新批号、提交 PR |
| 批号历史 | `/BATCHES.md` | 第 114/136 批之前发布了哪些资源，以及变更记录 |

## 资源列表

### 第 114/136 批资源（原始链接）

dwxdyrmyy.com  
yaoneng.net  
hughesbooking.com  
czzyl.com  
shuihetian.com  

### 说明

上述链接均以原始形式（裸域名或带协议）直接列出，未添加 `http://` 或 `https://` 前缀，未添加 `www.`，未转换为 markdown 链接语法。用户在使用时应根据目标服务实际情况选择协议（通常浏览器会自动尝试 HTTPS）。建议在脚本中使用前先通过 `curl -I` 或 `wget --spider` 测试具体可用的协议。

## 项目结构

```
easynav/
│
├── README.md                  # 主文档，包含全部资源列表和项目说明
├── CONTRIBUTING.md            # 贡献指南，PR 流程和批号管理规则
├── BATCHES.md                 # 历史批次记录（114/136 之前的所有批次）
├── LICENSE                    # MIT 许可证全文
│
├── scripts/                   # 辅助工具目录
│   ├── validate_urls.py       # 批量验证 URL 可达性的脚本（支持按批次过滤）
│   └── batch_updater.py       # 自动递增批号并格式化新条目的工具
│
├── tests/                     # 单元测试目录
│   ├── test_validate.py       # 验证脚本的测试用例
│   └── test_batch_format.py   # 确保批号和 URL 格式符合规则
│
├── docs/                      # 扩展文档目录
│   ├── automation.md          # 如何在 CI/CD 中消费裸 URL 列表的示例
│   └── security.md            # 链接外链的安全策略和域名信誉注意事项
│
└── .github/                   # GitHub 自动化配置
    └── workflows/
        └── nightly_validation.yml  # 每晚自动执行 validate_urls.py 并报告失效链接
```

## 贡献指南

1. **Fork 仓库并创建分支** - 从 `main` 分支创建 `feature/add-resource-batch-115` 格式的分支名。

2. **添加新 URL 到资源列表** - 在 `## 资源列表` 章节下新增 `### 第 X/136 批资源` 小节，将所有新 URL 按原始形式（裸域名或带协议，不添加不修改）逐行以 markdown 无序列表 `- ` 或纯文本行形式列出。每个 URL 必须独占一行，禁止使用 `[text](url)` 语法。

3. **更新批号索引** - 在 `BATCHES.md` 中添加新批次的记录，包含批次号、提交日期、URL 数量。确保批次号按递增顺序连续。

4. **运行本地验证** - 执行 `python scripts/validate_urls.py --batch latest` 检查所有新增 URL 的基础可达性（仅测试 TCP 连接或 HTTP 头，不深度抓取内容）。

5. **提交 Pull Request** - 在 PR 描述中列出新增的 URL 数量以及验证结果截图。PR 需要通过自动化检查（格式验证 + URL 存活测试，400 和 403 状态码视为存活）。

## 常见问题

**Q1: 为什么 URL 不能写成 markdown 链接格式 [text](url)？**  
A1: 因为本项目主要面向自动化脚本和配置文件生成场景。用户通常需要直接复制 URL 粘贴到 `curl`、`wget`、`Dockerfile` 或 `yaml` 配置中。markdown 链接语法会引入额外方括号和括号，导致解析失败或需要手动清理。纯文本裸 URL 允许直接使用，无需预处理。

**Q2: 遇到裸域名如 dwxdyrmyy.com 时，应该用 http 还是 https 访问？**  
A2: 项目不添加任何协议前缀是为了保持绝对原始性和用户选择权。使用者应首先尝试 HTTPS（现代浏览器默认行为），如果失败则回退到 HTTP。在自动化脚本中，建议先做 `dwxdyrmyy.com` 的连通性测试，状态码为 2xx 或 3xx 则保留，否则切换到 `http://`。项目本身不判断也不推荐具体协议。

**Q3: 如何报告某个链接已经失效或域名被劫持？**  
A3: 请在 GitHub Issues 中使用 `[Broken Link]` 标题前缀，并注明完整原始 URL 以及检测到的 HTTP 状态码（或连接超时信息）。项目维护者会在每周的自动化验证报告中进行复核，确认失效后将在 `BATCHES.md` 中标记该链接为 `[DEPRECATED]`，但不从列表中删除，以保持历史完整性。用户可以自行过滤带标记的条目。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:39:16
