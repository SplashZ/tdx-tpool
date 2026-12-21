# tdx-tpool

面向 **通达信策略池 / 股票池（`T0002\tpool`）** 的工程与运维 Agent Skill（同时兼容 `npx skills add` 跨工具一键安装与 Antigravity 原生 `agy plugin install`）。

## 核心定位

覆盖本地通达信策略池故障恢复、XML 自动生成与画布对称排版，内置安全写入门禁：

- **安全退出与编码红线**：写入前强制核验 `TdxW.exe` 已退出防内存覆写，全程 GBK + CRLF 读写零乱码；
- **故障排查与恢复**：定位 `poolinfo.ini` 未刷盘、云同步干扰、策略池丢失或旧池复活问题并无损恢复；
- **XML 自动生成**：实时从 `PriGS.dat` 解析条件选股公式 `ntjindexno`、从 `blocknew.cfg` 核验自定义板块，自动分配 `config.ini` `NextId` 并完成网格布局；
- **无损对称排版**：仅正则替换 `<cell ... pos="...">` 坐标，校验节点与连线数量零损失。

---

## 目录结构

```text
tdx-tpool/
├── plugin.json                           # Antigravity 原生 Plugin 清单（支持 agy plugin install）
├── assets/
│   └── logo.svg                          # 插件图标
├── README.md                             # 仓库简介与一键安装指南
├── LICENSE                               # MIT 开源协议
└── skills/
    └── tdx-tpool/                        # 纯净标准 Skill 目录（原生兼容 npx skills add）
        ├── SKILL.md                      # Skill 主指令入口
        └── references/
            └── tpool_schema.md           # poolinfo.ini / XML / PriGS.dat / blocknew.cfg 参考手册
```

---

## 远程一键安装

### 方式 1：通用 Agent Skills CLI（推荐，支持 Antigravity / Claude Code / Cursor / Codex 等）

```bash
npx skills add SplashZ/tdx-tpool
```

### 方式 2：Antigravity 原生 Plugin CLI

```bash
agy plugin install https://github.com/SplashZ/tdx-tpool
```

### 方式 3：本地开发联接（Windows 免管理员权限）

```powershell
New-Item -ItemType Junction -Path "<your-project>\.agents\skills\tdx-tpool" -Target "<path-to-tdx-tpool>\skills\tdx-tpool"
```

或在项目的 `.agents/skills.json` 中登记：

```json
{
  "entries": [
    { "path": "<path-to-tdx-tpool>/skills" }
  ]
}
```

---

## 相关项目与许可

- 配套公式工程 Skill：[SplashZ/tdx-formula](https://github.com/SplashZ/tdx-formula)
- 配套程序交易评测 Skill：[SplashZ/tdx-evalexp](https://github.com/SplashZ/tdx-evalexp)
- 配套 A 股实战公式库与交互手册：[SplashZ/tdxquant](https://github.com/SplashZ/tdxquant)
- 本项目基于 [MIT License](./LICENSE) 开源。
