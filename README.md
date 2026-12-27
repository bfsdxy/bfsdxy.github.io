# bfsdxy.github.io

赵博轩（bfsdxy）的个人作品集，托管于 GitHub Pages：<https://bfsdxy.github.io/>

这个仓库最早是 Week 5 的个人主页作业；Week 12 把它更新成了可用的作品集，替换了占位文字和示例项目，并加入两个真实项目的源码与在线演示链接。

## 页面内容

- **Maze Lab · 迷宫寻路可视化实验室**（个人项目）
  - 在线体验：<https://bfsdxy.github.io/maze-lab/>
  - 源代码：<https://github.com/bfsdxy/maze-lab>
- **初燃 · 家庭初期火灾提示原型**（团队项目：vibe coding group）
  - 团队公开演示（静音版，由队友 IX349 发布）：<https://ix349.github.io/NewBurn/>
  - 团队源代码：<https://github.com/Franxisfranxis/NewBurn>
  - 页面中「我的贡献」部分列出我在团队里负责的感知与模型工作。
- **奶娃的草原大冒险**（其他团队作品，Week 5 3D 游戏）
  - 在线试玩：<https://franxisfranxis.github.io/vibecoding_homework_game/>
  - 源代码：<https://github.com/Franxisfranxis/vibecoding_homework_game>
  - 我的贡献：连击与得分系统。

## 文件结构

```
index.html          页面内容（首页、项目、关于我、联系）
style.css           样式与响应式布局（920px / 600px 断点）
script.js           浅色 / 深色主题切换与年份
assets/
  maze-lab.png      Maze Lab 首页截图
  newburn.png       初燃团队公开演示截图
```

## 本地预览

直接用浏览器打开 `index.html`，或在仓库根目录运行：

```powershell
python -m http.server 8000
# 打开 http://localhost:8000/
```

## 维护

- 部署：仓库 `main` 分支根目录，GitHub Pages 自动发布。
- 更新项目时同步修改 `index.html` 中对应的链接与说明。
- 图片使用相对路径 `assets/...`。
