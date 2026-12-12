# Unity_ARPG_DEMO_version_teaching

自製遊戲開發測試的版本管理教學第一階段：用 Unity 製作 Android ARPG 展示專案，練習以版本管理追蹤遊戲開發過程。

## 摘要

本專案為自製的 Unity Android ARPG 展示專案，作為版本管理教學的第一階段，用以練習在遊戲開發過程中以版本管理追蹤變更。專案包含可試玩的主場景 `Game.unity`、角色與地形素材，並以流程圖、思維圖與時間表記錄開發順序。

## 關鍵字

Unity、ARPG、Android、版本管理、遊戲開發教學、Unity 2021.3.24f1

## 背景/動機

本專案為自製的遊戲開發測試專案，目的是透過實際製作一個 Android ARPG 展示專案，練習以版本管理追蹤遊戲開發過程。本專案定位為「版本管理教學第一階段」；專案內未提及第二階段的名稱或內容，是否另有後續階段未定。

## 專案資訊

- 倉庫建立：2023-07-05
- Unity 版本：2021.3.24f1（LTS）
- 目標平台：Android
- 專案資料夾：`Android_ARPGDEMO/`

## 內容

```text
Unity_ARPG_DEMO_version_teaching/
├── Android_ARPGDEMO/       Unity 專案（Unity 2021.3.24f1）
│   ├── .vsconfig           Visual Studio 設定（ManagedGame 工作負載）
│   ├── Assets/             遊戲內容：場景、腳本、貼圖、角色
│   │   ├── Adaptive Performance/
│   │   ├── Cartoon Cat/
│   │   ├── Editor/         說明.txt
│   │   ├── New Terrain.asset
│   │   ├── New Terrain 1.asset
│   │   ├── Plugins/
│   │   ├── Resources/
│   │   ├── Scenes/         Game.unity、SampleScene.unity、說明.txt
│   │   ├── Scripts/
│   │   ├── StreamingAssets/
│   │   └── Textures/
│   ├── Library/            Unity 產生的快取
│   ├── Logs/
│   ├── obj/                建置產生的中繼檔（Debug/）
│   ├── Packages/
│   ├── ProjectSettings/
│   └── UserSettings/
├── .gitignore
└── README.md
```

## 開啟方式

1. 安裝 Unity 2021.3.24f1（需 Android Build Support 模組才能出 Android 版）。
2. 用 Unity Hub 開啟 `Android_ARPGDEMO/` 資料夾。
3. 開啟 `Assets/Scenes/Game.unity`，按 Play 試玩。

## 場景

- `Game.unity`：遊戲主場景。
- `SampleScene.unity`：Unity 預設範例場景。
- `Scenes/` 另有 `說明.txt`，說明場景檔集中放在這個資料夾，方便打包時引用。

## 素材

`Assets/` 包含 `Cartoon Cat` 角色、`Adaptive Performance`、`New Terrain` 地形，以及 Plugins、Resources、Scripts、StreamingAssets、Textures。

## 研究流程圖、思維圖、時間表

圖 1：研究流程圖——從安裝 Unity 到以版本管理追蹤開發過程的步驟。

```mermaid
flowchart TD
    A[\"安裝 Unity 2021.3.24f1\"] --> B[\"安裝 Android Build Support 模組\"]
    B --> C[\"用 Unity Hub 開啟 Android_ARPGDEMO\"]
    C --> D[\"開啟 Game.unity 主場景\"]
    D --> E[\"按 Play 試玩\"]
    E --> F[\"以版本管理追蹤開發過程\"]
```

圖 2：思維圖——專案的開發目標、Unity 專案內容、場景與素材。

```mermaid
mindmap
  root((Unity ARPG 展示專案))
    開發目標
      Android ARPG 展示
      版本管理教學第一階段
    Unity 專案
      場景
      腳本
      貼圖
      角色
    場景
      Game 主場景
      SampleScene 範例場景
    素材
      Cartoon Cat 角色
      Adaptive Performance
      New Terrain 地形
```

圖 3：時間表——開發順序的五個階段（階段標籤；各階段實際日期未於專案內記載）。

```mermaid
timeline
    title ARPG 展示專案開發順序
    階段一 : 安裝 Unity 與 Android 模組
    階段二 : 建立 Unity 專案與場景
    階段三 : 加入角色與地形素材
    階段四 : 開啟主場景試玩
    階段五 : 以版本管理追蹤開發過程
```

## 小結

本專案完成了一個可用 Unity 2021.3.24f1 開啟並試玩的 Android ARPG 展示專案，包含主場景、角色與地形素材，並以版本管理記錄開發過程，作為版本管理教學的第一階段。後續階段未於專案內說明。

## 相關專案

- [new_game](https://github.com/mcyy23633/new_game)：Unity 動畫控制器練習專案（2022 年 11 月），主角與敵人的動畫狀態機、戰鬥與血條系統。

## 參考資料

- Unity 官方文件：[Unity User Manual 2021.3 (LTS)](https://docs.unity3d.com/2021.3/Documentation/Manual/index.html)
- 專案內第三方素材（Cartoon Cat、Adaptive Performance）的來源與授權未於專案內標示，尚未確認。
