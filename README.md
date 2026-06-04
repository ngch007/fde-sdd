# 精灵云 FDE-SDD-SKILL

面向精灵云FDE的端到端SDD规范驱动研发 Skill，覆盖需求→方案→开发→部署→验证→复盘→排障全链路。

## 技术栈
- **后端**：Java、SpringBoot、MyBatis/MyBatis-Plus、MySQL、Redis
- **前端**：Vue3、Vite、Element Plus
- **运维**：Linux、Docker、K8s

## 适用场景
国产化/信创、涉密内网、等保合规、驻场交付、范围管控

## 能力清单

| Skill 能力 | 说明 |
|-----------|------|
| sdd_start | SDD工作项启动 |
| sdd_analyze | 需求分析 → analysis.md |
| sdd_design | 方案设计 → design.md |
| sdd_plan | 任务拆解 → tasks.md |
| sdd_exec_backend | Java后端代码生成 |
| sdd_exec_frontend | Vue3前端代码生成 |
| sdd_deploy | Docker/K8s/国产化部署脚本 |
| sdd_verify | 测试验证报告 |
| sdd_review | 交付复盘与知识沉淀 |
| debug_log | 现场日志排障 |
| hotfix | 紧急热修复 |
| doc_delivery | 交付文档生成 |
| gen_api_spec | 前后端接口规范 |
| gen_project_struct | 标准项目结构 |

## 快速使用

执行完整SDD流程：
```
需求→方案→任务→Java后端→Vue前端→部署→验证→复盘
```

## 文件说明
- `skill.yaml` — Skill 元数据配置
- `system_prompt.md` — 系统提示词与全部规范（项目结构、接口规范、检查清单）

## 交付检查清单
详见 `system_prompt.md` 末尾的 Delivery Checklist 章节。
