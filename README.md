# Build Light — Chinese Character Lab

**一句话**：手机端汉字字根互动课原型——从图画、篆书看到“水”怎么来，再拼字、组词、造句。
Mobile-first interactive prototype for learning Chinese characters through visual construction and guided practice.

<img src="docs/lesson-mobile.png" alt="第 1 步：水从图画到篆书再到今天的写法" width="300">

**在线体验 / Live preview**：https://crystal-102510.github.io/build-light/ （建议用手机打开 / best on a phone）

**本地运行 / Run locally**：仓库就是已构建好的静态站点，资源路径以 `/build-light/` 开头，所以要在上一级目录起静态服务器。

```bash
mkdir build-light-site && cd build-light-site
git clone https://github.com/Crystal-102510/build-light.git
python3 -m http.server 8000
# 打开 http://localhost:8000/build-light/
```

Live preview: https://crystal-102510.github.io/build-light/

## Current lesson

The current lesson is a complete eight-step learning loop for the water root: picture → seal script → `水` → `氵` → five related characters → useful word chunks → sentence meaning → sentence building → completion review. It includes retry hints, progress, practice scoring, restart, and mobile/desktop responsive layouts.

Lesson content lives in `assets/glyph-root-data.js`, separately from the renderer, so later roots can reuse the same course structure.

This repository contains the deployable static build used by GitHub Pages.
