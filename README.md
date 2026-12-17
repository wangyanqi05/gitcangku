# 区块链可视化项目（qukualianshixian/）

本仓库只放第一次课程作业：简易区块链 + P2P 网络 + Vue 可视化前端，代码在顶层目录 `qukualianshixian/` 下（内含 `blockchaindemo/`、`frontend/`）。

## 运行步骤

以下命令均从**仓库根目录**执行；如果已经 `cd qukualianshixian` 进去了，去掉路径前缀即可。

### 1. 启动后端（qukualianshixian/blockchaindemo）

```bash
cd qukualianshixian/blockchaindemo
npm install     # 第一次运行需要
node index.js
```

进入命令行界面后依次执行：

```
open 2727      # 开启本节点 P2P 监听端口
api 3001       # 启动 HTTP API，前端靠它取数据
mine 'hello'   # 挖一个测试区块
```

### 2. 启动前端（qukualianshixian/frontend）

```bash
cd qukualianshixian/frontend
npm install     # 第一次运行需要
npm run dev
```

浏览器打开 http://localhost:5173 即可看到区块链可视化页面。

### 3. 双节点演示（可选）

再开一个终端重复后端步骤，执行：

```
open 3636
api 3002
connect localhost 2727
```

回到网页点「刷新节点」，即可在两个节点之间切换查看并观察链同步。

## 技术栈

- 后端：Node.js（express / vorpal / cors），自定义 PoW 挖矿 + TCP P2P 广播同步
- 前端：Vue 3 + Vite（axios / dayjs），节点发现、区块链展示、自动刷新
