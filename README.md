# Git 作业仓库 · 两次课程作业

本仓库 `main` 分支下，**两次作业是两个平级的顶层文件夹**，互不嵌套、互不干扰：

| 作业 | 顶层目录 | 运行入口 |
| --- | --- | --- |
| 第一次：区块链可视化 | `qukualianshixian/`（内含 `blockchaindemo/`、`frontend/`） | `cd qukualianshixian`，再分别 `cd blockchaindemo` / `cd frontend`；也可从仓库根直接 `cd qukualianshixian/blockchaindemo` |
| 第二次：自贸港跨境商品溯源与存证系统 | `suyuanxitong/` | 先 `cd suyuanxitong`，再分别进入 `blockchain`、`backend`、`frontend` |

两个作业的目录链接：

- 第一次作业：<https://github.com/wangyanqi05/gitcangku/tree/main/qukualianshixian>
- 第二次作业：<https://github.com/wangyanqi05/gitcangku/tree/main/suyuanxitong>

第二次作业是 `suyuanxitong/` 下完整的三层项目（三节点 P2P 联盟链 + Express 业务 API + Vue 3 可视化），启动顺序、端口、端到端自测见 [suyuanxitong/README.md](suyuanxitong/README.md)；它的独立提交历史同时保留在 `suyuanxitong` 分支。

---

## 第一次作业：区块链可视化项目（qukualianshixian/）

简易区块链 + P2P 网络 + Vue 可视化前端。

### 运行步骤

以下命令均从**仓库根目录**执行；如果已经 `cd qukualianshixian` 进去了，去掉路径前缀即可。

#### 1. 启动后端（qukualianshixian/blockchaindemo）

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

#### 2. 启动前端（qukualianshixian/frontend）

```bash
cd qukualianshixian/frontend
npm install     # 第一次运行需要
npm run dev
```

浏览器打开 http://localhost:5173 即可看到区块链可视化页面。

#### 3. 双节点演示（可选）

再开一个终端重复后端步骤，执行：

```
open 3636
api 3002
connect localhost 2727
```

回到网页点「刷新节点」，即可在两个节点之间切换查看并观察链同步。

### 技术栈

- 后端：Node.js（express / vorpal / cors），自定义 PoW 挖矿 + TCP P2P 广播同步
- 前端：Vue 3 + Vite（axios / dayjs），节点发现、区块链展示、自动刷新
