[简体中文](README.md) | **English** 

#### KoboldCpp Web UI Multilingual Translation Userscripts

This repository hosts Userscripts for the **KoboldCpp** Web UI (http://localhost:5001/) that **can translate the interface into multiple languages** (with comprehensive Simplified Chinese support included). Without modifying any original program files, you can simply download the script and load it into Tampermonkey to translate all options and settings on the web interface. 

#### ✨ Key Features

* **Multilingual Translation**: Designed to translate the Web UI into multiple languages, making it easy to localize for different regions or add new language packs.
* **Full-Option Coverage**: Translates all basic menus, generation parameters, advanced settings, and pop-up prompts on the http://localhost:5001/ web interface.
* **Non-Invasive Translation**: Dynamically replaces UI text on the frontend via Userscripts without affecting the core KoboldCpp program or future updates.
* **Plug and Play**: Simply download the .user.js file and import it into your script manager—no complex configuration required.

#### 🚀 Installation & Usage

#### Step 1: Install a Userscript Manager

Make sure you have a Userscript manager extension installed in your browser (supports Chrome, Edge, Firefox, Brave, etc.): 

* Recommended: **Tampermonkey** or **Violentmonkey**.

#### Step 2: Download the Script

1. Locate the desired script file in this repository (e.g., koboldcpp-zh-CN.user.js).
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
