# ARKNIGHTS RATZIEL · Android 阅读 App（交付说明）

## 当前版本

| | |
|---|---|
| 包名 | `com.nh4.reader` |
| 版本 | **1.8.6**（versionCode 59） |
| 成品 | `ARKNIGHTS_RATZIEL_1.8.6.apk`（约 276 MB） |
| 内容 | 92 本《明日方舟》双语剧情（中/日/英）+ 桌面干员（Spine 桌宠）+ 管理员模式 |

## 技术形态

- **原生 Android**：单 Activity（`MainActivity extends Activity`）+ WebView，minSdk 24 / targetSdk 33。
  WebView 通过 `shouldInterceptRequest` 把 `https://appassets.androidplatform.net/<path>` 映射到 APK 的
  `assets/<path>`，所以页面里的 `fetch()` 正常可用。
- **前端**：`app/assets/` 下纯 HTML/CSS/JS（不需要构建工具），hash 路由：
  - `#/` 目录首页（`window.storyHome()`）
  - `#/s/<story>/<chapter>` 章节页（`window.storyPage()`）
  - `#/art`、`#/iconlib`（管理员）
- **桌宠**：pixi.js 7.4.3 + pixi-spine 4.0.6，Spine 模型（.skel/.atlas/.webp），
  动画：Default / Interact / Move / Relax / Sit / Sleep（部分皮肤有 Special）。
- **120Hz**：`MainActivity` 里请求最高刷新率（`preferredDisplayModeId` + 反射 `Window.setFrameRate(120f,0)`），
  桌宠移动用 `transform: translate3d(...)`（GPU 合成）+ 缓存坐标，不每帧读布局。
- **字体**：思源黑体 / 思源宋体子集打包为 woff2（`app/assets/fonts/shs-sans.woff2` 2.2 MB、`shs-serif.woff2` 0.37 MB），
  `@font-face` 名 `SHS Sans` / `SHS Serif`；正文用黑体、标题用宋体。

## 目录结构（app/assets）

```
app/
├─ AndroidManifest.xml
├─ java/com/nh4/reader/MainActivity.java   # WebView 容器 + 资源拦截 + 120Hz
├─ res/                                    # 图标、主题
└─ assets/
   ├─ index.html              # 主页面 + 全部 CSS + 内联脚本（开场动画、路由、主题、字号）
   ├─ story.js                # 目录/章节渲染、蒙版逻辑、管理员入口
   ├─ admin.js                # window.ADMIN_DATA（版本 + 版本日志）
   ├─ trans.js / data.js / iconlib/iconlib.js
   ├─ story/
   │   ├─ list.json           # 92 条：group / name / ch / lines / idx(故事序号) / im(图目录)
   │   ├─ s0.json … s91.json # 每本：name, imgdir, chapters[{t, items[[zh,ja,en,[imgs]]]}]
   │   ├─ img/<n>/*.webp      # 章节插图（WebP，q56）
   │   ├─ gcover/<gi>.webp    # 一级（分组）封面：组内第一本的头部特写 640×360（15 张）
   ├─ pet/
   │   ├─ pet.js              # 桌宠引擎（拖动/进出场/自由模式摇杆/语音/设置）
   │   ├─ manifest.js         # 11 个干员 × 皮肤
   │   ├─ models/<char>/<skin>/*.skel|.atlas|.webp
   │   ├─ avatars/*.png, skinthumbs/*.png
   ├─ voice/voice.js          # window.PET_VOICES[skinId].lines
   ├─ voice/c_/*.ogg          # 48kbps 单声道语音（按皮肤，6 句）
   ├─ voice/click.wav
   ├─ fonts/*.woff2
   ├─ iconlib/iconpackXX/NNNN.png   # 素材库图标（顶栏、分组、导航）
   ├─ icons/、art/、*skin.css
```

## 构建

```bash
python build_apk.py
```

- 需要 Android 工具链：JDK 17 / build-tools 34（aapt2、d8、zipalign、apksigner）/ platform-33 的 `android.jar`。
  默认目录 `D:\android-build\{jdk_tmp,bt_tmp,plat_tmp}`，可用环境变量 `ANDROID_BUILD_DIR` 改。
- 脚本自动：aapt2 compile/link → javac → d8 → 装 classes.dex → zipalign → apksigner（keystore 首次自动生成
  `build\nh4.jks`，alias nh4 / storepass android）。
- 产物：`dist/ARKNIGHTS_RATZIEL_1.8.6.apk`。

## 关键交互规则（改动前先看）

### 蒙版（日/英文遮挡）
- **默认 = 非蒙版**：章节渲染完 `.xmask` 全部带 `open`（文字直接可见）。
- **点按单条**：切换该条 `.xmask.open`。
- **长按 1.5 秒**：有揭开的 → 全部盖上；全盖 → 全部揭开。触摸走独立 `touch` 事件（500ms 曾改 1500ms），
  `pointerType==='touch'` 时 pointer 分支直接 return（避免双击触发）。
- **章节顶部「蒙版」按钮**：一键全开/全收。
- **人物设置 → 蒙版锁定**：`nh4_masklock`（localStorage）；锁定时 `html.masklocked`，`.xmask` 不可点且强制遮挡；
  图标 `iconlib/iconpack11/0002.png`（未锁）↔ `0003.png`（锁定）。

### 目录（两级）
- 一级 = 分组（15 个：主线剧情、泰拉奇谈、夏日律动、高塔迷影、薪火重燃、自海渊的一瞥、莱茵/哥伦比亚线、
  卡西米尔线、谢拉格线、叙拉古线、拉特兰线、炎国岁线、主线/插曲相关、故事集、活动剧情）；
  `gsec` 默认折叠，点 `ghead` 展开。
- 组封面 `gcover/<gi>.webp` = **组内第一本**（二级第一个）的插图，动漫人脸（lbpcascade_animeface）检测后裁 16:9，
  脸中心在画面 42% 高度，3 倍脸宽；没脸则取该本封面上部 16:9。**不得借用组内其它故事**。
- 二级故事卡片：`<img class="sthumb" src="story/<im>cover.webp">`，名字下面章数/行数。
- ⚠️ 故事序号 `idx` 与图片目录 `imgdir` **不是一一对应**（47 本不同）。`list.json` 里用 `im` 字段存 imgdir，
  取图/封面必须走 `im`，链接才用 `idx`。

### 管理员模式
- 首页底部 1cm 空白区 **6 连点 4 秒内** → 弹密码框 → **`114514`**。
- 状态存 **`sessionStorage.nh4_admin`**（每次重开 App 默认关闭）；启动时清掉旧版 `localStorage.nh4_admin` 残留。
- 管理员面板：版本日志、图标库、退出管理员模式。

### 桌宠
- 点互动球 `#petBall`：自由移动模式（`#joyLayer` `pointer-events:none`，文档级 `pointerdown` 接管；排除
  `.topbar/#sheet/#petPick` 以及「互动球半径+0.5cm」圆区；自由模式 body `touch-action:none`）。
- 移动：上下各 4cm 触发页面上/下滚动（`window.scrollBy`）；干员位置用 `transform` + `curX/curY` 缓存。
- 点击 10 次 4 秒内 → 必定 Special；闲置 10% Special / 45% 走动。
- 人物设置（顶栏 `#petSetBtn`，图标 iconpack10/0012.png）：11 个干员、皮肤/动作方块、速度、**干员显示开关**
  （`state.hidden`）、**蒙版锁定**。
- 人物设置打开：`#scrim` z95 / `#sheet` z96（压在桌宠 z70 之上），`.sheetcard` overscroll-contain。
- ⚠️ `.petfloat` 不要加 `contain: paint`（会裁掉 `top:-30px` 的互动球）。

## 资源来源 / 可复现脚本

| 资源 | 来源 | 脚本 |
|---|---|---|
| 剧情文本 + 插图 | EPUB（中上日下 / 中上英下）+ 3 本补自 GitHub ArknightsGameData / ArknightsAssets | `extract_stories.py`, `add_main_stories.py`, `sync_extra_assets.py` |
| 语音 | Ark-Voice（JP/CN）+ closure.wiki 语音 CDN（`https://assets.closure.wiki/v3/audio/sound_beta_2/voice/char_<id>/cn_001.mp3`） | `fill_closure_voices.py`, `fill_jp_voices.py`, `compress_voices.py` |
| 字体 | Noto Sans CJK SC + Source Han Serif CN → fonttools 子集 woff2 | `build_fonts.py` |
| 一级封面 | OpenCV 动漫人脸 → 16:9 头部特写 | `make_group_covers.py`（+ `lbpcascade_animeface.xml`） |
| 封面字校验 | PP-OCRv5（本地 onnxruntime）OCR 与标题比对，92 张 0 误配 | `ocr_covers.py` |
| 图片压缩 | 剧情 WebP q70→q64→q56；语音 48kbps 单声道 | `compress_round2/3/4.py`, `compress_voices.py` |

## 已知限制

- 3 本（丛林症结、直到大地变成一颗酸橙、昨日海）没有原始 cover，现用各自首图生成的 3:4 封面（图上无书名文字）。
- 这 3 本只有中文，缺日/英文与 CG。
- 隐德来希（4010_etlchi）、新约能天使（1041_angel2）日配在公开源里不存在（已从 closure.wiki 补 CN）。
- 叙拉古线等组的一级封面依赖人脸检测结果，换插图后需重跑 `make_group_covers.py`。

## 版本日志

见 `app/assets/admin.js` 的 `window.ADMIN_DATA.logs`（管理员模式下可看）。
