---
name: tdx-tpool
description: >-
  Tongdaxin (通达信) stock pool / strategy pool (策略池/股票池, T0002\tpool) engineering,
  troubleshooting, XML generation, and visual layout alignment skill. Use whenever the user
  asks to diagnose missing/reappearing stock pools, recover poolinfo.ini, generate or modify
  strategy pool XML files, resolve formula ntjindexno from PriGS.dat or custom blocks from
  blocknew.cfg, or align/beautify stock pool canvas layouts.
---

# 通达信策略池（`tpool`）工程与运维 Skill

面向本地通达信目录（默认 `C:\new_tdx\T0002\`，操作前先通过进程路径或目录检查确认实际安装路径），覆盖 **故障恢复、XML 自动生成、画布对称排版** 三类任务。

---

## 核心安全铁律（严禁违背）

1. **写入前必须确认通达信已完全退出（防覆盖 & 防盘中强杀）**
   - 通达信在内存中缓存 `poolinfo.ini`、`PriGS.dat` 参数与画布坐标，**正常退出时会直接覆写磁盘文件**，且运行中不会热加载外部修改。
   - `blocknew\blocknew.cfg` 与 `*.blk` 保守起见同等对待（未实证退出覆写，但运行中写入同样有被覆盖的风险）。
   - 修改 `tpool\poolinfo.ini`、`tpool\config.ini`、任何 `tpool\*.xml`、`blocknew\*` 或直接修补 `PriGS.dat` 参数槽位前，先备份原文件，再执行：
     ```powershell
     Get-Process | Where-Object { $_.ProcessName -match "TdxW|tdxcef" }
     ```
   - 若进程仍在运行：**严禁强杀进程**（避免丢失用户未保存的画线或设置），必须先提示用户手动正常退出通达信，待用户确认并再次检查无进程后再写入。
2. **强制 GBK（ANSI）编码 + CRLF（`\r\n`）换行**
   - `poolinfo.ini` 与 `*.xml` 必须以 GBK 字节读写（Python 用 `.encode("gbk")` / PowerShell 用 `[System.Text.Encoding]::GetEncoding("GBK")`），XML 头部保持 `<?xml version="1.0" encoding="GB2312"?>`，`poolinfo.ini` 末尾保留 `\r\n\r\n`。
   - 严禁以 UTF-8 写入，否则中文池名与自定义板块名乱码、无法匹配 `.xml`。
3. **禁止猜测 `ntjindexno` 与板块简称**
   - 所有条件选股节点的 `ntjindexno` 必须从 `T0002\PriGS.dat` 按 14B 定长简称槽精确解析（硬件上限 **13 字符**，`≥14` 字符会被通达信静默截断）；自定义板块的 `customblockname` / `blockfile` 必须从 `T0002\blocknew\blocknew.cfg` 核验。
   - 若引用尚未导入通达信的新 `.tdx` 公式，必须先提示用户在通达信导入后再生成 XML（注意在 `Ctrl + F` 删除或就地改名公式会使既有策略池 XML 发生 `ntjindexno / accode` 错位断链，删改公式或建新池后应顺手运行跨池断链巡检）。
4. **无损编辑与强校验**
   - 仅调整排版时，只对 GBK 原文用正则替换 `<cell id="..." ... pos="...">` 中的 `pos` 值，严禁用 XML 序列化器重写整个文件；写入前必须断言校验：cell ID 集合完全一致、`<stk>` 数量一致、`<flow>` 数量一致、XML 可正常解析。
   - 若需应用户要求直接批量修正 `PriGS.dat` 中的公式运行参数，必须调用内置进程退出检查与备份的原地修补函数，严禁增删字节或改动源码区，仅原地替换目标周期槽位（及按需同步 `default`）的 `4B float32` 并通过全文件逐字节 diff 断言（见 [tpool_schema.md](./references/tpool_schema.md)）。

---

## 工作流 A：策略池丢失 / 旧池复活故障排查与恢复

1. 检查 `T0002\tpool\` 全部文件时间戳与内容，对比 `*.xml` 与 `poolinfo.ini` 名单差异，并核查 `T0002\user.ini` 中的 `AutoCloud` 排除云同步干扰。
2. 若 `.xml` 完好而 `poolinfo.ini` 停留在更早时间戳（同批退出刷盘文件如 `col_width.dat`、`tdxline.dat` 时间一致），即为**未正常退出导致索引未落盘**。
3. 确认 `TdxW.exe` 完全退出后，按 GBK + CRLF 重写 `poolinfo.ini`（格式见 [tpool_schema.md](./references/tpool_schema.md)），并 GBK 回读验证。
4. 提醒用户今后增删策略池后手动正常退出一次通达信让索引落盘。

---

## 工作流 B：自动生成新策略池 XML

1. **核验外部依赖、实际生效参数与跨池断链**：
   - 从 `T0002\PriGS.dat` 解析所有目标条件选股公式的 `ntjindexno`，**并按记录头 `+73` 真实参数个数读取目标运行周期（`nperiod` 对应槽位 `+32 + nperiod*4`，日线 `nperiod="4"` 即 `p4(+48)`）的实际生效参数值**（解析代码见 [tpool_schema.md](./references/tpool_schema.md)）：
     - 策略池 XML 不保存公式参数，实际执行完全读取 `PriGS.dat` 的对应周期槽位；
     - 重点核查多空双向公式的 `MODE` 是否已关掉反向信号位（如买点池剔除卖点位）、风控池 `USEFLT` 是否置 `0`、以及向旧公式**新增参数行**后 `p4` 是否残留 `0`（与 `default` 不一致），发现偏差须主动列出并协助修正；
     - 顺手扫描 `T0002\tpool\*.xml` 既有策略池的 `<func>` 节点与 `PriGS.dat` 对账，若发现用户就地改名或删公式导致的旧池断链，及时提醒用户（未经用户要求不得私自改写旧池 XML）；
   - 从 `T0002\blocknew\blocknew.cfg` 核对涉及的自定义板块名称与文件简称；
   - 若遇到 Schema 中未记录的新节点类型（如指标排序、集合运算等），先请用户在通达信拖一个单节点样板保存后采样，再批量生成。
2. **分配全局 ID**：读取 `T0002\tpool\config.ini` 的 `NextId`，为新池子所有 `<cell>` 顺序分配 `id`，写盘后同步将 `NextId` 更新为 `max_id + 1`。
3. **网格排版与生成**：按统一尺寸与等距网格计算所有节点坐标（标准尺寸、连线交替规则与板块源池口径见 [tpool_schema.md](./references/tpool_schema.md)），生成 GBK 编码的 `<池名>.xml`；板块指数池与持仓风控池的 `bnost/bnotp/bnotq` 全置 `0`。
   - **可开关前置闸门节点范式**：策略池 XML 无原生的“旁路/跳过某条件节点”属性，且同名公式跨池全局共享参数；若需配置可随时启停的前置过滤条件（如基本面闸门），应新建独立简称公式（`≤13` 字符）并设 `ENABLE(0/1)` 参数，顶层输出 `PERIOD>=5 AND (ENABLE<=0 OR (<原条件>))` 实现 `ENABLE=0` 全量直通。
4. **退出门禁与注册**：确认通达信退出后写入 `<池名>.xml`、更新 `config.ini` 并在 `poolinfo.ini` 登记新条目（`num` 递增），最后解析校验 XML 与 GBK 回读。清理旧池或冒烟池时，同名运行时目录 `tpool\<池名>\` 必须用 `shutil.rmtree` 删除（`os.remove` 会报 `PermissionError [WinError 5]`）。

---

## 工作流 C：现有策略池对称对齐排版

1. 解析目标 `.xml` 的全部 `<cell>`（`id`/`type`/`pos`/`text`/公式名）与 `<flow>` 拓扑，确认现有画布总宽高范围（避免排版后超出用户屏幕视野）。
2. 设计网格排版：
   - 统一同类控件尺寸（备选池 `70×160`、条件选股 `26×26`、状态池同列同宽如 `190×80` 或 `440×80`，宽高均为偶数保证中心坐标为整数）；
   - 同列严格左对齐、列间距均分统一；
   - 分支主轴三点一线，多策略并行分支相对主轴等步长对称展开，汇合起终点精准落于上下分支中轴。
3. 确认通达信完全退出后，仅正则替换 `pos="..."`，校验 XML 合法性及 `<stk>`/`<flow>` 数量零损失后写入 GBK。
