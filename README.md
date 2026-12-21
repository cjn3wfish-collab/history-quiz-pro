# 史纲学习站 · History Quiz Pro

**把章节练习、模拟考试和错题回看放在同一套界面里。**

[打开在线演示 ↗](https://cjn3wfish-collab.github.io/history-quiz-pro/)

## 三种学习方式

- **章节练习**：按章节筛题，作答后查看结果。
- **模拟考试**：把练习切换成一套模拟测验。
- **错题本**：集中回看练习中的错题。

题库从 [`src/data/history.json`](src/data/history.json) 读取；学习模式的入口在 [`src/App.jsx`](src/App.jsx)。

## 本地运行

技术栈：React + Vite。建议使用 Node.js 22 和 npm。

```bash
git clone https://github.com/cjn3wfish-collab/history-quiz-pro.git
cd history-quiz-pro
npm ci
npm run dev
```

默认从 [localhost:5173](http://localhost:5173) 打开；以终端提示为准。
