# KoboldCpp Guides and Scripts | KoboldCpp 使用指南与脚本

This folder contains personal summaries of KoboldCpp usage instructions and notes, as well as custom multilingual scripts.  
存放个人总结的 KoboldCpp 使用方法和备注，以及自制多语言脚本。

---

## ⚠️ Quick Pitfall Guide | 避坑精简操作（主页直显）

1. **显卡显存分配 (GPU Layers):** 爆显存直接卡死，建议先留出 1~2GB 显存余量再逐步往上加。
2. **上下文长度 (Context Size):** 不要盲目拉满，4096 或 8192 最稳，过大会导致生成速度断崖式下跌。
3. **启动参数冲突:** 使用自制脚本启动前，请确保关闭后台残留的旧端口进程（默认 `5001`）。

---

## 📂 Contents | 文件列表

* **[`notes.md`](./notes.md)** - Usage instructions and notes / 使用方法与个人备注
* **[`scripts/`](./scripts/)** - Custom multilingual Tampermonkey scripts / 自制多语言油猴脚本
