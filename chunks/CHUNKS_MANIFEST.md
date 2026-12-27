# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，13498 字节，SHA-256 `d44e35fc171a91504ccd6d22e0d3ec12eaa2e98307069706b97b8ec3961b65bd`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 18000 个字符的 base64 串；`base64.b64decode(...)` 后应为 13498 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `f3e89d136864518d2be57f410a9241131d00d546fa5bedcd70550102761aff48` | 6000 | `310071101b50d91d5199c1a03efb9795f57e4b503cae798a449b4ab53dbace56` |
| `part02.txt` | 8000 | `2b63f53019dc34e8c6043d56c85bc1db4613d056c6adbb83a9d106bd8f88bc4e` | 6000 | `c667181628782bbc3c7fb710f292f3467f0c5e1273bd320d033236bf985a9d9a` |
| `part03.txt` | 2000 | `a709c508ce8b8aa542942672b038124ab8f5b478065b15211721c66844f4155a` | 1498 | `35f077ab67366f6f0dd3a2ed32e557cd71685ff108fe4b2c0e359fe1c199d13a` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "f3e89d136864518d2be57f410a9241131d00d546fa5bedcd70550102761aff48", "decoded_bytes": 6000, "decoded_sha256": "310071101b50d91d5199c1a03efb9795f57e4b503cae798a449b4ab53dbace56"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "2b63f53019dc34e8c6043d56c85bc1db4613d056c6adbb83a9d106bd8f88bc4e", "decoded_bytes": 6000, "decoded_sha256": "c667181628782bbc3c7fb710f292f3467f0c5e1273bd320d033236bf985a9d9a"}, {"part": "part03.txt", "chars": 2000, "text_sha256": "a709c508ce8b8aa542942672b038124ab8f5b478065b15211721c66844f4155a", "decoded_bytes": 1498, "decoded_sha256": "35f077ab67366f6f0dd3a2ed32e557cd71685ff108fe4b2c0e359fe1c199d13a"}]
```

