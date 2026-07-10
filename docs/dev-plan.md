# rename-cli — 完整开发计划

## 项目概述

文件批量重命名命令行工具，通过模式匹配 + 转换规则，一键批量重命名文件。
技术栈：Node.js CLI，打包为单文件 `.exe`，通过 GitHub Releases + winget 分发。

---

## Phase 1：需求分析

| 任务 | 产出物 |
|------|--------|
| 1.1 用户场景分析 | `docs/user-stories.md` |
| 1.2 功能列表（MVP） | `docs/requirements.md` |
| 1.3 边界情况梳理 | 同上文档 |
| 1.4 命令行界面原型 | 所有命令 + 参数的完整用法示例 |

**确认进入 Phase 2 前需要评审签字**

---

## Phase 2：系统设计

| 任务 | 产出物 |
|------|--------|
| 2.1 技术选型确认 | `docs/architecture.md` |
| 2.2 模块架构设计 | 模块划分图 + 数据流图 |
| 2.3 详细命令设计 | 每个子命令的 parse → execute 流程 |
| 2.4 Undo 机制设计 | JSON 文件结构、回滚策略 |
| 2.5 错误处理策略 | 各类异常的分类处理方案 |
| 2.6 打包方案 | pkg/nexe 打包配置 |
| 2.7 GitHub Actions 设计 | 自动构建 + Release workflow |

---

## Phase 3：编码实现

| 迭代 | 内容 |
|------|------|
| Iter 1 — 项目骨架 | package.json、入口、CLI 参数解析框架 |
| Iter 2 — 文件收集 | glob 通配符、递归、过滤排序 |
| Iter 3 — 命名规则 | prefix、suffix、search/replace、numbered |
| Iter 4 — 核心流程 | preview 模式、apply 执行、冲突检测 |
| Iter 5 — Undo 机制 | 保存映射 → 恢复 |
| Iter 6 — 完善体验 | 彩色输出、进度显示、--help 文档 |

---

## Phase 4：测试

| 任务 | 内容 |
|------|------|
| 4.1 单元测试 | 每个规则函数、工具函数的测试用例 |
| 4.2 集成测试 | 模拟文件系统，跑完整 preview/apply/undo 流程 |
| 4.3 边界测试 | 空目录、只读文件、特殊字符文件名、超长路径 |
| 4.4 手动验收测试 | 真实目录下跑一遍所有功能 |

---

## Phase 5：部署发布

| 任务 | 内容 |
|------|------|
| 5.1 配置打包 | pkg/nexe 打包为 `rename-cli.exe` |
| 5.2 配置 GitHub Actions | push tag 时自动构建 + 创建 Release + 上传附件 |
| 5.3 发布 v1.0.0 | 打 tag → Actions 自动发布 |
| 5.4 提交 winget | Fork winget-pkgs → 创建清单 → PR |

---

## Phase 6：运维迭代

| 任务 | 内容 |
|------|------|
| 6.1 GitHub Issue 模板 | Bug report / Feature request 模板 |
| 6.2 版本规划 | 按反馈排下一版功能 |

---

## MVP (v1.0) 功能范围

| 模块 | 功能 | 优先级 |
|------|------|--------|
| 文件选择 | 通配符 `*.txt`、`--recursive` 递归 | 必须有 |
| 命名规则 | `--prefix` / `--suffix` 前后缀 | 必须有 |
| 命名规则 | `--search` / `--replace` 查找替换 | 必须有 |
| 命名规则 | `--numbered` 序号编号（`--start` `--pad`） | 必须有 |
| 命名规则 | `--alpha` / `--字符编号`（`--start-letter` `--uppercase`） | 必须有 |
| 安全机制 | `preview` 预览 / `--dry-run` | 必须有 |
| 安全机制 | `undo` 撤销上一次操作 | 必须有 |

## 分发方案

GitHub Releases + winget-pkgs（零成本）
