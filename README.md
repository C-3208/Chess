# 🀄 中国象棋 · Xiangqi

单文件网页版中国象棋：完整规则、人机对战（三档难度）、双人对战、中文棋谱、悔棋。
手机 / 平板 / 电脑自适应，离线可用。

## 功能

- **走子规则**：马蹩腿、象塞眼不过河、炮翻山、兵过河横走、九宫限制、飞将（同列无子可将帅直吃）
- **宽松胜负规则**：任何时候**所有棋子都能动**（被将军也照样可以走别的子，只是会提示「将军！」），
  只有**将/帅被吃掉（死将）**或**一颗子都走不了（困毙）**才判负 —— 不会出现"被将之后只能走某几个子"的限制
- **人机对战**：Negamax + Alpha-Beta + 静态搜索，简单 / 普通 / 困难三档，带时间上限
- **双人对战**：两人轮流走棋
- **执子可选**：人机模式下可执红（先手）或执黑（后手）
- **中文棋谱**：自动生成「炮二平五」「马8进7」这类记谱（含前 / 后同列消歧）
- **开局先选模式**：进入后先选人机 / 双人，选完才出现棋盘
- **其他**：悔棋（人机自动退两步）、可落点提示、最后一步高亮、将军闪红、音效

## 文件说明

```
xiangqi/
├── index.html                    # 游戏本体（HTML + CSS + JS 全在里面）
├── android/                      # 安卓工程（WebView 离线壳 → APK）
│   ├── settings.gradle / build.gradle / gradle.properties
│   └── app/src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/xiangqi/app/MainActivity.java
│       └── res/…（主题、自适应图标「中」、应用名）
├── .github/workflows/android.yml # 推 GitHub 后自动编译 APK
└── README.md
```

## 出 APK（GitHub Actions，不用装 Android Studio）

1. GitHub → New repository → 起名（如 `xiangqi`）→ Public → Create
2. 把 `xiangqi` 文件夹里的**所有文件**（含 `android/`、`.github/`）上传 → Commit
3. 仓库顶部 **Actions** → 左侧 **打包中国象棋 APK** → **Run workflow**
   - 若 Actions 页面提示 “Get started with GitHub Actions”，说明 `.github` 没传上去，点 **set up a workflow yourself**，把 `.github/workflows/android.yml` 的内容粘进去提交即可
4. 等 2～4 分钟变绿 ✅ → 运行记录底部 **Artifacts** → 下载 **中国象棋**（zip）
5. 解压得 **`中国象棋.apk`** → 传手机 → 安装（首次需允许「安装未知来源应用」），装好桌面上就叫 **中国象棋**

> 名字相关的几处都是中文：应用名 `中国象棋`（`res/values/strings.xml` 的 `app_name`）、
> APK 文件名 `中国象棋.apk`、Artifact 名 `中国象棋`、Actions 工作流名 `打包中国象棋 APK`。

> 也可以本地用 Android Studio：File → Open 选 `android` 文件夹 → Build → Build APK(s)，
> 产物在 `android/app/build/outputs/apk/debug/app-debug.apk`。
> 以后改了 `index.html` 重新跑一次即可，打包时会自动把上一级目录的 `index.html` 复制进 assets。

## 关于安装时的提示

国产手机（小米 / 华为 / OPPO / vivo 等）安装自己编译的 APK 时，可能会提示「没有应用备案」。
这不是病毒报告，是工信部的 **APP 备案** 检查。点「继续安装 / 仍要安装」即可；
若没有该按钮，先去 设置 里关掉「纯净模式 / 安全守护」再装。

这个 APK 的安全性：

- 源码全部在仓库里可查，只有一个几十行的 `MainActivity.java`（加载本地网页）
- **没有申请「联网」权限**，从系统层面就发不出数据
- 完全离线，不依赖网络

## 说明

- 应用包名 `com.xiangqi.app`，**不锁屏幕方向**（平板横竖都能玩），旋转屏幕不重开棋局
- 无第三方依赖、无广告 SDK
- 数据（如果以后加存档）存在 App 自己的 WebView 存储里
