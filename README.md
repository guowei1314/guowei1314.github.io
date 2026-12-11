# Wei Guo · 郭伟 — Academic Homepage

Wei Guo 的中英文学术主页，使用纯 HTML、CSS 和 JavaScript 构建，可直接部署至 GitHub Pages。

- Homepage: https://guowei1314.github.io/
- GitHub: https://github.com/guowei1314
- Current status: Ph.D. Student
- Current institution: Nanjing University of Science and Technology
- Previous institution: Southwest University
- Research interests: Multi-view learning and bioinformatics, including cancer subtyping and single-cell multi-omics integration

## 本地预览

在仓库根目录运行：

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

然后访问 http://127.0.0.1:8000/ 。

## 文件结构

- `index.html`：主页内容、学术服务及 SEO / Open Graph 信息；中英文内容分别使用 `lang="en"` 和 `lang="zh-CN"` 标记。
- `styles.css`：桌面端、移动端、打印以及深浅主题样式。
- `homepage.css`：研究主题优先的首页布局与响应式样式。
- `site.js`：一键中英文切换、主题记忆、论文筛选、图片预览和页脚年份。
- `assets/portrait-white.png`：主页头像。
- `assets/institutions/`：教育经历使用的学校标识。
- `projects/`：保留的独立项目页面及其资源，不随主页身份信息修改。

## 维护说明

主页采用顶部导航、左侧个人信息和右侧学术内容的布局，教育经历直接列在“学术背景”中，论文保留分区和影响因子标签。默认显示英文，可通过右上角按钮切换中文。更新身份信息时，应同步检查页面标题、SEO / Open Graph、个人简介、学术背景、页脚以及本 README。

仓库根目录是 GitHub Pages 发布目录；`.nojekyll` 使 GitHub Pages 直接发布静态文件，无需运行 Jekyll 或其他构建步骤。
