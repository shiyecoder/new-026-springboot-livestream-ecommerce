# 基于SpringBoot+Vue的直播电商选品与达人合作管理系统

**项目编号** `NEW-026`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-026，基于SpringBoot+Vue的直播电商选品与达人合作管理系统」。具体材料以回复为准。

## 项目简介

把商品库、达人库、合作洽谈、直播场次、销售归因、佣金结算放到一套系统里，选品按历史转化率排序，直播后自动归因销售额并计算佣金。

直播带货的选品靠招商在群里发样品表，达人报价、坑位费、佣金比例全靠私聊。一场直播下来卖了多少钱、哪个品退货高，财务对账要一周。

#### 适用角色

- **招商**　维护商品库、对接达人、发起合作。
- **达人/机构**　查看选品、报价、确认合作、查看结算。
- **运营**　直播场次排期、数据复盘。

#### 核心功能

**选品**

- **商品库**　供货价、佣金空间、库存、卖点。
- **达人视角**　按类目与佣金排序浏览。
- **寄样管理**　样品寄出与回收记录。

**合作与场次**

- **合作单**　坑位费、佣金、直播日期。
- **场次排期**　一场直播绑定多个商品。
- **专属链接**　每商品生成归因链接。

**归因与结算**

- **自动归因**　按链接/口令归因订单。
- **退货扣减**　退货金额从 GMV 中扣除。
- **佣金结算**　结算基数 × 佣金比例 - 坑位费已付部分。

#### 业务流程与规则

**核心业务流程**

达人浏览选品池，提交合作意向与报价。招商确认坑位费与佣金比例，生成合作单。直播前绑定商品与场次，生成专属链接/口令。直播结束按链接归因销售额，扣除退货后计算佣金。财务对账后打款，数据进入复盘看板。

**关键业务规则**

合作单确认后佣金比例不可修改，如需变更须重新发起。结算基数 = GMV - 退款额，退货率超过 30% 触发复盘。同一商品同一场次只能生成一条归因记录。坑位费在合作确认时收取，取消需按约定扣违约金。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **选品商品**　相关记录包括商品名、供货价、建议零售价、可给佣金比例、库存、卖点、可选、停用。
- **达人**　相关记录包括达人名、平台、带货类目、粉丝数、场均 GMV、联系人、普通、重点、战略。
- **合作单**　相关记录包括合作单号、达人、商品、坑位费、佣金比例、直播日期、洽谈、已确认、已直播、已结算、已取消。
- **直播场次**　相关记录包括达人、日期、开始、主题、观看人数。
- **销售归因**　相关记录包括场次、合作单、订单数、成交额、退款额、结算基数。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用选品商品、达人、合作单定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-026/10.jpg)

### 功能要点

- 选品

- 合作与场次

- 归因与结算

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-026」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
