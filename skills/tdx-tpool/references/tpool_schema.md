# 通达信股票池文件格式与二进制解析参考

## 1. 目录文件职责（`<TDX_ROOT>\T0002\`）

| 文件 | 编码 | 刷盘时机 | 作用 |
| :--- | :--- | :--- | :--- |
| `tpool\poolinfo.ini` | GBK + CRLF | **仅正常退出时** | 左侧“用户股票池”目录索引 |
| `tpool\config.ini` | GBK + CRLF | 运行/退出 | `LastPoolPos` 与全局节点 ID 计数器 `NextId` |
| `tpool\<名称>.xml` | GBK + CRLF | 实时保存/删除 | 节点布局、规则属性、连线与运行时 `<stk>` 列表 |
| `tpool\<名称>\` | 目录 | 策略池运行后 | 通达信自动创建的同名运行时目录，删池时须 `shutil.rmtree` 一并清理 |
| `PriGS.dat` | 二进制（头部变长 + 5072B/条） | 公式保存时 | 私有公式库，按 4B 头特征解析条件选股 `ntjindexno` |
| `blocknew\blocknew.cfg` | GBK（120B 定长记录） | 板块变更时 | 每条 `50B 中文名 + 70B blockfile`，均以 `\x00` 填充 |
| `blocknew\<blockfile>.blk` | ASCII + CRLF | 板块变更时 | 首行为空行，之后每行 `市场码 + 6 位代码`：深 `0`、沪及 `880xxx` 板块指数 `1`、北交所 `2` |
| `hq_cache\tdxzs.cfg` / `tdxhy.cfg` / `infoharbor_block.dat` | GBK | 行情初始化时 | 板块指数目录 / 行业成分 / 概念成分（概念成分仅为当前快照） |

---

## 2. `poolinfo.ini` 与 `config.ini` 格式

`poolinfo.ini`（末尾须保留两个 CRLF）：
```ini
[CONFIG]
num=2

szName1=盘后离线建池
bSys1=0
nRunStatus1=-1

szName2=盘中超微哨兵
bSys2=0
nRunStatus2=-1

```
- `bSysN=0`：用户股票池；`1`：系统股票池。
- `nRunStatusN=-1`：未运行；`0`：暂停中。

`config.ini`：
```ini
[CONFIG]
LastPoolPos=1
NextId=1091
```

---

## 3. `<名称>.xml` 核心结构与已验证字段

```xml
<?xml version="1.0" encoding="GB2312"?>
<root>
<pool backcolor="1644825">
<cells>
  <!-- 备选池 (type="7", 标准 70x160) -->
  <cell id="1054" type="7" attr="0" pos="80,230,150,390" clr="255" clrtext="16777215" solid="1" text="沪深A股">
    <spinfo type="2" customblockname="" size="5587"/>
  </cell>
  <!-- spinfo/@type: 2=沪深A股, 4=自定义板块(需填 customblockname), 5=板块指数 -->

  <!-- 条件选股 (type="3", 标准 26x26) -->
  <cell id="1057" type="3" attr="0" pos="242,147,268,173" clr="255" clrtext="16777215" solid="1" text="">
    <func nset="1" ntjindexno="110" accode="FUND_XG" nperiod="4" nfirst="0" cfirst="" noperate="0" nsecond="0" csecond="" fsecond="0.000000" nbeginday="0" nendday="0" bnost="1" bnotp="1" bnotq="0" nperiodnum="60" />
  </cell>
  <!-- nset="1" 条件选股; nperiod="4" 日线; bnost/bnotp/bnotq 剔除ST/停牌/退市（板块指数池、持仓风控池须全 0）;
       nperiodnum 计算K线根数（含 EMA/MACD 递归平滑时宜取 500，已实测与全历史逐日一致）; 公式内可用 "880003$CLOSE" 跨品种引用 -->

  <!-- 状态池/目标池 (type="8", 标准 190x80 或 440x80) -->
  <cell id="1067" type="8" attr="0" pos="1160,270,1350,350" clr="255" clrtext="16777215" solid="1" text="">
    <psatt bdel="1" ndelnum="12" ndeltype="1" baimpool="1" bsound="0" nsoundtype="0" soundfile="" btip="0" bsavetoblock="1" blockfile="P_MRMD" bclearblock="1" bsavehis="0"/>
  </cell>
  <!-- clr: BGR 整型 (255=红, 3289012=蓝紫); baimpool=1 目标池; bsavetoblock/blockfile/bclearblock 写入并清空自定义板块 -->
</cells>
<flows>
  <!-- 只允许「池(7/8) -> 条件(3, tran="1") -> 池(8, tran="0")」交替连接，不存在池直连池 -->
  <!-- 上游池 -> 条件节点 (tran="1", 携带调度与清空参数) -->
  <flow startid="1081" endid="1083" clr="255" size="1" tran="1" emptyps="0" starttype="3" starttime="0" starttimetype="0" starttimehms="0" cxtype="0" cxtime="0" cxtimetype="0" jgtime="60"/>
  <!-- 条件节点 -> 下游池 (tran="0", 直通) -->
  <flow startid="1083" endid="1085" clr="255" size="1" tran="0" emptyps="0" starttype="0" starttime="0" starttimetype="0" starttimehms="0" cxtype="0" cxtime="0" cxtimetype="0" jgtime="0"/>
</flows>
</pool>
</root>
```

---

## 4. `PriGS.dat` 稳健解析与 `blocknew.cfg` 120B 定长读写片段

```python
import struct
from pathlib import Path

def lookup_xg_index(prigs_path: str, accode: str) -> int:
    """注意: PriGS.dat 头部长度会随公式增删发生偏移(实测 pos % 5072 从 446 漂移到 546，不可写死)，
    必须通过公式名前 4 字节头结构 (nset==1, low_byte==0, 1<=ntj<=4000) 匹配并断言唯一性。"""
    buf = Path(prigs_path).read_bytes()
    needle = accode.encode("ascii") + b"\x00"
    pos, matches = 0, []
    while True:
        idx = buf.find(needle, pos)
        if idx == -1:
            break
        if idx >= 4:
            hdr = struct.unpack("<I", buf[idx - 4 : idx])[0]
            nset, low_byte, ntj = (hdr >> 24) & 0xFF, hdr & 0xFF, (hdr >> 8) & 0xFFFF
            if nset == 1 and low_byte == 0 and 1 <= ntj <= 4000:
                matches.append(ntj)
        pos = idx + 1
    if len(matches) != 1:
        raise KeyError(f"Formula {accode} expected 1 match in PriGS.dat, got {matches}")
    return matches[0]

def read_blocknew_cfg(cfg_path: str) -> list[tuple[str, str]]:
    """每条记录严格 120 字节: 50B GBK 板块中文名 + 70B GBK blockfile 短文件名。"""
    raw = Path(cfg_path).read_bytes()
    assert len(raw) % 120 == 0, f"Invalid blocknew.cfg size: {len(raw)}"
    out = []
    for i in range(len(raw) // 120):
        rec = raw[i * 120 : (i + 1) * 120]
        cn = rec[:50].split(b"\x00")[0].decode("gbk", "ignore")
        fn = rec[50:120].split(b"\x00")[0].decode("gbk", "ignore")
        out.append((cn, fn))
    return out

def write_blocknew_cfg(cfg_path: str, records: list[tuple[str, str]]) -> None:
    """须在确认通达信完全退出并备份原文件后调用。"""
    buf = bytearray()
    for cn, fn in records:
        nb, fb = cn.encode("gbk"), fn.encode("gbk")
        assert len(nb) < 50 and len(fb) < 70
        buf.extend(nb + b"\x00" * (50 - len(nb)) + fb + b"\x00" * (70 - len(fb)))
    Path(cfg_path).write_bytes(bytes(buf))
```

> **`.blk` 成分文件编码**：ASCII + CRLF（首尾均带 `\r\n`），每行 7 位 `市场码(1位) + 证券代码(6位)`——深市个股前缀为 `0`（如 `0000001`、`0300750`），沪市个股及 **`880xxx` 板块指数前缀均为 `1`**（如 `1600519`、`1880491`），北交所个股前缀为 `2`（如 `2920000`）。

---

## 5. 板块指数无重叠源池口径（`hq_cache\tdxzs.cfg`）

- `tdxzs.cfg` 字段格式：`名称|880代码|类型(btype)|子类(sub)|叶标记(lvl)|层级码(hier)`：
  - **无父子重叠细分叶行业**：筛选 `btype == "2" and lvl == "1"`；**禁止**用 `len(hier) == 7` 过滤（会漏掉半导体 `880491`、软件服务 `880493`、银行、保险等未拆分子类的核心叶行业）。
  - **常规核心概念**：筛选 `btype == "4" and sub == "2"`（自动排除地区、风格及衍生汇总指数）。
  - **袖珍板块剔除**：仅当 `成分股数 < 8 且 近 245 日中位成交额 < 15 亿` 两个条件同时满足时才剔除；**禁止**仅按成分股数量一刀切（避免误删保险、电信运营、铁路等高成交权重行业）。
  - 所有数量以实际解析结果为准（2026-12 本机实测：`110 + 260 - 10 = 360`，仅供参考）。
- **板块成分映射与回测前视红线**：行业成分查 `hq_cache\tdxhy.cfg`（`市场码|6位代码|T层级码`，市场码 `0/1/2` 含北交所），概念成分查 `hq_cache\infoharbor_block.dat`（`#GN_...` 段内 `市场码#6位代码`）。`infoharbor_block.dat` 仅为**当前静态快照**（无历史进出时间戳），不能用于历史个股概念过滤回测（会带入幸存者前视偏差）。
