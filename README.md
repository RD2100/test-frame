# TestFrame — 通用自动化Bug发现体系

基于成熟工具组合的自动化质量保障平台。**不重复造轮子，只做组合、适配、统一入口和报告归因。**

## 定位

- 为什么做：需要一套自动化质量保障组合；按本仓理念，不自研已有测试工具的能力，只做组合、适配、统一入口和报告归因（见下文「核心理念」与 [TOOL_SELECTION.md](TOOL_SELECTION.md)）。
- 给谁用：RD2100 名下各业务项目（仓内示例为 FitTrack 健身微信小程序）的自动化测试与回归支撑。
- 什么算做成：按 [VERIFY.md](VERIFY.md) / [QUALITY_CHECKLIST.md](QUALITY_CHECKLIST.md)，每个接入模块达到各自验收标准——核心用户路径有冒烟/回归脚本、脚本可在 CI 环境执行、失败结果可聚合归因。
- 不做什么：不自研已有工具的测试能力，不重复造轮子；本仓只承担胶水层（配置统一、命令统一、任务编排、证据收集、结果聚合、缺陷归因、CI 调用）。

## 现在

- 状态：归档（历史线，当前无维护）。master 末次提交为 2026-05-22，此后无新提交；仓内未记录替代它的项目。
- 下一步：归档仓不再迭代；后续测试能力由哪个仓/项目替代，待确认。
- 已知坑：测试脚本绑定原开发机上的项目路径（具体路径见 [.gsd/PREFERENCES.md](.gsd/PREFERENCES.md)、[docs/fittrack-test-plan.md](docs/fittrack-test-plan.md)），脱离原环境无法直接运行；环境变量需复制 `.env.template` 为 `.env` 后填写（见 [SETUP.md](SETUP.md)）。

## 入口

- 时间线：[docs/时间线.md](docs/时间线.md)
- 资料索引：[docs/资料索引.md](docs/资料索引.md)
- 运行/验证：[SETUP.md](SETUP.md)、[VERIFY.md](VERIFY.md)
- 关键文档：[TOOL_SELECTION.md](TOOL_SELECTION.md)、[ARCHITECTURE.md](ARCHITECTURE.md)、[INTEGRATION_PLAN.md](INTEGRATION_PLAN.md)、[PIPELINE.md](PIPELINE.md)

## 覆盖范围

| 领域 | 工具 | 用途 |
|------|------|------|
| Android App 冒烟 | Maestro | YAML声明式，5分钟写测试流 |
| Android App 回归 | Airtest + Poco | 图像+控件双模式 |
| 微信小程序 | miniprogram-automator | 官方唯一方案 |
| H5 / uni-app | Playwright | 三引擎跨浏览器 |
| 后端 API | MeterSphere + Apifox | 测试管理+API设计+Mock |
| 云真机兼容性 | WeTest | 国产设备最全 |
| 崩溃监控 | Sentry + Bugly | 全栈+小程序崩溃 |
| 报告聚合 | Allure | 多框架适配 |
| CI/CD | GitHub Actions + Jenkins | 轻量+灵活 |
| 缺陷归因 | 自研规则引擎 | 透明可解释 |

## 快速开始

```bash
# 1. 环境安装
bash ci/scripts/setup-env.sh

# 2. 配置项目
cp config/projects/app-android.yaml config/projects/my-app.yaml
# 编辑 my-app.yaml 填入实际值

# 3. 运行冒烟测试
python -m cli.main run --project=my-app --profile=smoke

# 4. 查看报告
python -m cli.main report --project=my-app
```

## 项目结构

```
TestFrame/
├── config/          # 配置统一层
├── cli/             # 命令统一层
├── orchestrator/    # 任务编排层
├── evidence/        # 日志证据收集层
├── aggregator/      # 结果聚合层
├── attribution/     # 缺陷归因层
├── ci/              # CI/CD脚本
├── tests/           # 测试用例仓库
├── extensions/      # 三方工具配置
└── examples/        # 集成示例
```

## 文档

- [TOOL_SELECTION.md](TOOL_SELECTION.md) — 工具选型报告
- [ARCHITECTURE.md](ARCHITECTURE.md) — 集成架构设计
- [INTEGRATION_PLAN.md](INTEGRATION_PLAN.md) — 工具接入计划
- [PIPELINE.md](PIPELINE.md) — 测试流水线设计
- [SETUP.md](SETUP.md) — 环境安装说明
- [VERIFY.md](VERIFY.md) — 验收标准

## 核心理念

> **不自研已有工具的能力，只做胶水层：配置统一、命令统一、任务编排、证据收集、结果聚合、缺陷归因、CI调用。**
