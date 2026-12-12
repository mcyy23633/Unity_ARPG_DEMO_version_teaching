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

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["安裝 Unity 2021.3.24f1"] --> B["安裝 Android Build Support 模組"]
    B --> C["用 Unity Hub 開啟 Android_ARPGDEMO"]
    C --> D["開啟 Game.unity 主場景"]
    D --> E["按 Play 試玩"]
    E --> F["以版本管理追蹤開發過程"]
```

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

```mermaid
timeline
    title ARPG 展示專案開發順序
    階段一 : 安裝 Unity 與 Android 模組
    階段二 : 建立 Unity 專案與場景
    階段三 : 加入角色與地形素材
    階段四 : 開啟主場景試玩
    階段五 : 以版本管理追蹤開發過程
```
