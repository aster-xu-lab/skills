# 落盘与数据库执行

## 一、写入文件

### 目录约定

优先沿用项目已有 DDL/migration 约定。没有既有约定时，使用：

```
sql/
├── 20260101/
│   └── user_schema.sql
└── 20260215/
    └── order_schema.sql
```

- 目录名：`YYYYMMDD`（执行 `date +%Y%m%d` 获取）
- 文件名：`{业务模块}_schema.sql`，模块名使用小写英文
- 若项目使用 Flyway/Liquibase，则按 `V{version}__{description}.sql` 等既有规则命名
- 同名文件已存在时，必须询问是否覆盖

### 文件内容

```sql
-- ============================================================
-- 业务：{业务模块名}
-- 日期：{YYYY-MM-DD}
-- 包含：{表1}、{表2}
-- ============================================================

SET NAMES utf8mb4;
-- ----------------------------
-- 表名：t_order
-- 描述：订单表
-- ----------------------------
CREATE TABLE `t_order` (
  ...
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='订单表';
```

新表默认不含 `DROP TABLE`，也不关闭外键检查。既有模板含破坏性语句时仍需逐项评估，不能作为重建授权。MySQL 的多数 DDL 会隐式提交；不要用事务包装宣称可回滚。已有表生成增量 migration，并说明备份、前向修复或已验证的恢复方案。（来源：MySQL Reference Manual，Statements That Cause an Implicit Commit）

### 初始化数据

需求中出现“默认数据、初始配置、字典、枚举、预置”等情况时，追加初始化数据块；不确定时询问用户。

```sql
-- ============================================================
-- 初始化数据
-- ============================================================

BEGIN;

INSERT INTO `t_order_status` (`code`, `name`, `sort`, `create_by`, `create_time`) VALUES
(1, '待支付', 1, 0, NOW()),
(2, '已支付', 2, 0, NOW()),
(3, '已发货', 3, 0, NOW()),
(4, '已完成', 4, 0, NOW()),
(5, '已取消', 5, 0, NOW());

COMMIT;
```

初始化语句应可重复执行（`INSERT ... ON DUPLICATE KEY UPDATE` 或先查后插），除非项目明确要求一次性脚本。

### 写入步骤

1. 获取今日日期。
2. 推断文件名并告知用户。
3. 目录不存在则创建。
4. 目标文件已存在时询问是否覆盖。
5. 写入后输出文件路径、包含的表和初始化数据条数。

## 二、数据库执行

### 触发

用户已要求连接数据库执行时，核对具体授权；仅要求生成或落盘 SQL 时，不主动进入执行流程。需要确认执行时展示：

```
是否直接连接数据库执行？(y/n)
```

用户拒绝则结束。

### 查找数据库配置（按优先级，找到即停止）

1. 项目本地配置：`bootstrap.yml`、`application.yml/.yaml/.properties`、`{name}-portal.yml` 中的 `spring.datasource`。
2. 配置中心：Nacos / Apollo / Consul 等，读取 bootstrap 中的连接信息后拉取共享配置；变量引用要找到注释或环境变量中的实际值。
3. 环境变量文件：`.env`、`.env.local` 中的 `DB_HOST`、`DB_PORT`、`DB_NAME`、`DB_USER`、`DB_PASSWORD`。
4. 交互输入：以上都拿不到完整信息时，让用户输入。

多个候选配置时列出让用户选择，不自行猜测。

### 解析与确认

- JDBC URL 格式：`jdbc:mysql://{host}:{port}/{database}?...`
- 解析后脱敏展示，等待二次确认：

```
识别到数据库配置：
  Host：localhost
  Port：3306
  DB：app_db
  User：root
  Password：****

确认连接并执行？(y/n)
```

密码不得写入文件、日志或对话记录。

### 执行

```bash
mysql -h {host} -P {port} -u {user} -p{password} {database} < {sqlfile}
```

### 结果

- 成功：列出创建的表和初始化数据。
- 失败：输出错误内容，并给出可手动执行的脱敏命令。

生产环境、共享测试库或包含破坏性语句的脚本，默认不自动执行，只提供文件。
