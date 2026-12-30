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
import shutil
import struct
import subprocess
import xml.etree.ElementTree as ET
from pathlib import Path

def assert_tdx_exited() -> None:
    """写盘硬门禁：确认 TdxW.exe 与 tdxcef.exe 均已完全退出，防退出覆写。"""
    ps = subprocess.run(
        ["powershell", "-NoProfile", "-Command",
         "Get-Process | Where-Object { $_.ProcessName -match 'TdxW|tdxcef' } | Select-Object -ExpandProperty ProcessName"],
        capture_output=True, text=True, check=False,
    )
    running = ps.stdout.strip()
    if running:
        raise RuntimeError(f"通达信仍在运行 ({running})，请先提示用户手动正常退出后再执行写入！")

def find_xg_record_offset(buf: bytes, accode: str) -> tuple[int, int]:
    """精确匹配条件选股公式记录起始偏移与 ntjindexno -> (rec_off, ntj)。
    注意：PriGS.dat 含超长公式变长扩展块，pos % 5072 会随前置公式发生偏移不可写死；
    单记录头部结构：+0(1B)=0x00, +1..3(<H)=ntjindexno(1..4000), +3(1B)=nset(1=条件选股),
    +4..18(14B)=公式英文简称(最多 13 字符 + \\x00 填充，>=14 字符会被通达信静默截断!),
    +68..72(4B)=05 00 00 00, +73(1B)=真实外部参数个数 n_params(0..16)。
    按 14B 定长槽全等匹配可 100% 杜绝短名作为长名后缀(如 BOX_XG vs MY_BOX_XG)的子串碰撞。"""
    raw_name = accode.encode("ascii")
    if not (1 <= len(raw_name) <= 13):
        raise ValueError(f"Formula name {accode!r} must be 1..13 ASCII chars (got {len(raw_name)})")
    slot_14b = raw_name.ljust(14, b"\x00")
    pos, hits = 0, []
    while True:
        idx = buf.find(slot_14b, pos)
        if idx == -1:
            break
        rec_off = idx - 4
        if rec_off >= 0 and rec_off + 74 + 16 * 132 <= len(buf):
            low_b, ntj, nset = buf[rec_off], struct.unpack("<H", buf[rec_off + 1 : rec_off + 3])[0], buf[rec_off + 3]
            if nset == 1 and low_b == 0 and 1 <= ntj <= 4000 and buf[rec_off + 68 : rec_off + 72] == b"\x05\x00\x00\x00" and buf[rec_off + 73] <= 16:
                hits.append((rec_off, ntj))
        pos = idx + 1
    if len(hits) != 1:
        raise KeyError(f"Formula {accode} expected 1 record in PriGS.dat, got {hits}")
    return hits[0]

def lookup_xg_index(prigs_path: str, accode: str) -> int:
    return find_xg_record_offset(Path(prigs_path).read_bytes(), accode)[1]

def inspect_xg_params(prigs_path: str, accode: str, nperiod: int = 4) -> list[dict]:
    """解析条件选股公式的参数表（仅读取 rec[+73] 声明的真实有效参数个数，杜绝删减参数后的僵尸槽残留误读）:
    单槽 132B (rec_off + 74 + slot * 132):
      +0..16  参数名(ASCII); +16..32 <4f 为 min/max/step/default(+28);
      +32..132 <25f 为各周期独立生效值 p0..p24 (偏移 +32 + nperiod * 4)，其中 nperiod=4(日线) 对应 p4(+48)。
    注意：向已有公式追加新参数行时，p4 可能残留 0.0 而与 default 不一致，建池时必须核验 active 值！"""
    assert 0 <= nperiod < 25, f"Invalid nperiod: {nperiod}"
    buf = Path(prigs_path).read_bytes()
    rec_off, _ = find_xg_record_offset(buf, accode)
    n_params = buf[rec_off + 73]
    p_off_rel = 32 + nperiod * 4
    out = []
    for slot in range(n_params):
        p = rec_off + 74 + slot * 132
        name = buf[p : p + 16].split(b"\x00")[0].decode("ascii", "ignore")
        vmin, vmax, vstep, vdef = struct.unpack("<4f", buf[p + 16 : p + 32])
        vact = struct.unpack("<f", buf[p + p_off_rel : p + p_off_rel + 4])[0]
        out.append({"slot": slot, "name": name, "min": vmin, "max": vmax, "step": vstep, "default": vdef, "active": vact, "nperiod": nperiod})
    return out

def patch_xg_params(
    prigs_path: str,
    patches: list[tuple[str, str, float, float]],
    *,
    backup_path: str,
    nperiod: int = 4,
    sync_default: bool = False,
) -> None:
    """内置进程退出断言与强制备份的原地参数修补函数。
    patches: [(accode, param_name, expected_old_active, new_val), ...]
    nperiod: 目标周期索引（默认 4 = 日线，对应槽位偏移 +48）；sync_default=True 时同步更新 +28 缺省值。"""
    assert 0 <= nperiod < 25, f"Invalid nperiod: {nperiod}"
    assert_tdx_exited()
    src = Path(prigs_path)
    bak = Path(backup_path)
    bak.parent.mkdir(parents=True, exist_ok=True)
    shutil.copy2(src, bak)

    orig = src.read_bytes()
    data, allowed = bytearray(orig), set()
    act_rel = 32 + nperiod * 4
    for accode, pname, exp_old, new_val in patches:
        rec_off, _ = find_xg_record_offset(orig, accode)
        n_params = orig[rec_off + 73]
        slot_off = next(
            (rec_off + 74 + s * 132 for s in range(n_params)
             if orig[rec_off + 74 + s * 132 : rec_off + 90 + s * 132].split(b"\x00")[0].decode("ascii", "ignore") == pname),
            None,
        )
        assert slot_off is not None, f"{accode}.{pname} not found in active {n_params} params"
        vmin, vmax = struct.unpack("<2f", orig[slot_off + 16 : slot_off + 24])
        cur_act = struct.unpack("<f", orig[slot_off + act_rel : slot_off + act_rel + 4])[0]
        assert abs(cur_act - exp_old) < 1e-6 and vmin <= new_val <= vmax, f"{accode}.{pname}: cur={cur_act}, new={new_val}, range=[{vmin},{vmax}]"
        packed = struct.pack("<f", new_val)
        data[slot_off + act_rel : slot_off + act_rel + 4] = packed
        allowed.update(range(slot_off + act_rel, slot_off + act_rel + 4))
        if sync_default:
            data[slot_off + 28 : slot_off + 32] = packed
            allowed.update(range(slot_off + 28, slot_off + 32))
    changed = {i for i, (a, b) in enumerate(zip(orig, data)) if a != b}
    assert len(data) == len(orig) and changed.issubset(allowed)
    src.write_bytes(bytes(data))

def audit_tpool_xml_links(tpool_dir: str, prigs_path: str) -> list[str]:
    """只读巡检 tpool/*.xml 中所有 <func nset='1'> 节点是否存在因公式改名/删除导致的 ntjindexno <-> accode 失配断链。"""
    buf = Path(prigs_path).read_bytes()
    ntj_to_name: dict[int, str] = {}
    for i in range(len(buf) - 2200):
        if buf[i] == 0 and buf[i + 3] == 1 and buf[i + 68 : i + 72] == b"\x05\x00\x00\x00" and buf[i + 73] <= 16:
            ntj = struct.unpack("<H", buf[i + 1 : i + 3])[0]
            nf = buf[i + 4 : i + 18]
            nul = nf.find(b"\x00")
            if 1 <= ntj <= 4000 and 1 <= nul <= 13 and nf[nul:] == b"\x00" * (14 - nul) and all(33 <= b <= 126 for b in nf[:nul]):
                ntj_to_name[ntj] = nf[:nul].decode("ascii")
    warnings = []
    for xml_file in sorted(Path(tpool_dir).glob("*.xml")):
        text = xml_file.read_bytes().decode("gbk", "ignore").replace('encoding="GB2312"', 'encoding="UTF-8"')
        root = ET.fromstring(text)
        for fn in root.findall(".//func"):
            if fn.get("nset") != "1":
                continue
            accode, ntj = fn.get("accode", ""), int(fn.get("ntjindexno", "0"))
            actual = ntj_to_name.get(ntj)
            if actual != accode:
                warnings.append(f"{xml_file.name}: cell uses accode={accode!r} (ntj={ntj}), but PriGS.dat ntj={ntj} is {actual!r}")
    return warnings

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
