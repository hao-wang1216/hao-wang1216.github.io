# Hao Wang 的个人主页

使用 Astro 构建。页面内容在 `src/data.js` 中维护。

## 目录

| 位置 | 用途 |
| --- | --- |
| `src/data.js` | 个人信息、教育经历、论文等内容 |
| `src/site.config.js` | 域名、SEO、主题设置 |
| `src/pages/` | 首页、404、robots 和 sitemap 的源码 |
| `src/components/` | 页面组件 |
| `src/layouts/`、`src/styles/` | 页面布局和样式 |
| `src/assets/` | Astro 处理的头像、校徽、论文缩略图 |
| `public/` | 原样复制到构建结果的静态文件 |
| `src/assets/projects/cpgnet-demo.gif` | CPGNet 循环演示动图 |
| 根目录 `index.html`、`404.html`、`assets/` 等 | 已提交的静态发布文件，保留以兼容现有发布方式 |
| `dist/` | `npm run build` 生成的完整网站，已被 Git 忽略 |
| `.astro/`、`node_modules/` | 自动生成的缓存和本地依赖，已被 Git 忽略 |

## 本地使用

```sh
npm ci
npm run dev
npm run build
npm run preview
npm run lint
```

`npm run build` 只更新 `dist/`，不会自动更新根目录的静态发布文件。
若部署配置使用仓库根目录，发布前需将 `dist/` 的内容同步到根目录；
若部署配置直接使用构建产物，则发布 `dist/` 即可。
修改页面请编辑 `src/`，不要直接编辑生成的 HTML 或带哈希的资源。
本地缓存和依赖可重新生成，无需提交 Git。
