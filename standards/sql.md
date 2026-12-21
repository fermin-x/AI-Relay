# SQL / MySQL

- SQL / MySQL　遵循项目数据库方言与版本，MySQL 参考阿里巴巴《Java 开发手册》中的 MySQL 数据库规约。使用参数化查询，核对索引、事务边界和迁移回滚方案。沿用 SQLFluff 配置。

根据实际数据库确认命名、字段类型、空值与分页顺序。关注批量操作的锁范围和执行计划。仅发现 SQL 文件不能确定数据库类型，审查脚本也不授权实际执行迁移。

[阿里巴巴《Java 开发手册》](https://github.com/alibaba/p3c/blob/master/Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%28%E9%BB%84%E5%B1%B1%E7%89%88%29.pdf) · [SQLFluff](https://www.sqlfluff.com/)
