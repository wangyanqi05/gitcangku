# 自贸港跨境商品区块链溯源与存证系统

三层结构：`blockchain`（三节点 P2P 联盟链） + `backend`（Express 业务 API） + `frontend`（Vite + Vue 3 + Element Plus 可视化）。

## 环境

Node.js 22 / npm 10（Windows、Linux、macOS 均可）。三个目录各自独立安装依赖。

## 启动顺序

### 1. 区块链三节点（三个终端，都在 `blockchain/` 下）

```bash
cd blockchain
npm install

# 终端 1：供应商（P2P 2727 / API 3001）
npm run node:gongyingshang

# 终端 2：物流（P2P 2728 / API 3002）
npm run node:wuliu

# 终端 3：海关（P2P 2729 / API 3003）
npm run node:haiguan
```

节点启动后通过 TCP 握手、广播最新块与整链同步保持一致，账本落盘到 `blockchain/data/chain-<P2P端口>.json`。

### 2. 业务后端（新终端，端口 4000）

```bash
cd backend
npm install
npm start
```

首次启动自动生成 3 个角色的 Ed25519 密钥对（`backend/keys/jueseMiyao.json`）并同步纯公钥白名单给链端（`blockchain/keys/gongyaoBaimingdan.json`）。这两个文件属于运行期产物，不入仓库。

### 3. 前端（新终端，端口 5173）

```bash
cd frontend
npm install
npm run dev
```

浏览器打开 <http://localhost:5173/>。Vite 已把 `/api` 代理到 `http://127.0.0.1:4000`：

- `/jiankong` 节点监控：节点卡片、整链校验、区块账本浏览
- `/luru` 流转录入：商品建档、单证上传存证、角色签名上链
- `/chaxun` 溯源查询：溯源时间轴、单证原件/篡改验真

生产构建：`cd frontend && npm run build`。

## 端到端自测

在三节点 + backend 都在运行时：

```bash
cd backend
npm run ceshi
```

共 9 项交互测试：巡检、建档、上传单证、三角色签名上链、业务拦截（404/403）、链端防伪造（403）、时间轴验签、单证原件/篡改验真。

## 关键约定

- 哈希：`sha256(index|previousHash|timestamp|JSON.stringify(data)|nonce)`，难度前缀 `000`。
- 链端 `/mineBlock` 对业务溯源事件强制 Ed25519 验签 + 公钥白名单 + 角色环节权限，无签名/伪造签名返回 403；整链校验兼容历史无签名旧块。因此业务上链必须经 backend `/api/suyuan/shijian` 自动签名，`npm run shuru` 的无签名录入会被拦截。
- 单证以 SHA-256 指纹入链，验真时比对原件哈希，篡改即不通过。
