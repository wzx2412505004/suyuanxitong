# 自贸港跨境商品溯源系统（区块链教学演示）

一个基于 Node.js + 原生 PoW 区块链 + Vue 3 的跨境商品溯源演示系统，包含三个端到端模块：自研区块链节点、业务后端、Web 前端。演示数据为「澳洲进口成人奶粉」从海外出厂到自贸港海关放行的全流程溯源。

## 项目结构

```
.
├── blockchaindemo/   # 区块链节点端（PoW、P2P、签名验签、账本存储）
├── backend/          # 业务后端（Express，提供溯源/节点/商品/单证接口）
├── frontend/         # Web 前端（Vue 3 + Vite + Element Plus）
├── .gitignore
└── README.md
```

## 环境要求

- Node.js（建议 18+）
- npm

## 启动步骤

按顺序分别在不同终端执行。

**1. 启动三个区块链节点**（在 `blockchaindemo` 目录）

```bash
cd blockchaindemo
npm install
# 终端 A：供应商节点
npm run node:gongyingshang
# 终端 B：物流节点
npm run node:wuliu
# 终端 C：海关节点
npm run node:haiguan
```

三节点 P2P 端口为 2727 / 2728 / 2729，HTTP API 端口为 3001 / 3002 / 3003。账本数据保存在 `blockchaindemo/data/`。

**2. 启动业务后端**（在 `backend` 目录）

```bash
cd backend
npm install
npm start
```

后端默认端口 4000（可用环境变量 `PORT` 覆盖）。

**3. 启动 Web 前端**（在 `frontend` 目录）

```bash
cd frontend
npm install
npm run dev
```

浏览器打开终端输出的地址（默认 `http://localhost:5173`）。

## 演示数据

仓库自带三节点的演示账本与三角色密钥（供应商 / 物流 / 海关），溯源码为 `FTP-2026-0001`，包含 7 个流转环节：

1. 出厂备案
2. 海外离港发货
3. 国际海运运输
4. 自贸港保税入库
5. 保税仓温控巡检
6. 报关单证核验
7. 自贸港海关查验放行

启动三节点后，即可在前端「溯源查询」页输入 `FTP-2026-0001` 查看完整轨迹，或在「节点监控」页查看各节点账本状态与同步情况。

## 主要接口

后端基址：`http://localhost:4000`

| 路径 | 说明 |
| --- | --- |
| `/api/jiedian/*` | 节点状态、区块查询、同步 |
| `/api/shangpin/*` | 商品建档与查询 |
| `/api/suyuan/*` | 溯源事件上链与轨迹查询 |
| `/api/danzheng/*` | 单证上传与核验 |

## 说明

`blockchaindemo/keys/` 中的密钥与各节点账本仅用于教学演示，请勿用于生产环境。
