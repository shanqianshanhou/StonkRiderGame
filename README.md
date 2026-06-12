# StonkRider 🏍️📈

> Motocross meets Wall Street.

[![Status](https://img.shields.io/badge/status-in%20development-yellow)]()
[![Platform](https://img.shields.io/badge/platform-web-brightgreen)]()
[![License](https://img.shields.io/badge/license-MIT-blue)]()

<p align="center">
  <em>Reddit 网友做了一款叫 StonkRider 的浏览器小游戏，可以在各种股票的 K 线图上骑越野摩托车。</em>
</p>

## 📖 简介

**StonkRider** 是一款基于浏览器的休闲游戏，灵感来源于经典 2D 越野摩托车游戏 [XMoto](https://en.wikipedia.org/wiki/X-Moto)。它的独特之处在于：**将真实股票的 K 线图变成越野赛道** —— 股价的涨跌就是赛道上的起伏、落差和跳跃坡道。

输入任意股票代码（如 NVDA、TSLA、GME），股票走势图就会变成你的越野摩托车赛道。在牛市的坡道上腾空翻转，在熊市的悬崖前惊险刹车。"Your portfolio crashes. The bike accelerates."

## ✨ 功能特点

- 📊 **任意股票代码** — 输入任何股票或加密货币代码，即时生成赛道
- 🏍️ **物理驱动操控** — 基于真实物理引擎的越野摩托车操控手感
- 🔄 **Backflip 得分** — 在坡道上完成空翻动作获取额外分数
- 🏆 **排行榜** — 全球玩家分数排名，挑战最高纪录
- 📱 **移动端兼容** — 桌面浏览器和手机浏览器均可畅玩
- 🔗 **分享卡片** — 生成个人成绩卡片，一键分享到社交媒体
- ⚡ **即开即玩** — 无需下载、无需注册，打开浏览器直接玩

## 🎮 游戏玩法

### 快速开始

1. 打开 [stonkrider.games](https://stonkrider.games/)
2. 输入你想挑战的股票代码（如 `NVDA`、`TSLA`、`GME`、`BTC`）
3. 点击开始，骑上摩托车，在 K 线图上驰骋！

### 操控方式

| 操作 | 键盘 | 移动端 |
|------|------|--------|
| 加速 | `↑` / `W` | 右侧按钮 |
| 刹车 | `↓` / `S` | 左侧按钮 |
| 前倾 / 后仰 | `←` / `→` | 触屏倾斜 |

### 得分技巧

- 🟢 **平稳落地** — 保持车身平衡，避免翻车
- 🟢 **空翻特技** — 在坡道腾空时完成 backflip 获取额外分
- 🔴 **翻车 = 游戏结束** — 控制不好就会 crash！
- 🟡 **跑得越远分越高** — 在赛道上坚持越久、行驶距离越长，分数越高

## 🛠️ 本地开发

### 前置要求

- [Node.js](https://nodejs.org/) >= 18.0.0
- npm / pnpm / yarn

### 安装

```bash
# 克隆仓库
git clone <repository-url>
cd StonkRiderGame

# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

在浏览器中打开 `http://localhost:3000` 即可开始游戏。

### 构建

```bash
# 构建生产版本
npm run build

# 预览生产构建
npm run preview
```

### 代码规范

```bash
# 代码检查
npm run lint

# 自动修复
npm run lint:fix
```

## 📁 项目结构

```
StonkRiderGame/
├── src/
│   ├── components/       # UI 组件
│   │   ├── GameCanvas/   # 游戏画布
│   │   ├── TickerInput/  # 股票代码输入
│   │   ├── ScoreBoard/   # 分数显示
│   │   └── Leaderboard/  # 排行榜
│   ├── game/             # 游戏核心逻辑
│   │   ├── physics/      # 物理引擎
│   │   ├── bike/         # 摩托车模型 & 操控
│   │   ├── track/        # 赛道生成（股票 K 线图 → 地形）
│   │   └── scoring/      # 计分系统
│   ├── api/              # 股票数据 API 集成
│   ├── assets/           # 图片、音频资源
│   ├── styles/           # 全局样式
│   └── main.js           # 入口文件
├── public/               # 静态资源
├── tests/                # 测试
├── package.json
└── README.md
```

## 🧪 测试

```bash
# 运行测试
npm test

# 生成覆盖率报告
npm run test:coverage
```

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add amazing feature'`)
4. 推送分支 (`git push origin feature/amazing-feature`)
5. 提交 Pull Request

## 📄 许可证

本项目采用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

## 🙏 致谢

- 灵感来自经典开源游戏 [XMoto](https://en.wikipedia.org/wiki/X-Moto)
- 股票数据来自 [Stock Data API](https://www.alphavantage.co/)
- 感谢 Reddit r/SideProject 和 r/IndieGaming 社区的支持与反馈

---

> 💎🙌 *Diamond hands never fold.*
