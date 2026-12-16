# KoboldCpp 全选项汉化油猴脚本

本仓库用于存放 **KoboldCpp** 网页端（http://localhost:5001/）的多语言本地化脚本（主打**全选项简体中文汉化**）。无需修改原程序文件，只需下载脚本并加载到油猴（Tampermonkey）中，即可将本地运行的 KoboldCpp 网页界面完整翻译为中文。 

#### ✨ 主要特性

* **全选项覆盖**：涵盖 http://localhost:5001/ 网页端的所有基础菜单、生成参数、高级设置及弹窗提示，告别英文操作门槛。
* **零侵入式汉化**：通过油猴脚本在浏览器前端动态替换文本，完全不影响 KoboldCpp 原版程序的运行与后续版本更新。
* **下载即用**：无需复杂配置，下载 .user.js 脚本后直接导入脚本管理器即可自动生效。
* **多语言支持**：以简体中文为核心，同时预留或提供其他语言的本地化脚本版本。
* **跨版本支持特性**：该脚本采用词库替换的方式，只要5001端口的网页语句没有大幅变动，那么翻译还是能大部分生效的。除了极少部分html内格式过于奇怪导致难以汉化的句子，大部分都汉化了

#### 🚀 安装与使用

#### 第一步：安装脚本管理器

确保您的浏览器已安装支持 UserScript 的扩展程序（支持 Chrome、Edge、Firefox 等主流浏览器）： 

* 推荐安装 **Tampermonkey（篡改猴）** 或 **Violentmonkey（暴力猴）**。

#### 第二步：下载脚本（往下滑到最底下即可找到跳转下载链接👇⬇️
或者 [点击这个一键跳转原仓库](https://github.com/A20wing/personal-guides-and-notes/tree/main/01-Software-Usage-and-Guides_%E8%BD%AF%E4%BB%B6%E4%BD%BF%E7%94%A8%E7%BB%8F%E9%AA%8C%E5%92%8C%E6%94%BB%E7%95%A5/KoboldCpp-Guides%26Scripts_%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97%E4%B8%8E%E8%84%9A%E6%9C%AC/scripts) 以查找油猴脚本文件 📦)

#### 第三步：加载到油猴

1. 点击浏览器右上角的油猴扩展图标，进入 **管理面板**。
2. 切换到 **实用工具** 选项卡，点击 **从文件导入**，选择刚刚下载的 .user.js 文件并确认安装（也可以直接将文件拖入管理面板页面）。 

  * *备选方式：在油猴面板点击「添加新脚本」，直接复制仓库内的代码粘贴并按 Ctrl + S 保存。*

#### 第四步：打开网页生效

1. 启动您的 KoboldCpp 程序。
2. 在浏览器中访问默认网页端地址：http://localhost:5001/
3. 确保油猴面板中该脚本处于**已开启**状态，刷新页面即可看到全汉化界面。

#### ⚙️ 自定义端口说明

* 本脚本默认作用于 http://localhost:5001/*（以及 http://127.0.0.1:5001/*）。
* 如果您在启动 KoboldCpp 时修改了默认端口号（例如改为 5002）或使用局域网 IP 访问，只需在油猴面板中编辑该脚本，在头部的 // @match 区域追加一行对应的地址即可，例如： 

javascript

// @match        http://localhost:您的端口号/*

#### 🤝 反馈与贡献

由于 KoboldCpp 迭代较快，若新版本中出现漏翻的选项、文本错位或需要补充其他语言翻译，欢迎随时提交 **Issue** 或 **Pull Request** 共同完善！ 

#### 📄 开源协议

本项目采用 MIT License 开源

### 🖼️ 中文全量翻译koboldcpp效果图

<img src="https://github.com/user-attachments/assets/de825439-1c11-496f-a0a5-1ace407388b4" width="400">
<img src="https://github.com/user-attachments/assets/9a4fb997-1089-41f3-9c8a-c951b0047eb4" width="400">
