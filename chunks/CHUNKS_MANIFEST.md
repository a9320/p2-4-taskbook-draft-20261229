# CHUNKS_MANIFEST · givegpt.rar · base64 分块（2 块）

**目标文件**：`givegpt.rar`，10779 字节，SHA-256 `75a40e6b25d85e5ac5055896400b9c7d9450c7d101f9efb54a9b421c7cbc7278`。
**拼法**：按 part01 → part02 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 14372 个字符的 base64 串；`base64.b64decode(...)` 后应为 10779 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `20e3250c314df3f62f4f2eb78449ecb271e0bdcabf1cf19e77a23962d5c59187` | 6000 | `72d273b4256e8b9e4838194757ecdfb9f86dfa4f271e6fc03b752970ecd4eb2d` |
| `part02.txt` | 6372 | `b24a202937f32d4971f966041b7b504f95ded4f3b1dfdecb5accdea3a0a8a6cc` | 4779 | `cdbd6cd765a7e83845d35a62161165d67c2e4b11659985da6d455531ceb1060e` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "20e3250c314df3f62f4f2eb78449ecb271e0bdcabf1cf19e77a23962d5c59187", "decoded_bytes": 6000, "decoded_sha256": "72d273b4256e8b9e4838194757ecdfb9f86dfa4f271e6fc03b752970ecd4eb2d"}, {"part": "part02.txt", "chars": 6372, "text_sha256": "b24a202937f32d4971f966041b7b504f95ded4f3b1dfdecb5accdea3a0a8a6cc", "decoded_bytes": 4779, "decoded_sha256": "cdbd6cd765a7e83845d35a62161165d67c2e4b11659985da6d455531ceb1060e"}]
```

