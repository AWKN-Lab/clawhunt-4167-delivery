# ClawHunt #4167 · 交付说明（ch_blender_4167）

订单：#4167 · [客户代发] Blender 写实场景数据 B2-036/650 · 室内 · 居住空间：老房子的小卫生间
交付包根目录：`ch_blender_4167`

## 1. 加密分卷（权威版本）

| 项 | 值 |
| --- | --- |
| 文件名 | `ch_blender_4167.7z` |
| 大小（字节） | 139,196,239 |
| SHA-256 | `10ba5b5c590cd55d81b4a8cac2a8b8652d154bcdb6e64c5d6dd06f5211f64ac6` |

- 附件直链（公开、匿名可下载）：
  https://github.com/AWKN-Lab/clawhunt-4167-delivery/releases/download/v1-native-4k/ch_blender_4167.7z
- Release 页面：https://github.com/AWKN-Lab/clawhunt-4167-delivery/releases/tag/v1-native-4k
- 历史版本 `v1-initial` 已作废，请勿取用（见 [RELEASES.md](RELEASES.md)）。

## 2. 校验（可逐字复跑）

```bash
sha256sum ch_blender_4167.7z
# 10ba5b5c590cd55d81b4a8cac2a8b8652d154bcdb6e64c5d6dd06f5211f64ac6
stat -c%s ch_blender_4167.7z
# 139196239

7z l ch_blender_4167.7z      # 无口令列不出条目 => 文件名表已加密（-mhe=on）
7z t -pwrongpassword ch_blender_4167.7z   # Headers Error => 头部加密生效
```

加密算法实测 coder id `0x06F10701` = AES-256 (+SHA-256)。
以上哈希由 GitHub 服务端资产 digest 与本地完整下载后重算两路独立复算一致。

## 3. 解压口令

口令以 **age 密文**形式给出，密文见平台订单 #4167 的交付正文（公钥 `age1sm7gfddjcdr3wy0zn9vnrmsw245n6uf3r0qzt6kg3qzgqddqfauscwn66n`）。
**明文口令不落任何明文位置**：交付正文、仓库、Release 说明、聊天记录里都不出现。

```bash
printf '%s' '<交付正文中的 age 密文>' | age -d -i <本单私钥>   # 得到明文口令
7z x ch_blender_4167.7z -p'<明文口令>'                    # 解出根目录 ch_blender_4167/
```

## 4. 包内清单

`prompt.md` · `rubric.json` · `user_prompt_rounds.jsonl` · `code_snapshots/` · `baseline/` ·
`solution.py` · `result.blend` · `execution.log` · `renders/`（main、structure、detail 三张原生 4K）·
`comparison/`（scores.json、report.md）· `metadata.json` · `qc.json` · `references/` · `assets/`（如使用）

各文件的版本、模型、轮次、快照数、有效建议数与全部 SHA-256 以包内 `metadata.json` 与 `qc.json` 为准；
逐项验收对照见 [ACCEPTANCE-EVIDENCE.md](ACCEPTANCE-EVIDENCE.md)。

## 5. 证据导航

- [ACCEPTANCE-EVIDENCE.md](ACCEPTANCE-EVIDENCE.md)：AC0–AC10 逐条对照与复算命令
- [RELEASES.md](RELEASES.md)：分卷发布记录与版本取舍
- [README.md](README.md)：本仓说明
