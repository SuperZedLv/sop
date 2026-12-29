# 数据库设计基线

数据库：PostgreSQL。主键建议 UUID；统一 created_at、updated_at；关键业务表增加 created_by、updated_by、version_no。文件本体存对象存储，数据库存元数据和版本关系。

## 1. 核心表

| 表 | 用途 | 关键字段建议 |
|---|---|---|
| users | 用户 | id, username, display_name, email, status |
| roles | 角色 | id, code, name |
| permissions | 权限点 | id, code, resource, action |
| user_roles | 用户角色 | user_id, role_id, scope_type, scope_id |
| role_permissions | 角色权限 | role_id, permission_id |
| drama_projects | 项目 | id, project_code, title, status, owner_id |
| project_members | 项目成员 | project_id, user_id, role_id |
| project_files | 文件及版本 | id, project_id, asset_type, object_key, sha256, version_no, parent_version_id |
| sop_documents | SOP文档 | id, title, source_url, owner, status |
| sop_document_versions | SOP版本 | id, document_id, version_label, object_key, imported_at |
| review_rules | 审核规则 | id, rule_code, category, severity, status, current_version_id |
| review_rule_versions | 规则版本 | id, rule_id, source_version_id, source_locator, source_text, normalized_description, approved_by |
| review_tasks | 安审任务 | id, project_id, status, assignee_id, rule_set_version_id |
| review_task_versions | 审核材料快照 | id, review_task_id, project_file_id, sha256 |
| review_findings | 问题发现 | id, review_task_id, rule_version_id, severity, evidence, location, status, blocking |
| review_decisions | 审核决定 | id, review_task_id, decision, reviewer_id, reason, decided_at |
| rectification_tasks | 整改任务 | id, finding_id, assignee_id, due_at, status, submitted_file_version_id |
| ai_review_runs | AI运行记录 | id, review_task_id, model, prompt_version, input_version_id, result_json, status |
| production_plans | 成品规划 | id, project_id, status, target_episode_count, owner_id |
| episode_assets | 逐集资产 | id, production_plan_id, episode_no, asset_type, file_version_id, status |
| quality_checks | 质检记录 | id, episode_asset_id, check_template_version, result, findings_json |
| delivery_accounts | 交付账号/主体 | id, target_type, channel_code, account_name, status |
| delivery_tasks | 交付任务 | id, project_id, target_type, channel_code, status, account_id |
| delivery_assets | 交付物料 | id, delivery_task_id, asset_id, requirement_code, status |
| platform_reviews | 平台审核记录 | id, delivery_task_id, status, feedback, submitted_at |
| distribution_records | 分发记录 | id, delivery_task_id, status, online_url, distributed_at |
| approval_records | 特批记录 | id, project_id, approval_type, applicant_id, approver_id, reason |
| notifications | 通知 | id, user_id, event_type, payload, read_at |
| audit_logs | 审计日志 | id, actor_id, action, resource_type, resource_id, before_json, after_json, reason |

## 2. 约束与索引
- project_code 唯一；同一项目 episode_no + asset_type + version_no 唯一。
- rule_code 唯一；规则版本不可原位更新。
- review_task_versions 必须绑定不可变文件版本和哈希。
- findings 必须保留创建时的规则版本引用；规则停用不删除历史关联。
- delivery_tasks 以 project_id + target_type + channel_code + batch_no 管理批次。
- 所有外键建立必要索引；常用筛选字段包括 project_id、status、assignee_id、due_at、channel_code、created_at。
- audit_logs 建议按时间分区或采用归档策略；普通业务角色无删除权限。

## 3. 文件版本
文件记录至少保存对象存储key、原始文件名、MIME、大小、SHA-256、上传者、上传时间、业务类型、版本号、父版本。禁止通过同名覆盖旧文件。下载前执行项目级权限校验，签发短时访问地址。

## 4. 数据一致性
- 状态机转换、业务记录和审计日志在同一事务中提交。
- 异步任务通过 outbox/任务表或可靠队列机制避免数据库提交成功但任务丢失。
- 任务重试必须幂等。
- 删除项目采用软删除或归档；不得级联清除审计和历史审核数据。
- 敏感字段最小化收集，按公司数据制度设置保留期限。
