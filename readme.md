# ESLint 配置（eslint.config.js)

## 依赖
  - @eslint/js、 globals: 用于 JavaScript 的标准规则和全局变量的支持
  - typescript-eslint: Typescript 支持和类型检查，确保更强的约束类型
  - eslint-plugin-react-hook: 确保 React Hook 使用规范
  - eslint-plugin-react-refresh: 支持 React 快速刷新功能
  - eslint-plugin-prettier: 将 Prettier 集成到 ESLint 中, 提供代码格式化
  - eslint-plugin-simple-import-sort: 用于自动排序导入语句，提升可读性
  
  ## 规则配置
    - 配置了 React Hooks 和 React Refresh 的相关规则，以防止不正确的 Hook 使用。同事禁用 console 输出
    - 通用规则：
      - 启用 prettier , 确保代码格式化规则一致
      - 使用 simple-import-sort 自动排序语句，便于代码管理
      - no-console 规则统一在各端均使用

# Prettier 配置 (.prettierrc)

## 依赖：
  - pretter: 用于代码格式化，保证代码风格一致，提高可读性
  
## 配置：
  - 箭头函数参数： 不强制使用括号
  - 行尾: 统一使用 LF, 确保跨平台兼容性
  - 代码长度： 设定 140 字符, 提高代码可读性
  - 分号：不使用分号,简化代码
  - 单引号：使用单引号，统一风格
  
# Commit信息规范 配置 (commitlint.config.js)

## 依赖：
  - @commitlint/cli、@commitlint/config-conventional: 用于提交信息规范，保证提交历史清晰
  - commitizen、gz-git: 提供交互提交体验，使用emoji增强可读性
  
## 配置
  - 范围： 指定某个模块作为范围，确保提交信息更精准
  - 提交类型：配置了常用的提交类型
  - 提示定制：配置了交互提示，要求填写范围、简短描述

# Husky 配置（.husky/pre-commit)

## 依赖：
  - husky: 用于 Git hooks 管理
  - lint-staged: 集成 Husky, 自动检查和格式提交的代码文件，确保符合规范
  
## 配置：
  - pre-commit 钩子：在每次提交前自动运行pnpm lint