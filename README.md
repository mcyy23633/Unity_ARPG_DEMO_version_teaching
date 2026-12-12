# Unity_ARPG_DEMO_version_teaching

自製遊戲開發測試的版本管理教學第一階段：用 Unity 製作 Android ARPG 展示專案，練習以版本管理追蹤遊戲開發過程。

## 內容

```text
Unity_ARPG_DEMO_version_teaching/
├── Android_ARPGDEMO/       Unity 專案（Unity 2021.3.24f1）
│   ├── Assets/             遊戲內容：場景、腳本、貼圖、角色
│   │   └── Scenes/         Game.unity、SampleScene.unity
│   ├── Library/            Unity 產生的快取
│   ├── Logs/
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
