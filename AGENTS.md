# AGENTS.md — my-desktop-pet

## 用途
Windows Electron 透明桌面寵物，使用已附素材播放動作，可點擊、拖曳與調整大小。依據 README.md、package.json、main.js。

## 目錄地圖
- `main.js`：Electron 視窗、選單、滑鼠穿透與設定保存。
- `preload.js`：主程序與頁面的橋接。
- `pet.html`／`pet.css`／`pet.js`：顯示與動作。
- `assets/animations.json`、`assets/sprites/`：動作清單與 atlas。
- `build/icon.ico`：Windows 打包圖示。
- `scripts/purge-actions-history.ps1`：歷史清理腳本，不是啟動步驟。

## 安裝與第一次執行
需要 npm／Node 與可執行 Electron 的 Windows 桌面環境；本 repo 未提供 Node 最低版本。在 repo 根目錄：
```bash
npm install
npm start
```
先確認透明桌寵出現、點擊與拖曳正常。可選打包 `npm run build`，輸出 `dist/`（Windows NSIS x64）。

## 驗證
自動測試指令：未提供，package.json 沒有 test script。人工核對動作、穿透、拖曳、選單大小與重開後大小保存。設定寫入 Electron userData 的 settings.json；main.js 支援 `MRWU_PET_USER_DATA_DIR` 指定資料位置。

## 不要做的事
不要把 AIWFF 事件、對話、TTS 或多螢幕支援說成已完成，README 列為後續計畫。不要為了啟動執行歷史清理腳本。不要宣稱 repo 能從任意照片自動產生動作；現有入口使用附帶素材。LICENSE 與 package.json 的 UNLICENSED 有落差，需維護者確認授權，不自行改寫。

## 同作者相關工具
- [aiwff-runtime](https://github.com/zaxardery8011-design/aiwff-runtime)：本機任務引擎；桌寵 README 的事件整合仍是後續計畫，不是現有依賴。
