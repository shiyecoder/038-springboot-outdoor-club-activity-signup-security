# 户外俱乐部活动报名与安全管理系统

**项目编号** `038`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 038，户外俱乐部活动报名与安全管理系统」。具体材料以回复为准。

## 项目简介

系统面向徒步、骑行、露营等户外俱乐部，管理会员能力档案、活动方案、风险评估、报名资格、装备清单、编组、签到、节点报平安、异常事件和活动归档。不提供实时救援或导航，用人工报平安和联络人机制实现管理。

#### 适用角色

- **会员**　维护能力、紧急联系人、报名、装备自查、报平安和活动评价。
- **领队**　编制方案、审核报名、分组、行前检查、节点确认和事件处置。
- **安全员**　评审风险、审核装备和应急预案、复盘异常事件。
- **俱乐部管理员**　维护活动类型、能力等级、路线档案、人员资质和统计。

#### 核心功能

- **会员档案**　年龄、紧急联系人、户外经验、技能证明、可参加等级、保险有效期和历史评价。
- **风险评审**　从天气、路线、人群、通讯、交通和应急资源评分，安全员审批或退回。
- **报名校验**　根据年龄、能力等级、保险、必要技能和同时段活动校验。
- **分组管理**　按人数、能力与经验分组，设组长、收尾和紧急联系链。
- **节点报平安**　领队在计划节点记录到达时间、人数、人员异常和照片。
- **异常事件**　人员掉队、受伤、迷路、天气恶化、行程中止的措施、联络和结果记录。

报名与安全记录列表默认按“待本人处理优先、更新时间倒序”排列，并提供全部、待办、处理中、已完成和异常等快捷标签。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统根据路线难度、海拔爬升、预计时长与参与者历史活动、健康声明、装备完整度形成匹配提示，高风险不匹配须领队人工确认。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **行前安全清单**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **现场签到与事件记录**　单独呈现“参与者能力与路线风险匹配”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **活动**　草稿→待风险评审→报名中→行前检查→进行中→待归档→已完成。
- 关键资质、保险或装备不合格时领队不能强制通过，需安全员处理。
- 异常事件未完成复盘不得归档，复盘结论可更新路线风险档案。

- **主流程**　活动发布→报名申请→能力审核→行前确认→活动签到→安全归档。

#### 系统设计

**技术与安全要求**

路线图、预案、资质、保险、装备照片和事件证据使用上传组件。紧急联系人信息只在活动执行期内对领队与安全员可见。

#### 可演示的业务场景

**统计与验收**

统计活动类型、难度、报名/到场率、会员能力、装备缺失、节点准时率、事件类型和路线评分。验收覆盖风险评审、报名资格、装备清单、分组、行前拦截、节点超时、事件处置和复盘。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/038/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 038」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
