---
slug: postgresql-learning-roadmap
lang: zh-cn
title: "2026 年怎么学 PostgreSQL：写给开发者的路线图"
description: "分阶段学 PostgreSQL 的路线图——从 SQL 基本功到索引、事务与查询计划，再到备份、复制与生产运维，每阶段附过关标准与书籍推荐。"
relatedBooks: ["postgresql", "spring-boot"]
---

2026 年，新项目默认选的数据库大多是 PostgreSQL——AI 编码工具也都默认你已经懂它。把 PostgreSQL 学扎实的应用开发者，排查问题更快、设计的表结构更好、后端面试也更从容。这条路线图写给应用开发者而非准 DBA，但结尾正好接上真实运维的门槛。

## 阶段一 — 超出教程水平的 SQL（2〜3 周）

多数开发者会基本 `SELECT` 就停了。补上这一段：

- 各类连接（JOIN）——以及*什么场景*该用哪一种。
- 聚合与 `GROUP BY`、窗口函数（`OVER`、`PARTITION BY`）、CTE。
- `INSERT ... ON CONFLICT`、`RETURNING` 等能简化应用代码的 Postgres 特色语法。
- 数据类型：`NUMERIC` 与 `FLOAT`、`TIMESTAMPTZ` 与 `TIMESTAMP`、`JSONB`、数组。

过关标准：给定表结构和业务问题，你能直接写出查询，不用猜。

## 阶段二 — 设计：模式、约束与完整性（2〜3 周）

- 默认规范化，反规范化是经过权衡的决定。
- 约束即文档：`FOREIGN KEY`、`CHECK`、`UNIQUE`、`NOT NULL`——让数据库强制执行应用层会忘记的规则。
- 索引：B-tree 基础、复合索引与列顺序、部分索引与覆盖索引，以及为什么 `EXPLAIN ANALYZE` 是唯一算数的意见。

## 阶段三 — 事务与并发（2〜3 周）

这一阶段区分「会*用* PostgreSQL」和「*懂* PostgreSQL」：

- ACID 与隔离级别——`READ COMMITTED` 到底允许什么，什么时候值得上 `SERIALIZABLE`。
- 锁：行锁、死锁、`SELECT ... FOR UPDATE`。
- 从数据库视角看 N+1 问题与连接池。

[PostgreSQL 开发者实战](/zh-cn/books/postgresql/)正是按这个顺序覆盖阶段一〜三，最后以两个完整项目收尾——是支撑真实应用的数据库，不是孤立练习题。

## 阶段四 — 运维素养（1〜2 周入门，持续积累）

你不需要成为 DBA，但要能和 DBA 对上话：

- 备份与恢复：`pg_dump`、`pg_basebackup`、时间点恢复的概念。
- 复制基础：流复制、主备架构、故障转移意味着什么。
- 监控入门：慢查询日志、`pg_stat_statements`、表膨胀。

## 和应用技术栈配合着学

孤立学的数据库会蒸发。无论后端用什么语言——Java、Python、Go、Ruby——都要亲手做一个真实项目：*你*来负责表结构、迁移和查询。走 JVM 路线的话，[Spring Boot 从入门到项目实践](/zh-cn/books/spring-boot/)是最自然的搭档：在 PostgreSQL 上教 Spring Data JPA，并把 ORM 的边界讲明——让你知道什么时候该下探到 SQL，而不是跟抽象较劲。

## 常见错误

- **只用图形客户端。** 学会 `psql`——它无处不在，每朵云的控制台里都有。
- **把索引当万能药。** 每个索引加速一些读，同时拖慢每一次写。
- **跳过 `EXPLAIN ANALYZE`。** 不测量就优化，全是玄学。

2026 年最快的入门方式：一本扎实的书、一个真实项目、一个从第一天就跑着的 PostgreSQL 实例。[从这里开始](/zh-cn/books/postgresql/)。
