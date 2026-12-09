# ClawHunt #4167 交付证据（AC0–AC10 逐条对照）

订单 4167 · B2-036/650 · 室内·居住空间：老房子的小卫生间
交付包根目录：`ch_blender_4167`（= ch_blender_ + 订单编号）

| 证据落点 | 位置 |
| --- | --- |
| **权威加密分卷**（v1-native-4k） | https://github.com/AWKN-Lab/clawhunt-4167-delivery/releases/download/v1-native-4k/ch_blender_4167.7z |
| 历史版本（勿取用） | https://github.com/AWKN-Lab/clawhunt-4167-delivery/releases/download/v1-initial/ch_blender_4167.7z |
| Release 页面 | https://github.com/AWKN-Lab/clawhunt-4167-delivery/releases/tag/v1-native-4k |
| 本仓（证据同址） | https://github.com/AWKN-Lab/clawhunt-4167-delivery |
| 交付正文 | 平台订单 #4167 的 solution 正文（内联同一份链接/哈希/口令密文） |

## 权威分卷参数

| 项 | 值 |
| --- | --- |
| 文件名 | `ch_blender_4167.7z` |
| 大小（字节） | 139,196,239 |
| SHA-256 | `10ba5b5c590cd55d81b4a8cac2a8b8652d154bcdb6e64c5d6dd06f5211f64ac6` |

## 已实测验证（下载方/评审可逐字复跑）

### 哈希（两路独立复算一致：GitHub 资产 digest + 本地完整下载后重算）

```
$ sha256sum ch_blender_4167.7z
10ba5b5c590cd55d81b4a8cac2a8b8652d154bcdb6e64c5d6dd06f5211f64ac6  ch_blender_4167.7z
$ stat -c%s ch_blender_4167.7z
139196239
```

### 加密强度（AC0 的"真加密 + 加密文件名"）

```
$ 7z l ch_blender_4167.7z
Listing archive: ch_blender_4167.7z
Enter password (will not be echoed):
# 无口令列不出任何条目 => 文件名表已加密（-mhe=on）

$ 7z t -pwrongpassword ch_blender_4167.7z
ERROR: ch_blender_4167.7z : Cannot open encrypted archive. Wrong password?
Headers Error
# 错误口令打不开头 => 头部加密生效，内容不是明文表

$ python3 -c "import py7zr; ..."   # coder id
0x06f10701 = AES-256 (+SHA-256)
```

### 解压口令

口令以 age 密文形式给出（本单公钥 `age1sm7gfddjcdr3wy0zn9vnrmsw245n6uf3r0qzt6kg3qzgqddqfauscwn66n`），
密文见平台交付正文与本仓 DELIVERY.md；明文口令从未出现在交付正文、本仓、Release 说明或任何聊天记录中。

```
printf '%s' '<age 密文>' | age -d -i <本单私钥>
7z x ch_blender_4167.7z -p'<明文口令>'
```

## AC0–AC10 证据落点对照

| AC | 要求 | 证据在哪里 |
| --- | --- | --- |
| 0 | 分卷下载链接 + age 加密口令 + 每卷 SHA-256 + 无明文口令 + 根目录名 | 本文件 §已实测验证；交付正文 §1–§3；解包后根目录 `ch_blender_4167/` |
| 1 | result.blend（Blender 5.0.0，可开可编可渲染） | 包内 `result.blend`（下载解包后核验） |
| 2 | solution.py 后台一次跑通 + execution.log 真实日志 | 包内 `solution.py` / `execution.log` |
| 3 | 场景完整、写实、静态、无人物 | 包内 `result.blend` + `renders/`（逐项对照工单"必须做出"） |
| 4 | prompt.md + rubric.json（六维权重合计 100、五档锚点、八项关键项） | 包内 `prompt.md` / `rubric.json` |
| 5 | baseline/ 齐全（首次指导前的代码/工程/渲染/日志） | 包内 `baseline/` |
| 6 | user_prompt_rounds.jsonl + code_snapshots 一一对应 | 包内 `user_prompt_rounds.jsonl` / `code_snapshots/` |
| 7 | 去重后有效指导 ≥5 条 + comparison/ 前后图与逐项得分 | 包内 `comparison/report.md` / `comparison/scores.json` |
| 8 | renders/ 三张原生 4K（≥3840×2160）三视角同版本 | 包内 `renders/main.png`、`structure.png`、`detail.png` |
| 9 | metadata.json + qc.json + references/ + 对话导出 | 包内 `metadata.json` / `qc.json` / `references/` |
| 10 | 无伪造（不补写快照/时间/哈希，不冒充基线，不冒充专家指导） | 见交付正文 §5"已知限制与未覆盖项"如实披露 |

> 说明：AC1–AC10 的实体证据在加密包内，需按 §解压口令 还原后核验；本仓与交付正文提供的是**可复算的下载与校验路径**。
