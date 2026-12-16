# KoboldCpp Web UI Multilingual Translation Userscripts

[简体中文](README_CN.md) | **English** 

This repository hosts Userscripts for the **KoboldCpp** Web UI (http://localhost:5001/) that **can translate the interface into multiple languages**. Without modifying any original program files, you can simply download the script and load it into Tampermonkey to translate all options and settings on the web interface. 

#### ✨ Key Features

* **Multilingual Translation**: Designed to translate the Web UI into multiple languages, making it easy to localize for different regions or add new language packs.
* **Full-Option Coverage**: Translates all basic menus, generation parameters, advanced settings, and pop-up prompts on the http://localhost:5001/ web interface.
* **Non-Invasive Translation**: Dynamically replaces UI text on the frontend via Userscripts without affecting the core KoboldCpp program or future updates.
* **Plug and Play**: Simply download the .user.js file and import it into your script manager—no complex configuration required.

#### 🚀 Installation & Usage

#### Step 1: Install a Userscript Manager

Make sure you have a Userscript manager extension installed in your browser (supports Chrome, Edge, Firefox, Brave, etc.): 

* Recommended: **Tampermonkey** or **Violentmonkey**.

#### Step 2: Download the Script (Scroll down to the bottom for direct download links 👇)⬇️

1. Locate the desired script file in this repository (e.g., `KoboldCpp (KoboldAI Lite v1.124) zh-CN-1.3.user.js` for Simplified Chinese).
2. Click on the file, then click the **Raw** (or download) button in the top-right corner to save it locally.

#### Step 3: Load into Tampermonkey

1. Click the Tampermonkey extension icon in your browser and open the **Dashboard**.
2. Go to the **Utilities** tab, click **Import from file**, and select the downloaded .user.js file (alternatively, drag and drop the file directly into the Dashboard). 

  * *Alternative: Click **"Create a new script"**, paste the code from this repository, and press Ctrl + S (Cmd + S on Mac) to save.*

#### Step 4: Launch and Enjoy

1. Start your local KoboldCpp server.
2. Open the default Web UI in your browser: http://localhost:5001/.
3. Ensure the script is **Enabled** in your Tampermonkey Dashboard and refresh the page to see the translated interface.

#### ⚙️ Custom Port Configuration

* By default, the script matches http://localhost:5001/* (and http://127.0.0.1:5001/*).
* If you launch KoboldCpp on a custom port (e.g., 5002) or access it via a LAN IP, open the script editor in Tampermonkey and add a matching rule under the // @match header: 

javascript

// @match        http://localhost:YOUR_PORT/*

#### 🤝 Contributing

KoboldCpp updates frequently. If you notice any untranslated options, UI layout issues, or would like to contribute translations for additional languages, feel free to open an **Issue** or submit a **Pull Request**! 

#### 📄 License

This project is open-sourced under the MIT License.

> [!NOTE]
> <details>
> <summary>🖼️ Preview: Full Chinese Localization for KoboldCpp (Click to expand)</b></summary>
> <br>
> 
> ![Preview](https://github.com/user-attachments/assets/de825439-1c11-496f-a0a5-1ace407388b4)
> ![Preview](https://github.com/user-attachments/assets/9a4fb997-1089-41f3-9c8a-c951b0047eb4)
> 
> </details>

## 🛠️ 自制工具：KoboldAI Lite 全量深度汉化脚本下载跳转
> [!TIP]
> ### 🚀 [👉 点击这里：一键安装 KoboldAI Lite 深度汉化脚本](https://github.com/A20wing/personal-guides-and-notes/raw/9f08237cbcf3362d0f3aad07d130ca836e2ea889/01-Software-Usage-and-Guides_%E8%BD%AF%E4%BB%B6%E4%BD%BF%E7%94%A8%E7%BB%8F%E9%AA%8C%E5%92%8C%E6%94%BB%E7%95%A5/KoboldCpp-Guides%26Scripts_%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97%E4%B8%8E%E8%84%9A%E6%9C%AC/scripts/KoboldCpp%20(KoboldAI%20Lite%20v1.126)%20%E6%B7%B1%E5%BA%A6%E6%B1%89%E5%8C%961.3.user.js)
> *（注：请确保浏览器已安装 **Tampermonkey 油猴插件**，点击上方链接会在3秒后自动弹出安装确认界面）*

## 🛠️ 自作ツール：KoboldAI Lite 完全日本語翻訳スクリプト ダウンロード・リダイレクト
> [!TIP]
> ### 🚀 [👉 ここをクリック：KoboldAI Lite 日本語翻訳スクリプトをワンクリックでインストール](https://github.com/A20wing/personal-guides-and-notes/raw/9f08237cbcf3362d0f3aad07d130ca836e2ea889/01-Software-Usage-and-Guides_%E8%BD%AF%E4%BB%B6%E4%BD%BF%E7%94%A8%E7%BB%8F%E9%AA%8C%E5%92%8C%E6%94%BB%E7%95%A5/KoboldCpp-Guides%26Scripts_%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97%E4%B8%8E%E8%84%9A%E6%9C%AC/scripts/KoboldCpp%20(KoboldAI%20Lite%20v1.126)%20%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%8C%96%201.3.user.js)
> *（※注：ブラウザに **Tampermonkey（拡張機能）** がインストールされていることを確認してください。上のリンクをクリックすると、3秒後にインストール確認画面が自動的に表示されます）*

## 🛠️ Самодельный инструмент: Ссылка на скачивание скрипта полного перевода KoboldAI Lite на русский язык
> [!TIP]
> ### 🚀 [👉 Нажмите здесь: Установить скрипт перевода KoboldAI Lite на русский в один клик](https://github.com/A20wing/personal-guides-and-notes/raw/9f08237cbcf3362d0f3aad07d130ca836e2ea889/01-Software-Usage-and-Guides_%E8%BD%AF%E4%BB%B6%E4%BD%BF%E7%94%A8%E7%BB%8F%E9%AA%8C%E5%92%8C%E6%94%BB%E7%95%A5/KoboldCpp-Guides%26Scripts_%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97%E4%B8%8E%E8%84%9A%E6%9C%AC/scripts/KoboldCpp%20(KoboldAI%20Lite%20v1.126)%20%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9%20%D0%BF%D0%B5%D1%80%D0%B5%D0%B2%D0%BE%D0%B4%201.3.user.js)
> *(Примечание: убедитесь, что в вашем браузере установлено расширение **Tampermonkey**. После нажатия на ссылку выше окно подтверждения установки появится автоматически через 3 секунды)*

## 🛠️ Herramienta casera: Enlace de descarga del script de traducción completa al español de KoboldAI Lite
> [!TIP]
> ### 🚀 [👉 Haz clic aquí: Instalar en un clic el script de traducción al español (Latinoamérica) para KoboldAI Lite](https://github.com/A20wing/personal-guides-and-notes/raw/9f08237cbcf3362d0f3aad07d130ca836e2ea889/01-Software-Usage-and-Guides_%E8%BD%AF%E4%BB%B6%E4%BD%BF%E7%94%A8%E7%BB%8F%E9%AA%8C%E5%92%8C%E6%94%BB%E7%95%A5/KoboldCpp-Guides%26Scripts_%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97%E4%B8%8E%E8%84%9A%E6%9C%AC/scripts/KoboldCpp%20(KoboldAI%20Lite%20v1.126)%20-%20Traducci%C3%B3n%20al%20espa%C3%B1ol%20v1.3.user.js)
> *(Nota: Asegúrate de tener instalada la extensión **Tampermonkey** en tu navegador; al hacer clic en el enlace de arriba, la ventana de confirmación de instalación aparecerá automáticamente en 3 segundos)*

## 🛠️ Outil maison : Lien de téléchargement du script de traduction complète en français pour KoboldAI Lite
> [!TIP]
> ### 🚀 [👉 Cliquez ici : Installer en un clic le script de traduction française de KoboldAI Lite](https://github.com/A20wing/personal-guides-and-notes/raw/9f08237cbcf3362d0f3aad07d130ca836e2ea889/01-Software-Usage-and-Guides_%E8%BD%AF%E4%BB%B6%E4%BD%BF%E7%94%A8%E7%BB%8F%E9%AA%8C%E5%92%8C%E6%94%BB%E7%95%A5/KoboldCpp-Guides%26Scripts_%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97%E4%B8%8E%E8%84%9A%E6%9C%AC/scripts/KoboldCpp%20(KoboldAI%20Lite%20v1.126)%20Traduction%20fran%C3%A7aise%20int%C3%A9grale%201.3.user.js)
> *(Remarque : veuillez vous assurer que l'extension **Tampermonkey** est installée sur votre navigateur ; après avoir cliqué sur le lien ci-dessus, la fenêtre de confirmation d'installation apparaîtra automatiquement au bout de 3 secondes)*


