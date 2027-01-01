# ModelReceipts模型采购对账

# ModelReceipts 模型采购对账与可信网关 — MVP 完整方案

## 一、产品定位

**ModelReceipts** 解决企业采购大模型 API 的三个核心痛点：

| 痛点 | 产品能力 |
|---|---|
| 钱花得不明 | **可信网关**：所有模型调用经网关代理，每次请求签发一张不可篡改的「模型回执」 |
| 账单对不上 | **自动对账**：拉取/导入供应商账单，与网关回执逐笔比对，输出漏计/多计/金额不符清单 |
| 无法自证 | **公开验真**：任何人可凭回执 ID 或回执 JSON 独立验签，链式哈希可追溯防回滚 |

核心数据结构 —— **回执（Receipt）**：

```
核心载荷 payload  →  core_hash (SHA256)  →  chain_hash = SHA256(prev_hash + core_hash)
                                            →  signature = Ed25519(core_hash|chain_hash|prev_hash)
``

## 快速开始

```bash
pip install -r requirements.txt
python app.py
```

## 技术栈

- Python 3.x
- FastAPI
- 详见 requirements.txt
