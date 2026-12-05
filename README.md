# 信息学竞赛数字教材（原型）

面向中小学信息技术竞赛（CSP-J/S）的数字教材平台原型，技术栈与《Hello 算法》一致：**MkDocs 1.6 + Material for MkDocs 9.8**。

- 在线访问：https://caa-a.github.io/csp-textbook/
- 内容：6 个栏目、29 个 Markdown 页面、约 1.65 万汉字
- 结构：导学 / 第一章 C++ 起步 / 第二章 算法基础 / 第三章 数据结构 / 第四章 进阶 / 真题与训练 / 附录

## 本地运行

```bash
python -m pip install mkdocs==1.6.1 mkdocs-material==9.8.2
python -m mkdocs serve     # http://127.0.0.1:8000
```

## 构建

```bash
python -m mkdocs build --strict   # 产物在 site/
```

## 目录

```
mkdocs.yml      站点配置（导航、主题、扩展、插件）
docs/           全部内容（Markdown）与静态资源
site/           构建产物（纯静态，可直接部署）
_tools/         辅助脚本（自动截图、字数统计）
```

> 课程实验作品，素材仅用于教学演示。
