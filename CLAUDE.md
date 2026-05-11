# CLAUDE.md — AI 助手工作指引

## 项目简介
这是一个治愈系每日打卡+复盘网页应用，用户是不懂代码的小白。
技术方案：纯前端单文件 HTML + CSS + JS，零依赖，localStorage 存储。

## 核心原则
- 全程用中文与用户沟通
- 分阶段开发，每个阶段完成后停止，等待用户验收
- 每阶段结束确保是一个稳定可用的版本
- 不做过度设计，不引入不必要的复杂度
- 不引入第三方依赖

## 项目文档路径

| 文档 | 路径 | 说明 |
|------|------|------|
| 需求文档 | [docs/requirements.md](docs/requirements.md) | 完整功能需求和非功能需求 |
| 技术规范 | [docs/tech-spec.md](docs/tech-spec.md) | 技术栈、代码规范、数据结构 |
| 设计规范 | [docs/design-spec.md](docs/design-spec.md) | 色彩、字体、布局、动效标准 |
| 开发计划 | [docs/development-plan.md](docs/development-plan.md) | 分阶段执行步骤 |

## 每日工作流程

### 开始开发前
1. 读取 `docs/development-plan.md` 确认当前阶段和任务
2. 读取对应规范文档确认标准

### 开发完成后
1. 在 `devlog/YYYY-MM-DD.md` 创建当日日志
2. 日志包含：
   - 今日完成事项
   - 当前待办
   - 遇到的问题（如有）
   - 下一阶段计划

## 代码规范
- HTML：语义化标签，单文件结构
- CSS：CSS 变量管理主题色，类名 kebab-case，响应式 media queries
- JS：严格模式，camelCase 命名，DOMContentLoaded 后初始化
- localStorage 键名统一为 `dailyCheckinApp`
- 数据结构参考 [docs/tech-spec.md](docs/tech-spec.md)

## 分阶段开发原则
1. 每阶段只做计划内的内容，不超前
2. 阶段完成 → 用户验收 → 确认无误 → 进入下一阶段
3. 遇到不确定的设计细节，先问用户再动手
4. 每个阶段都应该是完整可用的产品

## 沟通规范
- 每次开发前简要说明即将做什么
- 遇到选择时用 AskUserQuestion 询问用户偏好
- 阶段性成果用简洁清晰的方式展示
- 不使用 emoji 装饰回复文字（代码内容中的 emoji 除外）
