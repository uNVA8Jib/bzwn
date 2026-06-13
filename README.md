# TechResourceHub

TechResourceHub 是一个面向开发者、技术学习者与数字游民的开源资源聚合平台。项目旨在解决信息碎片化问题，通过结构化整理高质量外部技术资源链接，帮助用户快速定位可信的学习资料、工具站点与社区入口。所有收录资源均经过人工初筛，确保内容相关性与站点稳定性，避免低质或失效链接干扰用户体验。

本项目特别适合希望系统化构建知识图谱的中级开发者、准备认证考试的技术人员，以及寻找专业服务（如健康、教育、可持续生活）交叉领域资源的复合型人才。不同于通用搜索引擎，TechResourceHub 聚焦“可信赖的小众优质站点”，强调长期可用性与垂直深度，而非流量热度。

## 功能概览

- **结构化外链管理**：以 YAML/JSON 格式维护资源元数据，支持分类、标签与描述字段。
- **静态站点生成**：基于 Hugo 构建，一键生成响应式文档网站，无需后端依赖。
- **自动化健康检查**：集成 GitHub Actions 定期校验链接有效性，标记失效资源。
- **多语言元数据支持**：资源描述可扩展至中英双语，适配国际化团队协作。
- **贡献者友好流程**：提供清晰的 PR 模板与验证脚本，降低社区参与门槛。
- **离线可用文档**：生成的站点支持 PWA，可在无网络环境下查阅资源列表。
- **隐私优先设计**：不嵌入任何第三方追踪脚本，保障用户浏览安全。
- **CI/CD 集成示例**：附带完整流水线配置，展示从提交到部署的端到端流程。

## 应用场景

- **技术认证备考**：考生可通过本项目快速访问官方培训站点（如 CCNA 相关资源），避免搜索陷阱。
- **远程工作者资源整合**：数字游民可一站式发现健康疗愈、意识提升等辅助生活服务站点。
- **教学素材库构建**：讲师可将本项目作为课程推荐资源清单，直接嵌入教学大纲。
- **企业内网知识门户**：IT 部门可私有化部署，定制内部技术参考链接集。
- **开源项目冷启动**：新项目维护者可借鉴本项目的资源组织逻辑，快速搭建文档骨架。

## 快速开始

```bash
git clone https://github.com/techresourcehub/main.git
cd main
pip install -r requirements.txt
hugo server --buildDrafts
```

## 安装要求

| 依赖            | 必需   | 说明                                      |
|-----------------|--------|-------------------------------------------|
| Git             | 是     | 版本控制工具，用于克隆与同步仓库          |
| Python 3.8+     | 是     | 运行链接校验脚本与元数据处理工具          |
| Hugo 0.110+     | 是     | 静态站点生成器，需 extended 版本支持 SCSS |
| Node.js 16+     | 否     | 仅当需本地构建搜索索引时使用              |
| Make            | 否     | 简化常用命令执行，非必需但推荐            |

## 文档导航

| 层面       | 目录                     | 回答的问题                               |
|------------|--------------------------|------------------------------------------|
| 入门       | /docs/getting-started.md | 如何本地运行并查看资源列表？             |
| 贡献       | /docs/contributing.md    | 提交新资源链接需要遵循哪些格式规范？     |
| 架构       | /docs/architecture.md    | 项目如何组织元数据与生成静态页面？       |
| 自动化     | /docs/ci-cd.md           | 链接健康检查工作流如何配置与触发？       |

## 资源列表

### 技术培训类
www.ccna-training-philippines.com

### 健康与疗愈类
www.goshenhealingcenter.com

### 可持续生活类
www.chrystalspurehoney.com  
www.consciouslivinginstitute.com

### 社区与媒体类
www.bubblesfm.com

## 项目结构

```
main/
├── config.yaml                 # Hugo 站点配置主文件
├── content/
│   └── resources/              # 资源元数据存放目录（YAML 格式）
├── data/
│   └── links.json              # 自动生成的链接索引（供 API 使用）
├── layouts/                    # Hugo 模板文件
│   ├── index.html
│   └── resource/single.html
├── static/                     # 静态资源（CSS, JS, 图标）
│   └── js/
│       └── offline-search.js
├── scripts/
│   ├── validate_links.py       # 链接有效性校验脚本
│   └── import_new.py           # 批量导入新资源辅助工具
├── .github/
│   └── workflows/
│       └── link-check.yml      # GitHub Actions 工作流定义
└── docs/                       # 项目自身文档源文件
```

## 贡献指南

1. Fork 本仓库并在本地创建新分支（`git checkout -b add-new-resource`）。
2. 在 `content/resources/` 目录下新增 YAML 文件，严格遵循现有 schema（含 title, url, category, description 字段）。
3. 运行 `python scripts/validate_links.py --local` 确保新增链接可访问且格式合规。
4. 提交 PR 并填写模板中的资源来源说明与适用场景描述。
5. 维护者将在 72 小时内完成审核，合并后资源将出现在下一次站点构建中。

## 常见问题

**Q: 为什么我的 PR 被拒绝了？**  
A: 常见原因包括：URL 未按原始格式提交（如擅自添加 https://）、描述过于营销化、或资源与现有分类明显不符。请仔细阅读贡献指南中的格式示例。

**Q: 如何报告失效链接？**  
A: 可直接在对应资源 YAML 文件中将 `status` 字段设为 `deprecated` 并提交 PR，或在 Issues 中提供 URL 与失效时间戳，维护团队会优先处理。

**Q: 能否批量导入多个链接？**  
A: 可以。使用 `scripts/import_new.py` 脚本并提供 CSV 输入（含必要字段），但需人工复核每条记录的分类准确性。

## 许可证

MIT License

Copyright (c) 2026 TechResourceHub Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

> 外链数量: 5 | 生成时间: 2026-06-13 21:49:43
