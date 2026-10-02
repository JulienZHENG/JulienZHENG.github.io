# JulienZHENG.github.io

Xiangyi Zheng (郑翔益) 的个人学术主页。风格参照 [tianxingchen.github.io](https://tianxingchen.github.io/)：单文件 HTML、Outfit 字体、渐进模糊吸顶导航、分区卡片式布局。

## 结构

- `index.html` — 全部内容（自包含，无构建步骤、无依赖）
- `assets/` —（可选）照片与图片素材，建议按参考站的目录约定组织：
  - `assets/photo.jpg` — 头像照片
  - `assets/institute/` — 学校 / 公司 logo
  - `assets/work/` — 论文缩略图（也可直接贴外链）
  - `assets/award/` — 获奖照片

## 填充内容

页面内所有需要填写的地方都标注了 `TODO`，全局搜索 `TODO` 逐项替换即可。主要模块：

| 模块 | 锚点 | 说明 |
| --- | --- | --- |
| About | `#about` | 姓名、身份、一句话介绍、联系方式、详细简介（可折叠） |
| News | `#news` | 时间倒序的动态列表 |
| Education | `#education` | 每条一个 `<li class="edu-item">` |
| Internships | `#experience` | 每段一个 `<li class="exp-item">` |
| Publications | `#publications` | 每篇一个 `<li class="pub-item">`，可按主题分组 |
| Honors | `#honors` | 默认行式列表；有获奖照片时可切换为卡片式（HTML 内有注释模板） |

## 部署到 GitHub Pages

1. 在 GitHub 上创建名为 `JulienZHENG.github.io` 的公开仓库（与本地目录同名）。
2. 推送：

   ```bash
   git remote add origin git@github.com:JulienZHENG/JulienZHENG.github.io.git
   git push -u origin main
   ```

3. 仓库 Settings → Pages → Source 选择 `main` 分支 / root（推送到同名仓库时通常已自动启用）。
4. 稍等片刻，访问 <https://julienzheng.github.io/>。

## 本地预览

```bash
cd JulienZHENG.github.io && python3 -m http.server 8000
# 打开 http://localhost:8000
```
