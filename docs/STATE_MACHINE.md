# 系统状态机

状态机为建议初始模型。最终枚举、门禁和例外须由业务SOP负责人确认。所有转换由服务端校验并写入审计日志。

## 1. 项目总状态
- draft：草稿
- preparing：资料准备中
- reviewing：安审中
- rectifying：整改中
- review_approved：安审已通过
- production_planning：成品规划中
- production_qc：成品质检中
- delivery：交付中
- distributed：分发完成
- archived：已归档
- cancelled：已取消

项目总状态是聚合展示，不替代各子流程状态。

## 2. 安审状态
- not_started
- materials_preparing
- submitted
- assigned
- reviewing
- rectification_required
- resubmitted
- rechecking
- pending_final_approval
- approved
- rejected
- cancelled

主要转换：
- materials_preparing → submitted：资料清单满足当前审核模板必填项。
- submitted → assigned → reviewing：完成分派和受理。
- reviewing → rectification_required：存在需整改问题。
- rectification_required → resubmitted：责任人提交新版本。
- resubmitted → rechecking：进入复审。
- rechecking → rectification_required：整改无效或不完整。
- reviewing/rechecking → pending_final_approval：检查和复审完成，满足审批条件。
- pending_final_approval → approved/rejected：安审负责人作出最终决定。

## 3. 整改任务状态
- open → in_progress → submitted_for_review → verified
- submitted_for_review → changes_requested → in_progress
- open/in_progress → cancelled（需授权和原因）
逾期是派生标记，不覆盖任务真实状态。

## 4. 成品规划状态
- not_started
- planning
- assets_collecting
- episode_qc
- rework
- final_check
- ready_for_delivery
- completed
- cancelled

## 5. 渠道任务状态（每个渠道独立）
- not_started
- materials_preparing
- ready_to_submit
- submitted
- platform_reviewing
- changes_requested
- resubmitted
- platform_approved
- distributing
- distributed
- failed
- cancelled

版权中心可复用独立交付任务模型，但必须保留目标类型为 copyright_center，不与渠道平台审核混为一谈。

## 6. 门禁与特批
- 默认安审未 approved，不得创建正式成品交付任务。
- 存在未关闭阻断问题，不得完成最终安审审批。
- AI结果不能触发 approved。
- 逐集质检未达到配置要求，不得标记 ready_for_delivery。
- 渠道的 platform_approved 不自动触发 distributed。
- 特批必须检查角色权限、填写原因、记录审批人及时间，并在项目时间线展示。

## 7. 并发与一致性
状态转换使用数据库事务和乐观锁/版本号，防止并发覆盖。重复提交通过幂等键处理。异步任务失败不得改变审核结论。每次状态变化保存 from_state、to_state、actor、reason、occurred_at、related_version。
