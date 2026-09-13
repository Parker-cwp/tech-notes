---
title: "数仓分层架构解析：一文搞懂 ODS、DWD、DWS、ADS 与现代数仓落地"
description: "全面拆解数据仓库经典分层架构（ODS、DWD、DWS、ADS/DM），结合电商订单全流程案例，剖析各层定位、建模方法、维度退化，以及与 Doris/Cube 现代数据栈的协同实践。"
pubDate: 2026-09-13
tags: ["数据仓库", "ODS", "DWD", "DWS", "ADS", "数据建模", "OLAP"]
toc: "side"
mermaid: true
---

在刚接触大数据和数据分析时，经常会遇到一堆看起来很像、但又各不相同的缩写：**ODS、DWD、DWS、ADS、DIM、DM**。

很多工程师的第一反应往往是：
> “业务数据都在 MySQL 事务库里，要查数直接写 SQL 关联查，或者直接把数据全量 Dump 到一台分析库里查不行吗？为什么非要折腾这么复杂的分层结构？”

这篇文章从**为什么必须分层**开始，系统梳理每一层的定位、数据形态与转化逻辑，并通过一个完整的**电商交易流转案例**，带你彻底搞懂数据仓库的分层本质，最后探讨它们如何与我们之前聊过的 [Apache Doris](../apache-doris-intro/) 和 [Cube 语义层](../cube-semantic-layer-for-ai-analytics/) 组合成现代数据架构。

---

## 一、 为什么数据仓库一定要“分层”？

在没有分层规范的早期阶段，团队通常采用**“烟囱式”开发**：运营要一个报表，开发就写一段复杂的 SQL 从业务库拉取；财务要一个对账单，另一个开发又写一段逻辑从头算一遍。

这种做法很快就会引发灾难：
1. **业务库被拖垮**：分析查询（OLAP）往往涉及数月、数年的海量数据扫描与多表 JOIN，极易锁表或耗尽 CPU，影响前台业务。
2. **指标口径“打架”**：运营统计的“今日成交额”和财务统计的“今日 GMV”对不上，排查三天发现是因为两人对“待支付订单”和“退款订单”的过滤逻辑不一致。
3. **计算资源严重浪费**：几十个报表都在重复做“清洗脏数据、JOIN 用户信息”的基础工作，重复计算率高达 80%。
4. **追溯排错极难**：底层业务表改了一个字段名或枚举值，上百张依赖它的下游报表瞬间崩溃，根本不知道从哪修起。

**分层的本质是“软件工程中的解耦与高内聚”**：
* **解耦**：底层业务表结构变化时，只影响最底层的数据转换，上层应用感知不到；
* **复用（空间换时间）**：把高频、基础的清洗和汇总计算前置，算好一次供全公司共用；
* **口径统一**：全公司只有一套清洗规则和指标定义标准。

---

## 二、 经典四层架构全貌

业界（阿里系、Kimball 维度建模体系）最经典的数据仓库架构通常自底向上划分为四层，外加一层全局通用的维度层（DIM）：

```mermaid
flowchart TB
    subgraph DataSources[数据源 Source]
        DB[(业务数据库<br/>MySQL / PG)]
        Log[埋点日志 / SDK<br/>Kafka / Nginx]
        API[第三方接口 / 爬虫]
    end

    subgraph ODS[1. ODS 操作数据层]
        ods_raw[贴源原始数据<br/>1:1 镜像 / 保留历史快照]
    end

    subgraph DWD[2. DWD 明细数据层]
        dwd_fact[标准事实表<br/>清洗、脱敏、维度退化、规范字段]
    end

    subgraph DIM[DIM 维度层]
        dim_table[用户维 / 商品维 / 时间维 / 商家维]
    end

    subgraph DWS[3. DWS 轻度汇总层]
        dws_summary[主题宽表<br/>按天/周/月、用户/商品汇总]
    end

    subgraph ADS[4. ADS 应用数据层]
        ads_app[业务大屏 / 报表系统 / 算法画像 / API]
    end

    DataSources --> ODS
    ODS --> DWD
    DWD --> DWS
    DIM -.->|关联补充属性| DWD
    DIM -.->|维度聚合| DWS
    DWS --> ADS
    DWD -.->|少量实时明细穿透| ADS
```

---

## 三、 各分层详细拆解

### 1. ODS 层（Operational Data Store，操作数据层 / 贴源层）

* **定位**：数据仓库的最底层，业务系统的“直接复印件”与“底片留存”。
* **数据来源**：
  * 关系型数据库：通过 Canal / Debezium / Flink CDC 实时同步 MySQL 的 Binlog；
  * 日志文件：Flume / Logstash 收集的 Nginx 访问日志或 App 前端埋点打入 Kafka。
* **核心特征**：
  * **结构 1:1**：表结构和字段基本与源端业务表一致；
  * **不做深度清洗**：只做最基本的技术编码转换（如 UTF-8）、格式化（JSON 解析），保留最原始的脏数据，方便日后重演溯源；
  * **具备时间版本**：通常按天分区（Partition），分为全量快照（每日全量备份）和增量变更（每天发生变化的数据）。

---

### 2. DWD 层（Data Warehouse Detail，明细数据层）

* **定位**：经过清洗、标准化、建模后的**原子粒度事实表**。
* **做了什么**：
  * **数据清洗**：剔除测试数据、过滤脏数据、非法 IP、非法字符等；
  * **标准化规范**：将源系统各种混乱的字段统一（例如各个系统有的用 `sex` 存 1/2，有的存 M/F，统一规范为 `male` / `female`）；
  * **数据脱敏**：手机号、身份证号、银行卡在此层进行掩码或哈希加密；
  * **维度退化（Degenerate Dimension）**：为了避免下游每次统计都要 JOIN 多张表，会把常用的维度属性（如商品分类名称、省份名称）冗余到事实表中。
* **数据粒度**：依然是**最细粒度**（一笔订单一行记录、一次点击一条记录），尚未发生指标累加。

---

### 3. DIM 层（Dimension，公共维度层）

* **定位**：描述业务客观实体的环境上下文与特征属性（即“谁、在什么时间、在哪里、做了什么”中的“谁、何时、何地”）。
* **常见维度表**：
  * 时间维表（公历日期、星期、是否节假日、是否工作日、季度）；
  * 用户维表（用户 ID、注册时间、城市、年龄段、会员等级）；
  * 商品维表（商品 ID、SKU、SPU、品牌、一级分类、二级分类）。
* **难点概念：缓慢变化维（SCD）**：
  * 当用户的手机号变了、城市搬迁了，历史数据该怎么归属？通常采用“覆盖原值（SCD1）”或“拉链表（SCD2，记录每个版本的生效起止时间）”。

---

### 4. DWS 层（Data Warehouse Summary，汇总数据层 / 主题宽表层）

* **定位**：面向业务主题的高频统计指标**轻度汇总宽表**。
* **为什么需要 DWS**：
  * 到了这一层，开始做“空间换时间”的聚合运算。如果每次查询都要从 DWD 的上亿条明细里现算 `COUNT(DISTINCT user_id)`，系统很快会被拖垮。
  * DWS 预先把常用的维度和时间范围聚合好。
* **命名规范与模型**：
  * 通常遵循：`dws_业务域_统计主体_累积周期`
  * 示例：
    * `dws_trade_user_order_1d`（用户每日下单汇总表：包含用户当日下单数、当日消费总额、当日优惠金额）；
    * `dws_trade_goods_sales_7d`（商品近 7 天销售汇总表）。
* **使用人群**：数据分析师提数、BI 工具连接的主要层级。

---

### 5. ADS 层（Application Data Service，应用数据层 / 数据集市 DM）

* **定位**：直接服务于最终终端产品、大屏和高管决策的“高精指标库”。
* **特征**：
  * **高度聚合、量小速度快**：表里的数据通常只有几百到几万行，查询延迟要求在毫秒到亚秒级；
  * **专事专办**：为特定系统定制，比如“CEO 核心经营指标大屏”、“双十一实时 GMV 滚动看板”、“风控黑名单列表”。
* **承载引擎**：通常不在离线数仓（Hive）中直接查，而是同步到 **Apache Doris、ClickHouse、MySQL 或 Redis** 中，对外暴露高并发只读服务。

---

## 四、 贯穿案例：电商订单全生命周期流转

以用户在电商平台完成一笔支付为例，看同一笔数据在各层形态的演变：

```mermaid
sequenceDiagram
    autonumber
    actor User as 用户
    participant MySQL as 业务系统 (MySQL)
    participant ODS as ODS 贴源层
    participant DWD as DWD 明细层
    participant DWS as DWS 汇总层
    participant ADS as ADS 应用层

    User->>MySQL: 提交并支付订单 1001
    MySQL->>ODS: Flink CDC 监听 binlog 镜像写入
    Note over ODS: ods_trade_order_inc<br/>保留原始字段，包括测试数据
    ODS->>DWD: ETL 清洗 + 补齐商品/收货信息
    Note over DWD: dwd_trade_order_pay_di<br/>一笔支付一条明细，过滤脏数据
    DWD->>DWS: 每日定时任务按用户聚合
    Note over DWS: dws_trade_user_summary_1d<br/>统计该用户今日总支付额、总笔数
    DWS->>ADS: 提炼经营看板指标
    Note over ADS: ads_daily_gmv_report<br/>全国今日成交总额、客单价走势
```

### 数据在每一层的字段形态变化：

| 分层 | 表名示例 | 存储的数据长什么样？ |
| :--- | :--- | :--- |
| **ODS** | `ods_orders_inc` | `{order_id: 1001, uid: 88, amt: 299.00, st: 2, ctime: 1726210800, is_test: 1}` （原始字段缩写、含测试标、时间戳） |
| **DWD** | `dwd_trade_order_pay_di` | `{order_id: 1001, user_id: 88, pay_amount: 299.00, status_name: '已支付', create_date: '2026-09-13', province_name: '广东省'}` （过滤测试数据、状态翻译、冗余省份） |
| **DWS** | `dws_trade_user_order_1d` | `{user_id: 88, stat_date: '2026-09-13', order_count: 3, total_pay_amount: 897.00, first_pay_time: '10:00:00'}` （按用户当日聚合） |
| **ADS** | `ads_gmv_daily_dashboard` | `{stat_date: '2026-09-13', total_gmv: 12500000.00, paying_users: 45000, avg_order_value: 277.7}` （全站大盘单一数值，供看板毫秒展示） |

---

## 五、 现代演进：结合 Doris 与 Cube 语义层

传统的数仓体系往往完全基于 Hadoop / Hive / Spark，批量跑批非常慢（T+1 隔天才能看数据）。

在现代实时数据技术栈中：

```mermaid
flowchart LR
    ODS[Kafka / ODS] -->|实时流计算 Flink| DWD[实时明细 DWD]
    DWD -->|Flink 窗口聚合 或 Doris 聚合键模型| DWS[Doris: DWS 宽表]
    DWS -->|指标定义与权限控制| Cube[Cube 语义层]
    Cube -->|NL2SQL / REST / SQL| Agent[AI Agent 问答 / BI 报表 / ADS]
```

1. **Doris 承担的角色**：
   * **高性能统一计算引擎**：DWD、DWS 和 ADS 可以直接存放在 **Apache Doris** 内部。借助 Doris 的 Duplicate 模型存 DWD 明细、Aggregate 模型存 DWS 汇总，一套引擎同时满足“明细钻取”与“聚合秒查”。
2. **Cube 语义层承担的角色**：
   * **指标口径防火墙**：在 DWS 汇聚宽表之上，由 Cube 统一声明度量（Measures）和维度（Dimensions）。这样不管是 AI Agent 自动查数，还是数据分析师看 Tableau，调用的底层逻辑永远严格一致。

---

## 六、 核心总结与避坑法则

1. **一句话记忆法则**：
   * **ODS**：原汁原味，留底备份；
   * **DWD**：干净明细，规范好用；
   * **DWS**：提前聚合，空间换时间；
   * **ADS**：专供前端，毫秒响应。
2. **中小团队最大的误区：为分层而分层**：
   * 如果团队只有几个业务表、几个分析师，**千万不要盲目拆满四层**；
   * 实用主义做法是：先做 **ODS -> DWD（明细宽表）**，然后直接由 Doris / ClickHouse 凭借算力硬扛报表查询；当计算压力明显上升、或者出现指标歧义时，再规范抽象出 **DWS**。
