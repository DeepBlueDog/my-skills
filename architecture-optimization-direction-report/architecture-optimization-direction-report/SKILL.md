---
name: architecture-optimization-direction-report
description: 基于已生成的代码改动频次分析报告和统计数据，生成“改动频次=研发摩擦量化信号”的架构优化方向 Markdown 报告。适用于用户要求按 P0/P1/P2/P3 拆解优化方向、给出数据依据、落地方案、收益预估和关键成功指标时。
---

# 架构优化方向报告生成技能

## 适用场景

当用户提出以下需求时使用本技能：

- 基于《代码改动频次分析报告》生成《架构优化方向报告》。
- 将高频变更文件、模块分布、提交类型、耦合热点转化为架构优化方向。
- 按 P0/P1/P2/P3 优先级拆解优化方案。
- 输出可落地、收益可量化、优先级清晰的 Markdown 报告。
- 以“改动频次 = 研发摩擦量化信号”为核心原则进行分析。

## 默认输入文件

优先读取以下文件：

1. `Git代码改动频次架构分析报告_近6个月.md`
2. `代码改动频次分析报告.md`
3. `code_change_stats_latest.json`
4. `commit_log_6months_latest.txt`

推荐优先级：

- 如果存在 `code_change_stats_latest.json`，优先用它获取结构化数据。
- 如果结构化数据缺失，则从 Markdown 分析报告中提取关键数据。
- 如果用户指定报告文件，以用户指定文件为准。

## 默认输出文件

默认写入仓库根目录：

```text
架构优化方向报告.md
```

如果用户指定文件名，以用户指定文件名为准。

## 核心原则

报告必须明确：

```text
改动频次 = 研发摩擦量化信号
```

解释逻辑：

| 改动信号 | 架构含义 | 典型风险 |
|---|---|---|
| 单文件高频修改 | 职责过宽、上帝类、多人冲突热点 | 合并冲突、回归范围大、认知成本高 |
| 单模块占比过高 | 模块边界失衡、业务聚合过重 | 分布式单体、发布半径扩大 |
| 枚举/常量高频修改 | 业务规则硬编码、配置化不足 | 每次规则变更都要发版 |
| Remote API 高频修改 | 服务契约不稳定 | 上下游联动修改、联调成本高 |
| Mapper/SQL 高频修改 | 查询逻辑承载业务规则 | 性能风险、数据口径不一致 |
| 版本文件高频修改 | 发布流程自动化不足 | 噪音提交、分支冲突、发布成本高 |

## 报告结构

生成 Markdown 报告时必须包含以下章节：

1. 头部信息
2. 核心原则：改动频次 = 研发摩擦量化信号
3. P0：核心热点消除（本季度启动）
4. P1：配置治理（下季度启动）
5. P2：工程效率（持续推进）
6. P3：长期架构健康（1 年维度演进）
7. 优先级总览与实施建议
8. 关键成功指标
9. 风险与落地约束
10. 尾部标注

## 优先级定义

| 优先级 | 定义 | 启动节奏 | 典型优化项 |
|---|---|---|---|
| P0 | 核心热点消除，影响最大、最紧迫 | 本季度启动 | 上帝类拆分、大模块边界、订单/履约/申报热点治理 |
| P1 | 配置治理，消除配置类代码提交 | 下季度启动 | 申报规则配置化、履约状态配置化、通知规则配置化 |
| P2 | 工程效率，降低发布/分支/契约成本 | 持续推进 | 版本文件自动化、Feign 契约治理、SQL 查询治理 |
| P3 | 长期架构健康，1 年维度演进 | 中长期推进 | common-core 收敛、领域分层模板、Feature Flag |

## 每个优化子项格式

每个优化子项必须使用如下标题格式：

```text
P0-1：拆解履约上帝类 `KxtServicePerformServiceImpl`
```

每个子项必须包含：

### ① 数据依据

使用表格列出来自分析报告的具体数据，例如：

```markdown
| 数据项 | 当前值 |
|---|---:|
| `KxtServicePerformServiceImpl.java` 变更次数 | 530 次 |
| `perform` 业务域累计变更 | 2,286 次 |
| `KxtServicePerformController.java` 变更 | 154 次 |
```

### ② 当前问题

拆解核心痛点，必要时附当前结构伪代码：

```java
@Service
public class KxtServicePerformServiceImpl implements KxtServicePerformService {
    public PageResult queryPerformList(QueryDTO query) { }
    public void submitPerform(Long performId) { }
    public void auditPerform(AuditDTO dto) { }
    public void callback(CallbackDTO dto) { }
    public void exportPerform(ExportDTO dto) { }
}
```

### ③ 优化方向

给出具体架构/代码改造方案，附目录结构、Java 伪代码、SQL 或配置示例：

```text
perform/
├── application/
│   ├── PerformCommandService.java
│   ├── PerformQueryService.java
│   └── PerformExportService.java
├── domain/
│   └── state/PerformStateMachine.java
└── processor/
    └── PerformProcessor.java
```

### ④ 收益预估

必须量化，不允许只写“提升效率”“降低风险”。示例：

```markdown
| 收益项 | 当前值 | 6个月目标 | 1年目标 |
|---|---:|---:|---:|
| 主类变更次数 | 530 次/6个月 | ≤ 250 次/6个月 | ≤ 120 次/6个月 |
| 研发冲突减少 | 基线 530 次 | 减少 280 次/6个月 | 减少 410 次/6个月 |
```

## 推荐优化项模板

### P0：核心热点消除

#### P0-1：拆解履约上帝类

适用数据：

- `KxtServicePerformServiceImpl.java` 高频变更。
- `perform` 业务域高频。
- `PerformOperateEnum.java` / `PerformStateEnum.java` 高频。

推荐方案：

- 薄编排 Service。
- `PerformCommandService`。
- `PerformQueryService`。
- `PerformExportService`。
- `PerformCallbackService`。
- `PerformLedgerService`。
- `PerformStateMachine`。
- `PerformProcessor` 策略化。

#### P0-2：拆分高频大模块边界

适用数据：

- `kxt-modules-basic` 占比超过 40%。
- `kxt-modules-basic` 是第二名 2 倍以上。
- basic 内包含 declare、perform、property、channel、contract、assignment 等多业务域。

推荐方案：

- 先包边界治理，再 Maven 模块拆分。
- 先拆 `perform`、`declare`、`property`。
- 建立 owner 机制和模块依赖规则。

示例：

```xml
<modules>
    <module>kxt-modules-basic-core</module>
    <module>kxt-modules-declare</module>
    <module>kxt-modules-perform</module>
    <module>kxt-modules-property-biz</module>
</modules>
```

#### P0-3：治理订单退款与财务交易热点

适用数据：

- `kxt-modules-order` 高频。
- `newOrder` 高频。
- `KxtRefundOrderServiceImpl.java`、`KxtTradeServiceImpl.java`、`KxtBillServiceImpl.java`、`KxtInvoiceServiceImpl.java` 高频。

推荐方案：

```text
newOrder/
├── order/
├── refund/
├── trade/
├── bill/
├── invoice/
├── price/
└── shared/
```

### P1：配置治理

#### P1-1：申报规则配置化

适用数据：

- `declare` 是最高频业务域。
- `DeclareEnums.java` 高频。
- `CalculateService.java` 高频。
- 国家/税种/年度/品类规则频繁变化。

推荐 SQL：

```sql
CREATE TABLE declare_rule_config (
    id BIGINT PRIMARY KEY,
    country_code VARCHAR(32),
    declare_type VARCHAR(64),
    product_category VARCHAR(64),
    tax_year INT,
    rule_key VARCHAR(128),
    rule_value JSON,
    enabled TINYINT,
    effective_start DATE,
    effective_end DATE
);
```

#### P1-2：履约操作与状态流转配置化

适用数据：

- `PerformOperateEnum.java` 高频。
- `PerformStateEnum.java` 高频。
- 履约 Service 高频。

推荐 SQL：

```sql
CREATE TABLE perform_state_transition (
    id BIGINT PRIMARY KEY,
    service_type VARCHAR(64),
    current_state VARCHAR(64),
    action VARCHAR(64),
    next_state VARCHAR(64),
    permission_code VARCHAR(128),
    enabled TINYINT
);
```

#### P1-3：通知与消息配置治理

适用数据：

- `kxt-modules-msg` 高频。
- `KxtNoticeBusinessConfigServiceImpl.java` 高频。
- `KxtNoticeDeliveryConfigServiceImpl.java` 高频。

推荐 SQL：

```sql
CREATE TABLE notice_rule_config (
    id BIGINT PRIMARY KEY,
    business_scene VARCHAR(128),
    trigger_event VARCHAR(128),
    channel VARCHAR(32),
    receiver_rule JSON,
    template_code VARCHAR(128),
    enabled TINYINT
);
```

### P2：工程效率

#### P2-1：发布版本文件自动化

适用数据：

- `src/version.js` 高频，且属于发布流程信号。

推荐方案：

```bash
export APP_VERSION=${CI_COMMIT_TAG:-${CI_COMMIT_SHORT_SHA}}
export BUILD_TIME=$(date '+%Y-%m-%d %H:%M:%S')
npm run build -- --mode production
```

#### P2-2：Feign Remote API 契约治理

适用数据：

- `kxt-api-system` 高频。
- API 契约变更占比超过 15%。
- `RemoteBasicService.java`、`RemoteOrderService.java`、`RemoteUserService.java` 高频。

推荐目录：

```text
kxt-api-system/
├── api/perform/RemotePerformQueryService.java
├── api/perform/RemotePerformCommandService.java
├── api/declare/RemoteDeclareService.java
├── api/order/RemoteOrderQueryService.java
└── api/user/RemoteUserProfileService.java
```

#### P2-3：核心 Mapper/SQL 查询治理

适用数据：

- SQL/Mapper 变更频繁。
- `KxtServicePerformMapper.xml`、`KxtRefundOrderMapper.xml`、`KxtDeclareDataMapper.xml` 高频。

推荐目录：

```text
perform/infrastructure/query/
├── PerformPageQueryMapper.xml
├── PerformExportQueryMapper.xml
└── PerformReportQueryMapper.xml
```

### P3：长期架构健康

#### P3-1：收敛 common-core

适用数据：

- `kxt-common-core` 高频。
- `PerformFormRefactFieldVO.java` 高频。
- `PropertyTrademarkEnum.java`、`JobTagEnum.java` 高频。

准入规则：

```text
允许进入 common-core：
- 技术工具类
- 通用异常/返回结构
- 无业务语义的基础类型

禁止进入 common-core：
- 具体业务 VO/DTO
- 业务枚举
- 业务常量
- 某领域专属配置
```

#### P3-2：建立领域分层模板

适用数据：

- 业务逻辑变更占比高。
- 高频文件以 `ServiceImpl`、`Processor`、`Mapper.xml` 为主。

推荐结构：

```text
<domain>/
├── controller/
├── application/
├── domain/
├── infrastructure/
└── api/
```

#### P3-3：Feature Flag 灰度体系

适用数据：

- 月均提交高。
- 峰值月份提交高。
- 核心业务规则高频变化。

推荐 SQL：

```sql
CREATE TABLE feature_flag (
    id BIGINT PRIMARY KEY,
    flag_key VARCHAR(128),
    enabled TINYINT,
    scope_type VARCHAR(64),
    scope_value VARCHAR(256),
    rollout_percent INT,
    start_time DATETIME,
    end_time DATETIME
);
```

## 关键成功指标生成规则

必须输出 KPI 表格，包含：

| 指标 | 当前值 | 6个月目标 | 1年目标 |
|---|---:|---:|---:|

目标值建议按以下规则生成：

- P0 单文件热点：6 个月降低 40%~55%，1 年降低 70%~80%。
- 大模块占比：6 个月降低到 45% 左右，1 年降低到 35% 左右。
- API 变更占比：6 个月降低到 16% 左右，1 年降低到 12% 左右。
- 高频枚举：6 个月降低 50%，1 年降低 75% 以上。
- 版本文件：6 个月降到低频，1 年目标 0 次。
- SQL/Mapper：6 个月降低 20%，1 年降低 40%。

## 风险与落地约束

报告必须包含风险与应对表：

| 风险 | 说明 | 应对方式 |
|---|---|---|
| 大重构影响业务交付 | P0 热点均位于核心链路，不能一次性大拆 | 采用旁路拆分、薄封装、逐步迁移 |
| 配置化过度设计 | 规则配置过早泛化会引入复杂度 | 先覆盖最高频国家/税种/状态，再扩展 |
| API 拆分导致调用方迁移成本 | Remote Service 拆包会影响上下游 | 保留 v1 兼容接口，新增 v2，设置迁移窗口 |
| common-core 迁移破坏依赖 | 公共对象被多模块引用 | 先冻结新增，再迁移高频业务对象 |
| Feature Flag 滥用 | 长期开关会形成隐性复杂度 | 设置 owner、过期时间、清理机制 |

## 写入文件

当用户要求生成报告文件时，写入：

```text
架构优化方向报告.md
```

如果文件已存在且用户明确要求重新生成，可以直接覆盖；如果用户没有明确要求覆盖，先询问。

完成后简要回复：

```text
已生成 Markdown 报告文件：架构优化方向报告.md
```

## 注意事项

- 不要输出空泛架构理论，所有优化项都必须有数据依据。
- 不要把 `src/version.js` 解读为业务热点，应解读为发布流程摩擦。
- 收益预估必须量化。
- 优先级必须和数据严重程度一致。
- 伪代码/目录结构必须使用 Markdown 代码块。
- 术语需与改动频次分析报告保持一致：上帝类、研发摩擦、耦合、配置膨胀、Feature Flag、Remote API、common-core。
