# 编码规范库

在「新建任务」或「编辑记录」的「编码约束」中选择规范。每份技术栈说明的首条规则会随任务保存，其余内容供审查时查阅。仅对涉及的模块执行检查。

[通用约束](common.md) · [安全规范](security.md) · [编码任务模板](../templates/编码.md)

| 类别 | 技术栈 | 任务约束 |
| --- | --- | --- |
| 后端与系统 | [Java](java.md) | 遵循阿里巴巴《Java 开发手册》（黄山版）适用的强制项。类名用 UpperCamelCase，方法和变量用 lowerCamelCase，常量用大写字母加下划线。沿用 P3C、Checkstyle 配置。 |
| 后端与系统 | [Python](python.md) | 参考 PEP 8，函数和变量用 snake_case，捕获具体异常，用上下文管理器释放资源。沿用 Ruff、Black 和项目测试配置。 |
| 后端与系统 | [Go](go.md) | 参考 Effective Go，显式处理错误，明确 goroutine 的退出条件和资源归属。按项目配置使用 gofmt、golangci-lint 和 go test。 |
| 后端与系统 | [C#](csharp.md) | 参考微软 .NET 编码约定，遵循 .editorconfig，检查可空引用、异步等待和资源释放。沿用 Roslyn 分析器与 dotnet format。 |
| 后端与系统 | [C++](cpp.md) | 参考 C++ Core Guidelines，用 RAII 管理资源，明确所有权和对象生命周期。沿用 clang-tidy 和 clang-format 配置。 |
| 后端与系统 | [PHP](php.md) | 参考 PHP-FIG PSR-12，统一命名空间、导入、缩进与控制结构格式。沿用 PHP_CodeSniffer 和项目测试配置。 |
| 后端与系统 | [Rust](rust.md) | 参考 Rust Style Guide，核对所有权和借用，使用 Result 传递可恢复错误。按项目工具链运行 rustfmt、Clippy 和相关测试。 |
| 前端 | [JavaScript](javascript.md) | 参考阿里巴巴前端规约，仓库采用 Airbnb 时沿用该约定。优先使用 const，处理 Promise 失败路径，按 ESLint 配置检查。 |
| 前端 | [TypeScript](typescript.md) | 参考阿里巴巴前端规约和 typescript-eslint 推荐规则，明确公共类型，避免无依据的 any 与类型断言。沿用 tsconfig、ESLint 和 tsc 检查。 |
| 前端 | [HTML / CSS](htmlcss.md) | 参考阿里巴巴前端规约，使用语义化结构，提供表单标签和可见焦点，检查窄屏布局。沿用 Stylelint、Prettier 配置。 |
| 前端 | [Vue](vue.md) | 按项目 Vue 版本和组件约定开发，参考适用的 Vue 风格指南。明确 props 与事件，避免直接修改传入属性。按 eslint-plugin-vue 配置检查。 |
| 前端 | [React](react.md) | 参考阿里巴巴 React 编码规约，保持渲染纯净，遵循 Hooks 调用规则，核对依赖和副作用清理。沿用项目 ESLint 配置。 |
| 数据库 | [SQL / MySQL](sql.md) | 遵循项目数据库方言与版本，MySQL 参考阿里巴巴《Java 开发手册》中的 MySQL 数据库规约。使用参数化查询，核对索引、事务边界和迁移回滚方案。沿用 SQLFluff 配置。 |
