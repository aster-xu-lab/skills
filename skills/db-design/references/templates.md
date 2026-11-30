# 建表标准模板

以下为 MySQL 新表示例，主键及关联字段均用有符号 bigint；宿主使用 unsigned、UUID 或其他策略时同步调整关联类型。已有表使用增量 migration，不套用新表模板。默认不生成 DROP，不关闭外键检查。（来源：2026-10-26 资产治理评审；MySQL DDL 语义）

## 业务表模板

```sql
CREATE TABLE `{前缀}xxx` (
  `id`          bigint NOT NULL AUTO_INCREMENT COMMENT 'id',

  -- ===== 业务字段 =====


  -- ===== 通用字段 =====
  `deleted`     tinyint(1)  NOT NULL DEFAULT '0'                 COMMENT '是否删除（0-未删除、1-已删除）',
  `create_by`   bigint               DEFAULT NULL                COMMENT '创建人',
  `create_time` datetime    NOT NULL DEFAULT CURRENT_TIMESTAMP   COMMENT '创建时间',
  `update_by`   bigint               DEFAULT NULL                COMMENT '更新人',
  `update_time` datetime    NOT NULL DEFAULT CURRENT_TIMESTAMP
                                     ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',

  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='xxx表';
```

## 关系表模板

```sql
CREATE TABLE `{前缀}xxx_xxx_rel` (
  `id`          bigint NOT NULL AUTO_INCREMENT COMMENT 'id',

  -- ===== 关联字段 =====
  `xxx_id`      bigint NOT NULL COMMENT 'xxxID',
  `yyy_id`      bigint NOT NULL COMMENT 'yyyID',

  -- ===== 通用字段 =====
  `create_by`   bigint   DEFAULT NULL              COMMENT '创建人',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_by`   bigint   DEFAULT NULL                COMMENT '更新人',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',

  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_xxx_yyy` (`xxx_id`, `yyy_id`),
  KEY `idx_yyy_id` (`yyy_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='{前缀}xxx-yyy关系表';
```

> 删除策略按宿主业务确定；若需保留历史关系，重新设计唯一约束与有效期，不强制物理删除。联合索引不能自动覆盖按第二列单独查询，按真实访问路径决定额外索引。
