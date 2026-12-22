# TankTrouble · 道具图鉴

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-2ea44f)](https://l-shy-p.github.io/TT-Items-Web/)
![Release](https://img.shields.io/badge/data-RELEASE--2026--11--19--01-ff8a3d)
![Lang](https://img.shields.io/badge/lang-%E4%B8%AD%E6%96%87%20%2F%20English-38bdf8)

一个 TankTrouble（坦克麻烦）**对局道具图鉴**：武器、升级箱、物品与子弹类型。

所有数值都来自**官方客户端源码与精灵图集**（`RELEASE-2026-11-19-01`），不是猜的。

> 🌐 **在线访问**：<https://l-shy-p.github.io/TT-Items-Web/>

---

## 里面有什么

| 分类 | 内容 |
|---|---|
| **武器**（8）| 基础炮 · 激光 · 双管炮 · 霰弹枪 · 制导导弹 · 地雷 · 加特林 · 破片炸弹 |
| **升级箱**（3）| 护盾 · 瞄准器（未启用）· 加速（未启用） |
| **物品**（3）| 金币 · 钻石 · 旗帜（仅枚举） |
| **子弹类型**（6）| 标准弹 · 激光束 · 霰弹丸 · 制导导弹 · 破片 · 加特林弹 |

> 「道具」只包括**武器箱**与**升级箱**；金币 / 钻石属于「物品」，两者分开列。

### 每条目都有

- **机制说明** —— 从源码考证的自然语言描述（讲清「它是怎么判定的」）
- **完整数值** —— 冷却、存活时间、散布、速度、半径、口径
- **版本历史** —— 有平衡性调整的道具（加特林），最新版在上、旧版在下可对比
- **子弹类型** —— 每个武器都能点进它打出的子弹，看具体弹体数据
- **中 / 英 双语** —— 页面内可切换

### 单位约定

长度单位用 **格**（游戏里的瓷砖）：**1 格 = 200 px = 10 米**。

---

## 数据来源（可考证）

| 数据 | 出处 |
|---|---|
| 武器 / 升级箱 / 物品 枚举与数值 | `constants.js` 的 `WEAPON_TYPES` / `COLLECTIBLE_TYPES` / `UPGRADE_TYPES` / 各武器常量 |
| 武器机制与判定 | `gatlinggunweapon.js` · `fragbombweapon.js` · `fragbomb.js` · `weapon.js` 等 |
| 箱子 / 道具贴图 | `atlases/game-*.json` + `game-*.avif` 精灵图集，按 `crate{theme}-{contentFrame}` 帧名裁剪 |
| 坦克贴图 | 同图集 |

**版本**：`RELEASE-2026-11-19-01`。与上一版 `RELEASE-2026-05-11-01` 的差异（加特林平衡性调整、新增破片炸弹、箱子 contentFrame 索引整体后移）也记录在页面里。

### 已确认「不存在」的条目

| 条目 | 说明 |
|---|---|
| **瞄准器** | 代码里有枚举（`CRATE_AIMER = 8`），但图集里没有对应箱子帧 ⟹ 当前不会掉落 |
| **加速** | 枚举 `CRATE_SPEED_BOOST = 9`，同样无箱子帧；且未找到运行时效果路径 |
| **旗帜** | `FLAG = 12`，为夺旗模式预留，回合模型里没有创建它 |

---

## 怎么读

页面是纯静态单文件（`index.html`），hash 路由：

- `#/` —— 首页图鉴
- `#/item/gatling` —— 道具详情
- `#/proj/shrapnel` —— 子弹类型详情

**本地打开**：直接双击 `index.html` 即可（无需服务器）。

---

## 目录结构

```
.
├── index.html          # 单文件站点（含全部模板、样式、脚本）
├── assets/
│   ├── items/          # 道具贴图（从官方图集裁出）
│   ├── tanks/          # 坦克贴图
│   └── game/           # 弹体 / 特效贴图
├── .nojekyll           # 关闭 Jekyll 处理（GitHub Pages）
└── README.md
```

---

## 声明

- 非官方爱好者资料站。TankTrouble 及相关美术资源版权归原作者所有。
- 本项目仅做**整理、考证与可视化**，不带任何破解 / 修改游戏的功能。
- 发现错误欢迎开 issue。
