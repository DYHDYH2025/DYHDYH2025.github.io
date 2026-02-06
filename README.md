# 个人学术主页

这是 Yihe DING 的个人学术主页，托管在 GitHub Pages 上。网站展示了个人简介、研究成果、论文发表和项目作品集。

## 🌐 访问地址

网站地址：https://dyhdyh2025.github.io

## 📁 项目结构

```
.
├── index.html              # 主页（个人简介、研究、项目、论文）
├── README.md               # 项目说明文档
├── assets/                 # 静态资源目录
│   ├── css/                # 样式文件
│   │   ├── main.css        # 主样式表
│   │   └── academicons.css # 学术图标样式
│   ├── js/                 # JavaScript 文件
│   │   ├── load-components.js # 组件加载脚本
│   │   ├── main.min.js     # 主脚本
│   │   ├── plotly.min.js   # Plotly 数据可视化库
│   │   ├── polyfill.min.js # Polyfill 库
│   │   └── tex-mml-chtml.js # MathJax 数学公式渲染
│   └── images/             # 图片资源
│       ├── headphoto.png   # 个人头像
│       └── ...             # 其他图片资源
└── .github/
    └── workflows/
        └── deploy.yml      # GitHub Actions 部署配置
```

## 🔄 自动部署

项目使用 GitHub Actions 实现自动部署：

- 当代码推送到 `main` 或 `master` 分支时，自动触发部署
- 部署过程会创建 `.nojekyll` 文件，确保 GitHub Pages 正确处理静态文件
- 部署完成后，网站会自动更新

## 📄 许可证

本项目为个人主页，保留所有权利。

## 📧 联系方式

如有问题或建议，欢迎通过以下方式联系：

- GitHub Issues: [提交问题](https://github.com/DYHDYH2025/dyhdyh2025.github.io/issues)
- 个人主页: https://dyhdyh2025.github.io
- 邮箱: yihe.ding.hse[at]dartmouth[dot]edu

---

*最后更新：2026年2月7日*
