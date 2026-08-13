# Contributing Guide

## 开发环境搭建

```bash
# 克隆仓库
git clone https://github.com/your-username/ai-foundation-toolkit.git
cd ai-foundation-toolkit

# 安装依赖
bash scripts/setup_env.sh
source venv/bin/activate

# 验证安装
pytest tests/ -v
```

## 代码规范

- 遵循 PEP8 规范
- 使用 type hints
- 所有公共函数必须有 docstring
- 每个模块对应一个测试文件

## 提交规范

```
feat: 添加新功能
fix: 修复 bug
docs: 文档更新
refactor: 代码重构
test: 测试相关
chore: 构建/工具链
```

## 目录结构约定

```
src/
  模块名/
    __init__.py       # 导出公共 API
    核心文件.py       # 实现
    _内部模块.py      # 下划线开头表示内部使用
tests/
  test_模块名.py     # 对应测试
examples/
  功能演示.py         # 可运行的示例
docs/
  主题.md            # 技术文档
```

## Pull Request 流程

1. Fork 本仓库
2. 创建特性分支: `git checkout -b feat/your-feature`
3. 提交更改: `git commit -m "feat: add your feature"`
4. 推送分支: `git push origin feat/your-feature`
5. 创建 Pull Request

## 测试要求

- 新功能必须有对应测试
- 所有测试必须通过: `pytest tests/ --cov=src`
- 覆盖率不低于 80%
