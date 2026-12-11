# FELISSIMO 500色彩色铅笔（第4代 TOKYO SEEDS）中日英完整色卡一览

## 📖 项目缘起
鄙人从小就被这套 500 色铅笔种草；长大后掌握了 LLM 的禁忌力量，终于决定圆梦，对全套色卡进行数字化整理与扩展。实际体验下来，Gemini 在文本梳理、文案与 UI 审美上明显更好（远超预期），本项目也成为了我的第一个 Gemini 实战成果。

## 🎨 收录内容
FELISSIMO（芬理希梦）500色彩色铅笔 · 第4代 TOKYO SEEDS 全 25 个主题、500 种颜色的非官方整理与简体中文精翻版（中日英对照）。  
- 👉 **[点击打开在线交互色卡](https://southwall-tester.github.io/felissimo-500-colors-v4-zh/)**  
- 也欢迎前往我制作的 color-atlas-zh 项目，一个多色池中文色彩图鉴与设计工作台 **[点击前往 color-atlas-zh](https://github.com/Southwall-Tester/color-atlas-zh)** 👈

## 在线交互功能亮点

- **统一智能搜索栏（支持中文自然语言 & 815 色词库模糊反查）**：同一个输入框自动识别——输关键词/色号（如 `樱桃`、`ROSE`、`155`）实时筛选主表；输 **RGB / HEX**（如 `241, 140, 75`、`#F18C4B`）、**中文颜色描述**（如 `偏灰的浅蓝绿`、`很深的暖酒红`、`带点奶味的淡橘色`）、或**意象模糊词**（如 `旧诗玫瑰`、`太妃奶糖`、`黑胶唱片`），自动匹配目标色并按相似度排序。
- **表格 / 画廊双视图 & 高清色卡导出**：支持表格与卡片画廊一键切换，每支颜色均可导出 1080×1440 高清色卡 PNG（含色块、No.、主题、中/日/英名与诗意长名）。
- **单表 CIEDE2000 视觉相似色排序**：采用贴合人眼感知的 CIEDE2000 色差算法，直接把全部 500 色按相似度从高到低排开（联动 25 个主题与常规/金属/荧光材质筛选），每行提供「左目标 / 右候选」对比色块、相似度百分比与 ΔE 值，点击色块或色值一键复制 HEX。
- **本地照片 / 截图取色（100% 浏览器本地处理）**：支持选择照片、拖拽图片，或在页面任意位置直接 **`Ctrl + V` 粘贴截图**；点击照片任意位置 3×3 像素柔化吸色，并自动提取 **6 个照片主色**一键匹配色名，照片全程不上传任何服务器。
- **315 条成对灵感色名库**：当输入颜色在官方 500 色中暂无极接近色（最高相似度 `< 85%`）时自动展开，从 [`data/inspiration_bank.json`](data/inspiration_bank.json) 按真实 HEX 精准匹配最接近的芬理希梦风成对简名与长名，支持「换一批灵感」与点击卡片一键复制。

## 全景预览（25 主题 × 20 色）

![FELISSIMO 500色彩色铅笔第4代全景预览](preview_500_colors.png)

## 文件下载与说明

| 文件 | 说明 |
| :--- | :--- |
| [`index.html`](index.html) / [`500色（第4世代）一覧_中日英整理版.html`](500色（第4世代）一覧_中日英整理版.html) | 交互式网页色卡，支持 **本地照片/截图吸色**、**RGB / HEX 相似色匹配排序**、实时搜索与一键复制 HEX |
| [`500色（第4世代）一覧_中日英整理版.xlsx`](500色（第4世代）一覧_中日英整理版.xlsx) | Excel 工作簿（含真实单元格颜色色块、25 个主题汇总页及说明出处页） |
| [`500色（第4世代）一覧_中日英整理版.csv`](500色（第4世代）一覧_中日英整理版.csv) | UTF-8 with BOM 纯文本数据表，便于导入 Notion、飞书或程序处理 |
| [`500色（第4世代）一覧_中日英整理版.md`](500色（第4世代）一覧_中日英整理版.md) | 按 25 个主题分节排版的纯 Markdown 文档 |
| [`data/colors_500.json`](data/colors_500.json) | 500 色完整结构化 JSON 数据库（含色号、主题、HEX、中/日/英名与备注） |
| [`data/inspiration_bank.json`](data/inspiration_bank.json) | 315 条全色域芬理希梦风成对灵感色名库 JSON（含真实 HEX 锚点） |

> **说明**
> - 铅笔笔身上仅刻印有英文名称，日文名称引自官方 Instagram（简名）与产品随附信息卡 / 官方网站（长名）。
> - No.19 与 No.457 的日文长名在官方网站上句末带有句号「。」，实体随附信息卡上不带；本表按实体信息卡样式统一不带句末句号。
> - 本仓库为非官方整理与中文翻译，原色名版权归 FELISSIMO 所有。

## 25 个主题快速导航

| 序号 | 中文主题 | 英文主题 | 色号范围 | 材质说明 |
| :---: | :--- | :--- | :---: | :--- |
| 01 | [**韶春**](#theme-01) | `Spring` | No.1–20 | 常规色 |
| 02 | [**旅心**](#theme-02) | `Wanderlust` | No.21–40 | 常规色 |
| 03 | [**欢趣**](#theme-03) | `Fun` | No.41–60 | 常规色 |
| 04 | [**盛夏**](#theme-04) | `Summer` | No.61–80 | 常规色 |
| 05 | [**都会**](#theme-05) | `URBAN` | No.81–100 | 常规色 |
| 06 | [**画室**](#theme-06) | `Atelier` | No.101–120 | 常规色 |
| 07 | [**金秋**](#theme-07) | `Autumn` | No.121–140 | 常规色 |
| 08 | [**爱恋**](#theme-08) | `Love` | No.141–160 | 常规色 |
| 09 | [**清晨**](#theme-09) | `MORNING` | No.161–180 | 常规色 |
| 10 | [**暖冬**](#theme-10) | `HAPPY WINTER` | No.181–200 | 常规色 |
| 11 | [**甜点**](#theme-11) | `SWEETS` | No.201–220 | 常规色 |
| 12 | [**鲜果**](#theme-12) | `FRUITFUL` | No.221–240 | 常规色 |
| 13 | [**心绪**](#theme-13) | `MOOD` | No.241–260 | 常规色 |
| 14 | [**南国**](#theme-14) | `TROPICAL` | No.261–280 | 常规色 |
| 15 | [**栖居**](#theme-15) | `HOME` | No.281–300 | 常规色 |
| 16 | [**森林**](#theme-16) | `FOREST` | No.301–320 | 常规色 |
| 17 | [**洗练**](#theme-17) | `SOPHISTICATED` | No.321–340 | 常规色 |
| 18 | [**暮色**](#theme-18) | `EVENING` | No.341–360 | 常规色 |
| 19 | [**至福**](#theme-19) | `BLISS` | No.361–380 | 常规色 |
| 20 | [**雅致**](#theme-20) | `GRACE` | No.381–400 | 常规色 |
| 21 | [**安恬**](#theme-21) | `COMFORT` | No.401–420 | 常规色 |
| 22 | [**静谧**](#theme-22) | `SERENITY` | No.421–440 | 常规色 |
| 23 | [**午夜**](#theme-23) | `MIDNIGHT` | No.441–460 | 常规色 |
| 24 | [**派对**](#theme-24) | `PARTY` | No.461–480 | 荧光色×20 |
| 25 | [**星辉**](#theme-25) | `STARLIGHT` | No.481–500 | 金属色×20 |

## 完整 500 色对照表

<h3 id="theme-01">01. 韶春（Spring）｜No.1–20</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 1 | <img src="swatches/001.svg" width="38" height="18" alt="#EF787E"> | `#EF787E` | RUBY PAPAYA | **木瓜红宝石** | パパイヤ・ルビー | 汁水欲滴的木瓜红宝石色 | 果汁したたるパパイヤのルビー色 |  |
| 2 | <img src="swatches/002.svg" width="38" height="18" alt="#F18C4A"> | `#F18C4A` | LADY MARMALADE | **淑女柑橘酱** | レディ・マーマレード | 她的拿手好菜，淑女柑橘酱色 | 彼女のお得意のレシピ レディ・マーマレード色 |  |
| 3 | <img src="swatches/003.svg" width="38" height="18" alt="#F2E53D"> | `#F2E53D` | SUNNY GERBERA | **暖阳非洲菊** | お日さまみたいなガーベラ | 花坛主角，小太阳般的非洲菊色 | 花壇の主役 お日さまみたいなガーベラの色 |  |
| 4 | <img src="swatches/004.svg" width="38" height="18" alt="#EBEA9B"> | `#EBEA9B` | MY BUTTERCUP | **我的毛茛花** | 私のキンポウゲ | 我的毛茛花苞色 | 私のキンポウゲのつぼみ色 |  |
| 5 | <img src="swatches/005.svg" width="38" height="18" alt="#C6D900"> | `#C6D900` | NEON DARE | **霓虹挑战** | ネオンの挑戦 | 初试锋芒的霓虹亮色 | ネオンの初陣の色 |  |
| 6 | <img src="swatches/006.svg" width="38" height="18" alt="#D4E499"> | `#D4E499` | TANGY FRESHNESS | **微辣鲜爽** | ピリカラ・フレッシュ | 微微辛辣，却清新鲜爽色 | ピリリと辛いがフレッシュな色 |  |
| 7 | <img src="swatches/007.svg" width="38" height="18" alt="#60A155"> | `#60A155` | LILYPAD DREAM | **极乐好梦** | 極楽の夢 | 极乐幻梦之色 | 極楽の夢の色 |  |
| 8 | <img src="swatches/008.svg" width="38" height="18" alt="#51D0A7"> | `#51D0A7` | CATERPILLAR COOL | **时髦小青虫** | 伊達青虫 | 爱打扮的小青虫色 | 伊達青虫の色 |  |
| 9 | <img src="swatches/009.svg" width="38" height="18" alt="#62B2A1"> | `#62B2A1` | MORNING TIDE | **晨潮** | 朝の潮 | 晨潮涨落色 | 朝の満ち欠け色 |  |
| 10 | <img src="swatches/010.svg" width="38" height="18" alt="#5FD0C1"> | `#5FD0C1` | COOL ALOE | **沁凉芦荟** | クールなアロエ | 凉丝丝的芦荟色 | ひんやりとしたアロエ色 |  |
| 11 | <img src="swatches/011.svg" width="38" height="18" alt="#97C8E0"> | `#97C8E0` | CLEAR WASH | **清透晾衣** | 透き通った洗濯物 | 晾晒床单的清爽晨色 | シーツを干す朝の色 |  |
| 12 | <img src="swatches/012.svg" width="38" height="18" alt="#69A8CF"> | `#69A8CF` | ROYAL FLUSH | **王室圣水** | 王家の聖水 | 高贵王室圣水之色 | 高貴な王家の聖水の色 |  |
| 13 | <img src="swatches/013.svg" width="38" height="18" alt="#7F63B8"> | `#7F63B8` | HYDRANGEA SCENT | **绣球花香水** | アジサイの香水 | 春日初绽的绣球花香水色 | 春咲きアジサイの香水色 |  |
| 14 | <img src="swatches/014.svg" width="38" height="18" alt="#E486C1"> | `#E486C1` | FUCHSIA FLORA | **南美花神** | 南米の花の女神 | 南美花之女神的芭蕾舞女色 | 南米の花の女神のバレリーナ色 |  |
| 15 | <img src="swatches/015.svg" width="38" height="18" alt="#FEABCB"> | `#FEABCB` | CANDY CLOUD | **糖果云朵** | キャンディの雲 | 盼着女儿节的彩米糖云朵色 | 待ち遠しい雛あられの雲の色 |  |
| 16 | <img src="swatches/016.svg" width="38" height="18" alt="#ECB5D3"> | `#ECB5D3` | COOLWATER ROSE | **梦幻蓝玫瑰** | 幻の青バラ | 梦幻蓝玫瑰的花瓣色 | 幻の青バラの花びらの色 |  |
| 17 | <img src="swatches/017.svg" width="38" height="18" alt="#B59BA6"> | `#B59BA6` | PLUM SYRUP | **李子糖浆** | プラム・シロップ | 阿姨最爱的那件薄外套色 | おばちゃんのお気に入りの羽織ものの色 |  |
| 18 | <img src="swatches/018.svg" width="38" height="18" alt="#CB7B5C"> | `#CB7B5C` | BABY SPARROW | **初生雏雀** | すずめの赤ん坊 | 刚出窝的小麻雀色 | ほやほやのすずめ色 |  |
| 19 | <img src="swatches/019.svg" width="38" height="18" alt="#EDA682"> | `#EDA682` | APRICOT SQUEEZE | **甜杏果汁** | あんずの果汁 | 可爱到让人想一口吃掉、那个孩子脸颊般的杏子色 | 食べちゃいたいくらい あのこのほっぺはあんず色 |  |
| 20 | <img src="swatches/020.svg" width="38" height="18" alt="#F6DB96"> | `#F6DB96` | FLAXEN FLOWERS | **亚麻色花束** | 亜麻色の花束 | 少女花冠的亚麻色 | 少女の花かんむりの亜麻色 |  |

<h3 id="theme-02">02. 旅心（Wanderlust）｜No.21–40</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 21 | <img src="swatches/021.svg" width="38" height="18" alt="#994E3C"> | `#994E3C` | TERRACOTTA TERRACE | **赤陶露台** | 素焼きのテラス | 赤着脚伫立的赤陶露台色 | 素足でたたずむテラコッタのテラス色 |  |
| 22 | <img src="swatches/022.svg" width="38" height="18" alt="#CC6565"> | `#CC6565` | SANGRIA SAVOUR | **桑格利亚的诱惑** | サングリアの誘惑 | 感谢第一个往红酒里加橙子的人，干杯！色 | 赤ワインにオレンジを入れた人に感謝して乾杯！ 色 |  |
| 23 | <img src="swatches/023.svg" width="38" height="18" alt="#EB7D6B"> | `#EB7D6B` | SWEET ENCHILADA | **甜蜜墨西哥恩乞拉达卷饼** | 甘いエンチラーダ | 辣中带甜！墨西哥恩乞拉达卷饼色 | 辛いが甘い！ エンチラーダの色 |  |
| 24 | <img src="swatches/024.svg" width="38" height="18" alt="#FE9F8C"> | `#FE9F8C` | PROVENCE PEACH | **普罗旺斯蜜桃** | プロヴァンスの桃 | 熟过了头的普罗旺斯蜜桃色 | 熟れすぎたプロヴァンスの桃の色 |  |
| 25 | <img src="swatches/025.svg" width="38" height="18" alt="#FFA119"> | `#FFA119` | DESERT HEATWAVE | **沙漠热浪** | 砂漠の熱波 | 灼热沙漠里的海市蜃楼色 | 灼熱の砂漠の蜃気楼の色 |  |
| 26 | <img src="swatches/026.svg" width="38" height="18" alt="#FFC179"> | `#FFC179` | MOROCCAN MELT | **摩洛哥的炽热视线** | モロッコの熱視線 | 令人倾心的摩洛哥之色 | 心奪われるモロッコの色 |  |
| 27 | <img src="swatches/027.svg" width="38" height="18" alt="#FCB864"> | `#FCB864` | BOULEVARD SUNSCREAM | **烈日大街** | 熱い日差しの大通り | 烫得能煎荷包蛋的炎炎大街色 | 目玉焼きも焼けそうな熱い大通り色 |  |
| 28 | <img src="swatches/028.svg" width="38" height="18" alt="#58942D"> | `#58942D` | TUSCAN LANDSCAPE | **憧憬托斯卡纳** | 憧れのトスカーナ | 飞机降落前望见的托斯卡纳丘陵色 | 着陸前の飛行機から見えるトスカーナの丘の色 |  |
| 29 | <img src="swatches/029.svg" width="38" height="18" alt="#009D5F"> | `#009D5F` | OKTOBERFEST ODE | **啤酒节赞歌** | オクトーバーフェストの賛歌 | 森林啤酒节的歌声色 | 森のビール祭りの歌声色 |  |
| 30 | <img src="swatches/030.svg" width="38" height="18" alt="#5BAE86"> | `#5BAE86` | RIO DE REAL | **素颜里约** | 素顔のリオ | 素颜里约的足球场色 | 素顔のリオのサッカーフィールドの色 |  |
| 31 | <img src="swatches/031.svg" width="38" height="18" alt="#A2DCA7"> | `#A2DCA7` | BEACH PARTY | **沙滩派对** | 砂浜のパーティー | 沙滩派对上的薄荷莫吉托色 | ビーチパーティーのミントモヒートの色 |  |
| 32 | <img src="swatches/032.svg" width="38" height="18" alt="#64D4C5"> | `#64D4C5` | ICELAND STEAM | **冰岛蒸汽** | アイスランドの蒸気 | 蓝湖露天温泉色 | ブルーラグーンの露天風呂の色 |  |
| 33 | <img src="swatches/033.svg" width="38" height="18" alt="#B3D8D3"> | `#B3D8D3` | BALEARIC BATHING | **巴利阿里沐浴** | バレアスの沐浴 | 巴利阿里群岛的疗愈色 | バレアリック諸島のヒーリング色 |  |
| 34 | <img src="swatches/034.svg" width="38" height="18" alt="#43AFD5"> | `#43AFD5` | UNTARNISHED TASMAN | **晴朗塔斯曼海** | 晴れ渡るタスマン海 | 万里晴空下的塔斯曼海色 | 晴れ渡るタスマンの海の色 |  |
| 35 | <img src="swatches/035.svg" width="38" height="18" alt="#B2A3D7"> | `#B2A3D7` | DUBAI HAZE | **薄雾迪拜** | かすむドバイの街 | 迪拜街头的晨雾色 | ドバイの街の朝もやの色 |  |
| 36 | <img src="swatches/036.svg" width="38" height="18" alt="#8B4FA8"> | `#8B4FA8` | BARCELONA BEWITCHED | **魅惑巴塞罗那** | 魅惑のバルセロナ | 魔法笼罩的巴塞罗那之色 | 魔法をかけられた街バルセロナの色 |  |
| 37 | <img src="swatches/037.svg" width="38" height="18" alt="#B63C64"> | `#B63C64` | MIAMI MUDDLE | **迷乱迈阿密** | マイアミの混乱 | 黄昏迈阿密的恍惚朦胧色 | 夕暮れのマイアミのぼんやり色 |  |
| 38 | <img src="swatches/038.svg" width="38" height="18" alt="#B27293"> | `#B27293` | TULUM BOUGAINVILLEA | **图卢姆的三角梅** | トゥルムのブーゲンビリア | 诉说古图卢姆往事的三角梅色 | 古代トゥルムの語り部のブーゲンビリア色 |  |
| 39 | <img src="swatches/039.svg" width="38" height="18" alt="#91999A"> | `#91999A` | NORDIC DUSK | **北欧黄昏** | 北欧の夕暮れ | 白夜之国的黄昏色 | 白夜の国の夕暮れ色 |  |
| 40 | <img src="swatches/040.svg" width="38" height="18" alt="#B2B2B3"> | `#B2B2B3` | MAYAN RUINS | **古玛雅的记忆** | 古代マヤの記憶 | 镌刻着玛雅人寄语的石碑色 | マヤ人のことづてを刻む石碑色 |  |

<h3 id="theme-03">03. 欢趣（Fun）｜No.41–60</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 41 | <img src="swatches/041.svg" width="38" height="18" alt="#F672B3"> | `#F672B3` | MISS MANICURE | **美甲小姐** | マニキュアさん | 约会前夜的指甲色 | デート前夜のつめの色 |  |
| 42 | <img src="swatches/042.svg" width="38" height="18" alt="#EA616D"> | `#EA616D` | NEW BIKE | **崭新单车** | まっさらな自転車 | 崭新的邮差单车色 | まっさらな郵便配達の自転車の色 |  |
| 43 | <img src="swatches/043.svg" width="38" height="18" alt="#F17571"> | `#F17571` | SATURDAY SPORT | **周六运动日** | 土曜日はスポーツを | 周末运动后的双颊红晕色 | 週末スポーツの紅潮色 |  |
| 44 | <img src="swatches/044.svg" width="38" height="18" alt="#EE7642"> | `#EE7642` | BEACH WALK | **海滩漫步** | ビーチのお散歩 | 海滩漫步晒出的日晒色 | ビーチウォークの日焼け色 |  |
| 45 | <img src="swatches/045.svg" width="38" height="18" alt="#FFB956"> | `#FFB956` | SUNSHINE SWIMS | **沐光畅游** | 光を浴びて泳ぐ | 自由潜水时的水下光线色 | 素潜りの水中光線色 |  |
| 46 | <img src="swatches/046.svg" width="38" height="18" alt="#F6DE30"> | `#F6DE30` | JOLLY GRAND | **快乐满分** | すっごい楽しさ | “能遇见你真是太开心啦！”色 | あなたに出会えて本当にうれしい！ っていう色 |  |
| 47 | <img src="swatches/047.svg" width="38" height="18" alt="#94CA23"> | `#94CA23` | HULA HOOPS | **转圈呼啦圈** | くるくるフラフープ | 公园里赤脚转呀转的呼啦圈色 | 公園ではだしでくるくるフラフープの色 |  |
| 48 | <img src="swatches/048.svg" width="38" height="18" alt="#8AC900"> | `#8AC900` | TREEHUT HIDEOUT | **树上秘密基地** | 木の上の隠れ家 | 汤姆·索亚式的树上秘密基地色 | トムソーヤみたいな木の上の隠れ家の色 |  |
| 49 | <img src="swatches/049.svg" width="38" height="18" alt="#C6DF27"> | `#C6DF27` | HIGH SPIRITS | **意气风发！** | 意気揚々！ | 状态绝佳！心情大好色 | 絶好調！ 上機嫌色 |  |
| 50 | <img src="swatches/050.svg" width="38" height="18" alt="#D0DB00"> | `#D0DB00` | SPORTS DRINK | **润喉运动饮料** | のどうるおすスポーツドリンク | 维他命满满的运动饮料色 | ビタミンたっぷりのスポーツドリンク色 |  |
| 51 | <img src="swatches/051.svg" width="38" height="18" alt="#266FAA"> | `#266FAA` | WATER SKI WAKE | **踏浪滑水** | ウォータースキーで立ち上がる | 滑水，出发！色 | ウォータースキー 出発！ 色 |  |
| 52 | <img src="swatches/052.svg" width="38" height="18" alt="#269BDB"> | `#269BDB` | MOUNTAIN RUN | **奔向晴山** | 晴れた山を駆ける | 越野跑时仰望的天空色 | トレイルランで見上げた空の色 |  |
| 53 | <img src="swatches/053.svg" width="38" height="18" alt="#2DADCF"> | `#2DADCF` | SKY DIVE | **空中跳伞** | 天空のダイビング | 初体验！纵身跃入晴空的跳伞色 | 初体験！ 晴れた空のダイビング色 |  |
| 54 | <img src="swatches/054.svg" width="38" height="18" alt="#66A6CB"> | `#66A6CB` | ATHLETICS DAY | **体育之日** | 体育の日 | 盼了又盼的运动会色 | 待ちに待った運動会の色 |  |
| 55 | <img src="swatches/055.svg" width="38" height="18" alt="#9C8BD3"> | `#9C8BD3` | WISTERIA WILLOW | **摇曳垂藤** | なびくしだれ藤 | 舞妓发间的紫藤花簪色 | 舞妓はんの藤のかんざし色 |  |
| 56 | <img src="swatches/056.svg" width="38" height="18" alt="#A59AD0"> | `#A59AD0` | FERRIS WHEEL | **童话摩天轮** | おとぎの観覧車 | 童话国度的摩天轮色 | おとぎの国の観覧車の色 |  |
| 57 | <img src="swatches/057.svg" width="38" height="18" alt="#FFA1AA"> | `#FFA1AA` | PRETTY PIGGY | **可爱小猪** | 可愛い子ブタ | 等不及打开的小猪存钱罐色 | 開けるのが楽しみ 小ブタの貯金箱の色 |  |
| 58 | <img src="swatches/058.svg" width="38" height="18" alt="#FFB9D5"> | `#FFB9D5` | PRINCESS DIARIES | **公主日记** | お姫さまの日記 | 爱做美梦的公主秘密日记色 | 夢見るお姫さまの秘密の日記色 |  |
| 59 | <img src="swatches/059.svg" width="38" height="18" alt="#E9E9E9"> | `#E9E9E9` | SOCCER BALL | **耀眼足球** | まぶしいサッカーボール | 正式比赛开球时的紧张之色 | 公式戦キックオフの緊張の色 |  |
| 60 | <img src="swatches/060.svg" width="38" height="18" alt="#A7A7A7"> | `#A7A7A7` | STREET RIDE | **街头飞驰** | ストリートでとばそう | 街头飞驰的摩托车色 | ストリートを疾走するバイクの色 |  |

<h3 id="theme-04">04. 盛夏（Summer）｜No.61–80</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 61 | <img src="swatches/061.svg" width="38" height="18" alt="#3DB3DA"> | `#3DB3DA` | TIDAL SOLSTICE | **巨浪之巅** | 高波の頂点 | 时值夏至，巨浪顶端之色 | 暦は夏至、高波の頂点の色 |  |
| 62 | <img src="swatches/062.svg" width="38" height="18" alt="#499FD7"> | `#499FD7` | SANDY SUNDAY | **珊迪的星期天** | サンディちゃんの日曜日 | 小珊迪的星期天色 | サンディーちゃんの日曜色 |  |
| 63 | <img src="swatches/063.svg" width="38" height="18" alt="#008BD7"> | `#008BD7` | SAPPHIRE SURGE | **蓝宝石巨浪** | サファイアの大波 | 真想亲眼看看，蓝宝石般翻涌的巨浪色 | 見てみたい サファイアみたいな大波のうねり色 |  |
| 64 | <img src="swatches/064.svg" width="38" height="18" alt="#0060BA"> | `#0060BA` | CERULEAN HORIZON | **绀碧海平线** | 紺碧の水平線 | 绀碧海平线色 | 紺碧の水平線色 |  |
| 65 | <img src="swatches/065.svg" width="38" height="18" alt="#005DB2"> | `#005DB2` | BLAZING AZURE | **盛夏晴空** | 真夏の青空 | 灼人的盛夏晴空色 | 焼けつく真夏の青空の色 |  |
| 66 | <img src="swatches/066.svg" width="38" height="18" alt="#00656E"> | `#00656E` | MAJESTIC MARINE | **神秘之海** | 神秘の海 | 水深两千米，深海鱼的神秘之海色 | 水深2000メートル 深海魚の神秘の海色 |  |
| 67 | <img src="swatches/067.svg" width="38" height="18" alt="#00A18E"> | `#00A18E` | CASTAWAY HARBOR | **沉船静港** | 難破船の静かな港 | 时光遗落之物，沉船静卧的港湾色 | 時の忘れ物 難破船の静かな港の色 |  |
| 68 | <img src="swatches/068.svg" width="38" height="18" alt="#3BAE8C"> | `#3BAE8C` | BEACHSIDE PALM | **海滩青椰** | ビーチの若いヤシの実 | 海滩上亭亭玉立的椰子树色 | すらりと伸びたビーチのヤシの木色 |  |
| 69 | <img src="swatches/069.svg" width="38" height="18" alt="#87C4BF"> | `#87C4BF` | SURF'S UP | **好浪来啦！** | 波がきた！ | 好兆头的海浪来啦！色 | 幸先のいい波が来た！ の色 |  |
| 70 | <img src="swatches/070.svg" width="38" height="18" alt="#4ED1C5"> | `#4ED1C5` | SPARKLING BUBBLES | **璀璨气泡** | スパークリング・バブル | 浪花边缘的香槟鸡尾酒色 | 波打ち際のシャンパンカクテルの色 |  |
| 71 | <img src="swatches/071.svg" width="38" height="18" alt="#70CC4F"> | `#70CC4F` | BRILLIANT BOTANICA | **璀璨草木** | 鮮やかに輝く植物 | “光合作用可是我们的拿手好戏♪”色 | 私たち、光合成が得意技♪ の色 |  |
| 72 | <img src="swatches/072.svg" width="38" height="18" alt="#A7DD5F"> | `#A7DD5F` | KIWI KEEN | **奇异果洞察力** | キウイの洞察力 | 奇异果的洞察力之色 | キウイの洞察力の色 |  |
| 73 | <img src="swatches/073.svg" width="38" height="18" alt="#EAEE49"> | `#EAEE49` | CREAMING SODA | **奶油苏打** | クリーミングソーダ | 泳池边的人气王，冰淇淋苏打色 | プールサイドの人気もの クリームソーダの色 |  |
| 74 | <img src="swatches/074.svg" width="38" height="18" alt="#F0E522"> | `#F0E522` | PLAYFUL PINA | **俏皮菠萝** | おちゃめなパイナップル | 调皮捣蛋的小菠萝色 | おちゃめなおてんばパイナップルの色 |  |
| 75 | <img src="swatches/075.svg" width="38" height="18" alt="#FFBF61"> | `#FFBF61` | SALTY BLONDE | **酷飒金发女孩** | キレてるブロンド娘 | 飒爽惹眼的小麦肌金发少女色 | キレキレのサンタンブロンド娘色 |  |
| 76 | <img src="swatches/076.svg" width="38" height="18" alt="#FFB84A"> | `#FFB84A` | PICNIC HEAT | **欢腾野餐** | 盛り上がるピクニック | 夏日野餐热闹非凡！色 | 夏のピクニックは大盛り上がり！ 色 |  |
| 77 | <img src="swatches/077.svg" width="38" height="18" alt="#E2A27C"> | `#E2A27C` | TOASTY AFTERNOONS | **焦香吐司午后** | こんがりトースト・アフタヌーン | 烤吐司焦香诱人，心也跟着焦灼的午后色 | こんがりトースト 胸もこがれる午後の色 |  |
| 78 | <img src="swatches/078.svg" width="38" height="18" alt="#D28367"> | `#D28367` | SEASHELL STORY | **贝壳物语** | 貝殻物語 | 海滨贝壳物语色 | 渚の貝殻物語の色 |  |
| 79 | <img src="swatches/079.svg" width="38" height="18" alt="#FF8800"> | `#FF8800` | BURNING SUNSET | **燃烧晚霞** | 燃えるような夕焼け空 | 火鸟展翅铺满天空的晚霞色 | 空いっぱい羽根を広げた火の鳥の夕焼け色 |  |
| 80 | <img src="swatches/080.svg" width="38" height="18" alt="#EC603E"> | `#EC603E` | SHRIMP TACO | **鲜虾塔可卷** | エビのタコス | 超辣！墨西哥鲜虾塔可卷色 | 激辛！ シュリンプタコス色 |  |

<h3 id="theme-05">05. 都会（URBAN）｜No.81–100</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 81 | <img src="swatches/081.svg" width="38" height="18" alt="#D13539"> | `#D13539` | BIG APPLE | **纽约** | ニューヨーク | 人称“大苹果”的纽约色 | その街はビッグアップル・ニューヨーク色 |  |
| 82 | <img src="swatches/082.svg" width="38" height="18" alt="#FD7A07"> | `#FD7A07` | METRO STOP | **橙线地铁站** | オレンジメトロの駅 | 终点站的橙色地铁色 | 終着駅のオレンジメトロ色 |  |
| 83 | <img src="swatches/083.svg" width="38" height="18" alt="#D3A800"> | `#D3A800` | INNER CITY SUNSET | **老街晚霞** | 下町の夕焼け | 令人怀念的老街晚霞色 | なつかしい下町の夕焼け小焼け色 |  |
| 84 | <img src="swatches/084.svg" width="38" height="18" alt="#FCB614"> | `#FCB614` | RUBBER DUCKIE | **橡皮小鸭** | ゴムのあひる | 浴缸里浮着泡澡的小黄鸭色 | バスタブでプカプカ入浴中のアヒル色 |  |
| 85 | <img src="swatches/085.svg" width="38" height="18" alt="#F6E000"> | `#F6E000` | TAXI RIDE | **出租车漫游** | タクシーライド | 出租车飞驰、融入陌生街景之色 | タクシーが快走 知らない街に溶ける色 |  |
| 86 | <img src="swatches/086.svg" width="38" height="18" alt="#F4E300"> | `#F4E300` | LEMON SOUFFLE | **柠檬舒芙蕾** | レモンスフレ | 蓬松微酸的柠檬舒芙蕾色 | ふわっと酸っぱいレモン風味のスフレ色 |  |
| 87 | <img src="swatches/087.svg" width="38" height="18" alt="#F0747F"> | `#F0747F` | SCARLET POUT | **撅嘴索吻** | 緋色の唇を突き出した顔 | “要亲亲吗？”摆出那种表情可无法让人拒绝呀色 | 「キスする？」そんな顔しちゃ断れない の色 |  |
| 88 | <img src="swatches/088.svg" width="38" height="18" alt="#EF6E96"> | `#EF6E96` | COSMOPOLITAN CRUSH | **大都会之恋** | コスモポリタンの恋 | 大都会暗藏心底的恋情之色 | コスモポリタンの秘めた恋の色 |  |
| 89 | <img src="swatches/089.svg" width="38" height="18" alt="#BA47C1"> | `#BA47C1` | CALIFORNIAN SUNSET | **加州夕阳** | カリフォルニアの夕日 | 映红加州女孩脸颊的夕阳色 | ロコガールのほほを照らすカリフォルニアの夕陽色 |  |
| 90 | <img src="swatches/090.svg" width="38" height="18" alt="#8C63BA"> | `#8C63BA` | EXOTIC EYESHADOW | **异域眼影** | エキゾティックなアイシャドウ | 她低眉垂眸的模样烙在心底……色 | 彼女の伏し目が焼きついて…… の色 |  |
| 91 | <img src="swatches/091.svg" width="38" height="18" alt="#4C327A"> | `#4C327A` | PURPLE SAPPHIRE | **紫色蓝宝石** | 紫のサファイア | 兼具知性与品格的紫色蓝宝石色 | 知性と品性をそなえたパープルサファイア色 |  |
| 92 | <img src="swatches/092.svg" width="38" height="18" alt="#616CC3"> | `#616CC3` | HIGH RISE | **摩天楼天空** | 高層ビル群の空 | 玻璃大厦直刺云霄的天空色 | ガラスのビル群が突き抜ける空の色 |  |
| 93 | <img src="swatches/093.svg" width="38" height="18" alt="#32659D"> | `#32659D` | DOUBLE DENIM | **全套牛仔穿搭** | ダブルデニムコーデ | 靠谱水管工的全套牛仔色 | 頼りになる配管工のダブルデニム色 |  |
| 94 | <img src="swatches/094.svg" width="38" height="18" alt="#50AEDC"> | `#50AEDC` | CITY COOL | **酷感都市** | クールな街 | 酷感都市东京色 | クールな街 TOKYO色 |  |
| 95 | <img src="swatches/095.svg" width="38" height="18" alt="#009FB3"> | `#009FB3` | WINDOW GLASS | **窗玻璃** | 窓のガラス | 雨滴划过的窗玻璃色 | 雨のしずくが走る窓ガラス色 |  |
| 96 | <img src="swatches/096.svg" width="38" height="18" alt="#00967E"> | `#00967E` | TERRARIUM GALORE | **繁茂生态瓶** | 豊富なテラリウム | 生态瓶里的小宇宙色 | テラリウムの小宇宙の色 |  |
| 97 | <img src="swatches/097.svg" width="38" height="18" alt="#67D587"> | `#67D587` | BREAKFAST GREEN | **早餐绿叶** | 朝食の葉物 | 早餐的新鲜绿叶沙拉色 | 朝食のフレッシュリーフサラダ色 |  |
| 98 | <img src="swatches/098.svg" width="38" height="18" alt="#9DD029"> | `#9DD029` | COCKTAIL HOUR | **鸡尾酒时光** | カクテルアワー | 下班后六点的鸡尾酒时光色 | アフター６のカクテルアワー色 |  |
| 99 | <img src="swatches/099.svg" width="38" height="18" alt="#9C9086"> | `#9C9086` | ART SHOW | **艺术展** | アートの展示 | 现代艺术美术馆色 | モダンアートの美術館色 |  |
| 100 | <img src="swatches/100.svg" width="38" height="18" alt="#696D74"> | `#696D74` | DOWNTOWN LOFT | **市中心阁楼** | ダウンタウンの屋根裏 | 市中心阁楼工作室色 | ダウンタウンの屋根裏工作室の色 |  |

<h3 id="theme-06">06. 画室（Atelier）｜No.101–120</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 101 | <img src="swatches/101.svg" width="38" height="18" alt="#FA7B15"> | `#FA7B15` | PREP 'N PRIME | **事前备料** | 下準備 | 熬制柑橘酱前的备料色 | マーマレードの下準備の色 |  |
| 102 | <img src="swatches/102.svg" width="38" height="18" alt="#EF753D"> | `#EF753D` | WINDOW RAYS | **窗边流光** | 窓からの光 | 夕阳斜照的窗棂色 | 西日が差し込む窓の色 |  |
| 103 | <img src="swatches/103.svg" width="38" height="18" alt="#FFAC53"> | `#FFAC53` | STUDIO SUNLIGHT | **画室阳光** | スタジオの陽光 | 阁楼画室的明媚阳光色 | 屋根裏部屋のサンライトの色 |  |
| 104 | <img src="swatches/104.svg" width="38" height="18" alt="#E0A266"> | `#E0A266` | PAINTER'S EASEL | **画家画架** | 画家のイーゼル | 沾满干涸颜料的旧画架色 | 絵の具がこびりつく古びたイーゼルの色 |  |
| 105 | <img src="swatches/105.svg" width="38" height="18" alt="#E3B093"> | `#E3B093` | BLUSH DUST | **腮红散粉** | チークの粉 | 想必是雷诺阿钟爱的颜色 | おそらく ルノアールの好きな色 |  |
| 106 | <img src="swatches/106.svg" width="38" height="18" alt="#F4D580"> | `#F4D580` | SHARPENED PENCIL | **削尖铅笔** | とんがった鉛筆 | 削得尖尖、等待登场的铅笔色 | 出番待ちのとんがったえんぴつの色 |  |
| 107 | <img src="swatches/107.svg" width="38" height="18" alt="#DFE59D"> | `#DFE59D` | TAFFETA SEAM | **塔夫绸缝线** | タフタの縫い目 | 真丝塔夫绸礼服的缝线色 | シルクタフタのドレスの縫い目色 |  |
| 108 | <img src="swatches/108.svg" width="38" height="18" alt="#67ABD7"> | `#67ABD7` | FRENCH WASH | **法式水洗** | フレンチ・ウォッシュ | 法式水洗牛仔裤色 | フレンチウォッシュのジーンズの色 |  |
| 109 | <img src="swatches/109.svg" width="38" height="18" alt="#0088BE"> | `#0088BE` | ARTIST'S APRON | **艺术家围裙** | アーティストのエプロン | 让人干劲十足的全新艺术家围裙色 | やる気が出る おろしたてのアーティストエプロン色 |  |
| 110 | <img src="swatches/110.svg" width="38" height="18" alt="#5286AA"> | `#5286AA` | DRAFTSMAN'S SKETCH | **制图师速写** | 製図技師のスケッチ | 素描高手的速写本封面色 | デッサン上手さんのスケッチブックの表紙色 |  |
| 111 | <img src="swatches/111.svg" width="38" height="18" alt="#D07A6E"> | `#D07A6E` | SPLENDID SPLATTER | **飞溅星芒** | 跳ね飛ぶきらら | 不小心溅出的草莓果酱色 | ストロベリーのジャムはね色 |  |
| 112 | <img src="swatches/112.svg" width="38" height="18" alt="#CF806D"> | `#CF806D` | TOP COAT | **封层顶涂** | トップ・コート | 让人兴致高涨的最后一道收尾色 | テンション高まる最後の仕上げ色 |  |
| 113 | <img src="swatches/113.svg" width="38" height="18" alt="#CA7A66"> | `#CA7A66` | OIL GLAZE | **油彩光泽** | 油の光沢 | 用惯了的油画调色盘色 | 使い込んだ油絵の具のパレットの色 |  |
| 114 | <img src="swatches/114.svg" width="38" height="18" alt="#9E5649"> | `#9E5649` | EXHIBITION ROOM | **展览室** | エキシビションの部屋 | 小小的、属于我的展览会色 | 小さな小さな私の展覧会の色 |  |
| 115 | <img src="swatches/115.svg" width="38" height="18" alt="#A8533F"> | `#A8533F` | TITIAN LEATHER | **红褐皮革** | 赤褐色のレザー | 为贵妇人量身定制的皮靴色 | 貴婦人のためにあつらえた革のブーツ色 |  |
| 116 | <img src="swatches/116.svg" width="38" height="18" alt="#934C3D"> | `#934C3D` | COUTURE ROUGE | **高定绯红** | クチュールのルージュ | 高级定制工坊里的裁缝画粉色 | オートクチュールのチャコの色 |  |
| 117 | <img src="swatches/117.svg" width="38" height="18" alt="#87706B"> | `#87706B` | SHELLAC UMBER | **清漆熟褐** | ニスを塗った焼き顔料 | 层层刷过清漆的整木工作台色 | ニスを塗り重ねた一枚板の作業台の色 |  |
| 118 | <img src="swatches/118.svg" width="38" height="18" alt="#7F655E"> | `#7F655E` | GLOSS FINISH | **亮光饰面** | グロス・フィニッシュ | 倾注心血打磨而成的青铜像色 | 心を込めて磨き上げたブロンズ像の色 |  |
| 119 | <img src="swatches/119.svg" width="38" height="18" alt="#7A7776"> | `#7A7776` | STEEL WINDOWS | **铁框窗** | 鉄の窓 | 讲究的匠人打造的结实铁窗框色 | こだわり職人が作った頑丈な鉄の窓枠色 |  |
| 120 | <img src="swatches/120.svg" width="38" height="18" alt="#859098"> | `#859098` | DENIM WORKSHOP | **牛仔工坊** | デニムでワークショップ | 手工牛仔工厂的墙壁色 | ハンドクラフトデニムのファクトリーの壁の色 |  |

<h3 id="theme-07">07. 金秋（Autumn）｜No.121–140</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 121 | <img src="swatches/121.svg" width="38" height="18" alt="#AA523F"> | `#AA523F` | CHERRY TART | **樱桃挞** | さくらんぼのタルト | 熟透正当时的热腾腾樱桃挞色 | 完熟食べごろさくらんぼのあつあつタルト色 |  |
| 122 | <img src="swatches/122.svg" width="38" height="18" alt="#F07272"> | `#F07272` | ALASKAN SALMON | **阿拉斯加三文鱼** | アラスカン・サーモン | 产自阿拉斯加的新鲜三文鱼色 | アラスカ生まれの新鮮サーモンの色 |  |
| 123 | <img src="swatches/123.svg" width="38" height="18" alt="#E37E87"> | `#E37E87` | CINNAMON GALA | **秋日肉桂甜点** | 秋のシナモンスイーツ | 秋日滋味，肉桂风味的甜点色 | 秋の味覚シナモンフレーバーのスイーツの色 |  |
| 124 | <img src="swatches/124.svg" width="38" height="18" alt="#BD7A88"> | `#BD7A88` | SWEETEST POTATO | **超甜红薯** | 超甘スイートポテト | 粉糯热乎的超甜烤红薯色 | ほっくりほこほこ超甘な焼いも色 |  |
| 125 | <img src="swatches/125.svg" width="38" height="18" alt="#BA90A2"> | `#BA90A2` | ROSE CLAY | **玫瑰蜜粉** | 薔薇のパウダー | 晕染双颊的玫瑰蜜粉色 | ほおを染めるローズのパウダー色 |  |
| 126 | <img src="swatches/126.svg" width="38" height="18" alt="#C2A896"> | `#C2A896` | MOCHA SPRINKLE | **撒落的摩卡巧克力碎** | 振りかけたモカチョコ粒 | 撒在牛奶云朵上，微甜微苦的摩卡巧克力碎色 | ミルクの雲に振りかけたほろ甘苦いモカチョコ粒の色 |  |
| 127 | <img src="swatches/127.svg" width="38" height="18" alt="#FEB653"> | `#FEB653` | SQUASH TART | **南瓜挞** | かぼちゃのタルト | 热闹丰收祭上的南瓜挞色 | 賑やかな収穫祭のかぼちゃタルトの色 |  |
| 128 | <img src="swatches/128.svg" width="38" height="18" alt="#E9AF5E"> | `#E9AF5E` | BUTTER GLAZE | **淋面融化黄油** | お菓子にかける溶かしたバター | 让美味提升三成的幸福融化黄油色 | しあわせの溶かしバター ３割増しのおいしさの色 |  |
| 129 | <img src="swatches/129.svg" width="38" height="18" alt="#DCB27E"> | `#DCB27E` | PUMPKIN PIE | **南瓜派** | パンプキン・パイ | 祖母引以为傲的南瓜派色 | おばあさまご自慢のパンプキン・パイの色 |  |
| 130 | <img src="swatches/130.svg" width="38" height="18" alt="#DEDC96"> | `#DEDC96` | CUSTARD RICE | **卡仕达米饭** | カスタードライス | 香甜微惆怅的卡仕达焗饭色 | 甘く切ないドリア カスタード・ライスの色 |  |
| 131 | <img src="swatches/131.svg" width="38" height="18" alt="#529579"> | `#529579` | IVY DELUXE | **繁茂常春藤** | アイビー・デラックス | 常春藤缠绕的深宅幽窗色 | 蔦がからまるお屋敷の深窓色 |  |
| 132 | <img src="swatches/132.svg" width="38" height="18" alt="#549B58"> | `#549B58` | GUMBOOT SPLASH | **雨靴水花** | レインシューズの水はね | 秋雨草坪上，雨靴溅起的水花色 | 秋雨の芝生 レインシューズの水はね色 |  |
| 133 | <img src="swatches/133.svg" width="38" height="18" alt="#57AD93"> | `#57AD93` | GLORIOUS PEPPERMINT | **荣光薄荷** | 栄光のペパーミント | 荣耀加身的成熟薄荷色 | 栄光ある成熟のペパーミントの色 |  |
| 134 | <img src="swatches/134.svg" width="38" height="18" alt="#9DCAE2"> | `#9DCAE2` | MOUNTAIN AIR | **山的呼吸** | 山の呼吸 | 登别温泉的汤烟色 | 登別の湯煙色 |  |
| 135 | <img src="swatches/135.svg" width="38" height="18" alt="#52ADD3"> | `#52ADD3` | ARCTIC GLOW | **北极光辉** | 北極の輝き | 北极冰川的闪耀色 | 北極の氷河の輝き色 |  |
| 136 | <img src="swatches/136.svg" width="38" height="18" alt="#315E95"> | `#315E95` | DEEP COOL | **极致冰冷** | 極限の冷たさ | 锋利刺骨的深渊寒意色 | 鋭くて痛い 深淵の冷たさ色 |  |
| 137 | <img src="swatches/137.svg" width="38" height="18" alt="#776985"> | `#776985` | JAPANESE BEAUTYBERRY | **日本紫珠** | ムラサキシキブの果実 | 高贵又时髦的日本紫珠果色 | 高貴でおしゃれなムラサキシキブの果実色 |  |
| 138 | <img src="swatches/138.svg" width="38" height="18" alt="#AC9ED5"> | `#AC9ED5` | AMETHYST MUSHROOM | **紫晶蘑菇** | アメジスト・マッシュルーム | 歪着小脑袋的紫水晶蘑菇色 | 首をかしげたきのこのアメシスト色 |  |
| 139 | <img src="swatches/139.svg" width="38" height="18" alt="#9C9DA1"> | `#9C9DA1` | COBBLED PAVEMENT | **石板街道** | 石畳の街道 | 自中世纪延续至今的石板街道色 | 中世から続く石畳の街道色 |  |
| 140 | <img src="swatches/140.svg" width="38" height="18" alt="#7D8087"> | `#7D8087` | MOSSY GRANITE | **青苔花岗岩** | 苔むした御影石 | 湿漉漉爬满青苔的花岗岩色 | しっとりと苔むした御影石の色 |  |

<h3 id="theme-08">08. 爱恋（Love）｜No.141–160</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 141 | <img src="swatches/141.svg" width="38" height="18" alt="#DC422E"> | `#DC422E` | RELISHED TIME | **趁现在** | いまのうちに | 确认彼此爱意的绝佳时刻之色 | 愛を確かめ合う絶好のひととき色 |  |
| 142 | <img src="swatches/142.svg" width="38" height="18" alt="#B94247"> | `#B94247` | PASSION DANCE | **热情之舞** | 情熱のダンス | 传递爱意的热情舞步色 | 愛が伝わる情熱のステップ色 |  |
| 143 | <img src="swatches/143.svg" width="38" height="18" alt="#AC3554"> | `#AC3554` | REAL ROMANCE | **真正的浪漫** | 本物のロマンス | 深沉唯美得令人难以置信的爱情故事色 | 信じられないほど深く美しい愛の物語色 |  |
| 144 | <img src="swatches/144.svg" width="38" height="18" alt="#993248"> | `#993248` | ALWAYS AMOUR | **永远爱你** | いつも愛してる | 喜欢你喜欢得不得了色 | あなたのことが好きでたまらない色 |  |
| 145 | <img src="swatches/145.svg" width="38" height="18" alt="#833959"> | `#833959` | BEETING HEART | **心跳不止** | ドキドキが止まらない | 每靠近一步便愈发剧烈的心跳色 | 一歩近づくごとに高まる鼓動色 |  |
| 146 | <img src="swatches/146.svg" width="38" height="18" alt="#C0436E"> | `#C0436E` | CHERISHED MOMENTS | **珍贵瞬间** | 大切な瞬間 | 只属于两个人的珍爱瞬间色 | ふたりだけの愛すべき瞬間色 |  |
| 147 | <img src="swatches/147.svg" width="38" height="18" alt="#E16A7D"> | `#E16A7D` | HIGHSCHOOL LOVER | **高中恋人** | ハイスクールの恋人 | 我的女友是高中校花色 | 僕の彼女はハイスクールのマドンナ色 |  |
| 148 | <img src="swatches/148.svg" width="38" height="18" alt="#EB7893"> | `#EB7893` | MORNING CUDDLES | **清晨床上的两人** | 朝のベッドのふたり | 周日清晨在床上甜甜蜜蜜♡色 | 日曜の朝はベッドでいちゃいちゃ♡色 |  |
| 149 | <img src="swatches/149.svg" width="38" height="18" alt="#E47284"> | `#E47284` | FUCHSIA FOREVER | **永恒倒挂金钟** | 永遠のフクシアの花 | 令人想起永恒爱意的倒挂金钟花瓣色 | 永遠の愛を思わせるフクシアの花びら色 |  |
| 150 | <img src="swatches/150.svg" width="38" height="18" alt="#F2818F"> | `#F2818F` | PLAYFUL BANTER | **愉快的玩笑** | 楽しい冗談 | “开玩笑的啦”，捉弄你其实是因为喜欢你色 | 冗談だよ、からかったのは好きの裏返し色 |  |
| 151 | <img src="swatches/151.svg" width="38" height="18" alt="#ED7569"> | `#ED7569` | THE FLIRT | **腻在一起** | いちゃいちゃ | 怎么也不想分开的暖意之色 | いつまでも離れたくない、ぬくもりの色 |  |
| 152 | <img src="swatches/152.svg" width="38" height="18" alt="#C66E55"> | `#C66E55` | SO LOVEABLE | **惹人爱的人** | 愛すべき人 | 让人不得不喜欢上你的颜色 | 好きにならずにいられないあなたの色 |  |
| 153 | <img src="swatches/153.svg" width="38" height="18" alt="#CD6C6A"> | `#CD6C6A` | YOU'RE FANCIED | **万人迷的你** | 君はモテモテ | 不管走到哪儿都抢手的人气王色 | どこにいってもひっぱりだこの人気者色 |  |
| 154 | <img src="swatches/154.svg" width="38" height="18" alt="#E4A1A2"> | `#E4A1A2` | PRECIOUS PAIR | **珍贵的一对** | 大事なペア | 人人憧憬的美好情侣色 | みんながあこがれる素敵なカップル色 |  |
| 155 | <img src="swatches/155.svg" width="38" height="18" alt="#E59691"> | `#E59691` | ENCHANTED MEMORIES | **魔法回忆** | 魔法にかけられた思い出 | 如魔法般翻出、令人陶醉的两人回忆色 | 魔法のようにうっとり取り出す、ふたりの思い出色 |  |
| 156 | <img src="swatches/156.svg" width="38" height="18" alt="#F9BCD4"> | `#F9BCD4` | FIRST DATE | **初次约会** | 初めてのデート | 珍藏心底的特别初次约会色 | とっておきの初デート色 |  |
| 157 | <img src="swatches/157.svg" width="38" height="18" alt="#E6B7D5"> | `#E6B7D5` | SUGAR KISSES | **糖般的吻** | お砂糖のようなキス | 香甜又刺激，怦然心动的吻色 | 甘くて刺激的なときめきキス色 |  |
| 158 | <img src="swatches/158.svg" width="38" height="18" alt="#F09BA5"> | `#F09BA5` | COLLEGE CRUSH | **大学热恋** | 大学の熱恋 | 爱意爆棚的大学校园恋情色 | ラブ炸裂なキャンパスの恋色 |  |
| 159 | <img src="swatches/159.svg" width="38" height="18" alt="#E7A796"> | `#E7A796` | BUTTER HALF | **分半黄油** | 半分このバター | 和心爱的另一半分享的蛋糕色 | ベターハーフなあなたと分かち合うケーキの色 |  |
| 160 | <img src="swatches/160.svg" width="38" height="18" alt="#F4C1A1"> | `#F4C1A1` | TENDER SOUL | **温柔心怀** | やさしい心 | 原谅与接纳彼此一切的包容之色 | お互いのすべてを許し合う包容の色 |  |

<h3 id="theme-09">09. 清晨（MORNING）｜No.161–180</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 161 | <img src="swatches/161.svg" width="38" height="18" alt="#F8BEA9"> | `#F8BEA9` | PEACH SLICE | **蜜桃切片** | ピーチのスライス | 宛如花瓣的蜜桃切片色 | 花びらみたいな桃のスライス色 |  |
| 162 | <img src="swatches/162.svg" width="38" height="18" alt="#F7CE8E"> | `#F7CE8E` | HONEYCOMB HEAVEN | **蜂巢天国** | 蜂の巣の天国 | 蜜蜂采集的甜蜜结晶，迷人的蜂蜜色 | ミツバチが集めた甘い結晶、魅惑のはちみつ色 |  |
| 163 | <img src="swatches/163.svg" width="38" height="18" alt="#F5D36F"> | `#F5D36F` | SUNSHINE KICK | **耀眼光芒** | まぶしい光 | 照亮世界的天然聚光灯色 | 世界を輝かせる天然のスポットライト色 |  |
| 164 | <img src="swatches/164.svg" width="38" height="18" alt="#F3D8AC"> | `#F3D8AC` | CREAMED BUTTER | **黄油奶油霜** | バタークリーム | 蓬松又浓郁，甜蜜融化的打发黄油色 | ふんわり＆こってり、甘くとろけるホイップバター色 |  |
| 165 | <img src="swatches/165.svg" width="38" height="18" alt="#E7ED75"> | `#E7ED75` | MORNING LAWN | **清晨草坪** | 朝の芝生 | 期待着周日到来的清晨草坪色 | 日曜日を待っている朝の芝生色 |  |
| 166 | <img src="swatches/166.svg" width="38" height="18" alt="#E1EE83"> | `#E1EE83` | DAYLIGHT SONG | **日光之歌** | 日光のうた | 以清越音色倾泻而下的朝阳色 | 凛とした音色で降り注ぐ朝日の色 |  |
| 167 | <img src="swatches/167.svg" width="38" height="18" alt="#B7C969"> | `#B7C969` | TANGY CITRUS | **清冽柑橘** | ツンとくるシトラス | 清爽酸味让人上瘾，傲娇矜持的柑橘色 | さわやかな酸味がくせになる、ツンとすましたシトラスの色 |  |
| 168 | <img src="swatches/168.svg" width="38" height="18" alt="#98CBA0"> | `#98CBA0` | WONDER WALKS | **惊喜散步** | 驚きでいっぱいの散歩 | 为小小发现雀跃不已，心情愉快的散步色 | 小さな発見にわくわくの、心楽しいお散歩色 |  |
| 169 | <img src="swatches/169.svg" width="38" height="18" alt="#ACE2C8"> | `#ACE2C8` | ENCOURAGE MINT | **元气薄荷** | 元気が出るミント | 鲜薄荷提神醒脑！神清气爽的心情色 | フレッシュミントでリフレッシュ！ 爽快な気分色 |  |
| 170 | <img src="swatches/170.svg" width="38" height="18" alt="#ADE1D6"> | `#ADE1D6` | ELDERFLOWER SPRITZ | **接骨木花薄雾** | エルダーフラワーのミスト | 彗星润泽天空的薄雾色 | 彗星が空をうるおす霧の色 |  |
| 171 | <img src="swatches/171.svg" width="38" height="18" alt="#7CC8D4"> | `#7CC8D4` | CRISP AIR | **清新空气** | すがすがしい空気 | 把清新空气当早餐，深吸满怀的清爽色 | 清らかな空気を朝ごはん代わりに胸いっぱいに、な色 |  |
| 172 | <img src="swatches/172.svg" width="38" height="18" alt="#36ABD4"> | `#36ABD4` | HIGH SPLASH | **飞溅水花** | 水しぶき | 眷恋天空而伸出手的水花色 | 空が恋しくて手を伸ばす水しぶきの色 |  |
| 173 | <img src="swatches/173.svg" width="38" height="18" alt="#7AB8D2"> | `#7AB8D2` | WATER WAKEUP | **洗脸醒神** | 洗顔で目が覚める | 洗把脸便精神抖擞的清水色 | 顔を洗ってシャキッと目覚まししてくれる水の色 |  |
| 174 | <img src="swatches/174.svg" width="38" height="18" alt="#6AA0C2"> | `#6AA0C2` | LIGHT BREEZE | **轻柔微风** | 軽いそよ風 | 轻抚脸颊，如柔美蕾丝般的微风色 | ほおをなでる、やわらかなレースのようなそよ風色 |  |
| 175 | <img src="swatches/175.svg" width="38" height="18" alt="#2999DB"> | `#2999DB` | SURREAL SKY | **不真实的晴空** | うそみたいに晴れた空 | 晴得让人想像孩子一样放声大哭的天空色 | 子どものように泣きじゃくりたいほどに晴れた空の色 |  |
| 176 | <img src="swatches/176.svg" width="38" height="18" alt="#7F9FD9"> | `#7F9FD9` | BOUNTY BLISS | **满溢的幸福** | 惜しみないしあわせ | 让世间万物都变得可爱的被窝暖意色 | すべてが愛しくなるようなシーツの中のぬくもり色 |  |
| 177 | <img src="swatches/177.svg" width="38" height="18" alt="#919297"> | `#919297` | NEWSPAPER INK | **报纸油墨** | 新聞のインク | 凭报纸油墨香确认醒来的早晨仪式色 | 新聞インクの香りで目覚めを確かめる朝の儀式色 |  |
| 178 | <img src="swatches/178.svg" width="38" height="18" alt="#D0B099"> | `#D0B099` | SWEET TEA | **甜茶** | あまいお茶 | 甜奶茶的香气唤起的温柔晨醒色 | 甘いミルクティーの香りが誘うやさしい目覚め色 |  |
| 179 | <img src="swatches/179.svg" width="38" height="18" alt="#E4A67D"> | `#E4A67D` | DANISH DELICIOUS | **美味丹麦酥** | おいしいデニッシュ | 让人一整天心情大好的丹麦酥魔法色 | 一日中ご機嫌が続くデニッシュの魔法色 |  |
| 180 | <img src="swatches/180.svg" width="38" height="18" alt="#D27E56"> | `#D27E56` | HORIZON HEAT | **地平线暖意** | 地平線のぬくもり | 世界上起得最早的地平线色 | 世界で一番早起きな地平線色 |  |

<h3 id="theme-10">10. 暖冬（HAPPY WINTER）｜No.181–200</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 181 | <img src="swatches/181.svg" width="38" height="18" alt="#314C66"> | `#314C66` | BLUEBIRD RUN | **青鸟小径** | 青い鳥の小道 | 带来幸福的青鸟小径色 | しあわせを運ぶ青い鳥の小道色 |  |
| 182 | <img src="swatches/182.svg" width="38" height="18" alt="#48494D"> | `#48494D` | MIDNIGHT WALK | **午夜散步** | 真夜中の散歩 | 沉默寡言的深夜26点色 | 寡黙な26時色 |  |
| 183 | <img src="swatches/183.svg" width="38" height="18" alt="#6F5E42"> | `#6F5E42` | BURNT SAGE | **鼠尾草余烬** | セイジの燃えかす | 余香淡淡的鼠尾草残烬色 | 香りほのかな燃え残るセイジ色 |  |
| 184 | <img src="swatches/184.svg" width="38" height="18" alt="#4F403D"> | `#4F403D` | WILD WILLOW | **野生柳** | 野生の柳 | 柔韧而强健的野生柳树色 | しなやかで逞しい野生の柳色 |  |
| 185 | <img src="swatches/185.svg" width="38" height="18" alt="#795044"> | `#795044` | ACORN CRUNCH | **碎橡果** | 砕けたどんぐり | 冬眠前的熊吃剩的橡果碎片色 | 冬眠前のクマが食べ残したどんぐりのかけら色 |  |
| 186 | <img src="swatches/186.svg" width="38" height="18" alt="#7E7C92"> | `#7E7C92` | ENCHANTED FOREST | **魔法森林** | 魔法にかけられた森 | 在书本森林里邂逅的奇妙魔女色 | 本の森で出会った不思議な魔女の色 |  |
| 187 | <img src="swatches/187.svg" width="38" height="18" alt="#71618F"> | `#71618F` | DRIED LAVENDER | **薰衣草干花** | ラベンダーのドライフラワー | 毛衣之间的薰衣草香包色 | セーターのあいだのラベンダーのサシェの色 |  |
| 188 | <img src="swatches/188.svg" width="38" height="18" alt="#796976"> | `#796976` | ACCENTED AUBERGINE | **辛香茄子** | アクセントの効いた茄子 | 小巧却辛辣，芥末腌小茄子色 | 小粒でピリリ 小なすの辛子漬けの色 |  |
| 189 | <img src="swatches/189.svg" width="38" height="18" alt="#BE898E"> | `#BE898E` | MELLOW MORNING | **圆熟清晨** | 円熟した朝 | 慵懒从容、透着成熟韵味的清晨色 | まったりとした大人顔の朝の色 |  |
| 190 | <img src="swatches/190.svg" width="38" height="18" alt="#B9ACA0"> | `#B9ACA0` | WOOLLEN SOCKS | **羊毛袜** | ウールの靴下 | 老牧羊犬的宝贝袜子色 | 老シェパードのたからものの靴下色 |  |
| 191 | <img src="swatches/191.svg" width="38" height="18" alt="#AEB8C1"> | `#AEB8C1` | COLD SNAP | **初冬寒风** | 木枯らし一号 | 冬之使者到来，初冬第一阵寒风色 | 冬の使者到来 木枯らし一号色 |  |
| 192 | <img src="swatches/192.svg" width="38" height="18" alt="#9EA8AE"> | `#9EA8AE` | PEACEFUL OLIVE | **平和橄榄** | 穏やかなオリーブ | 温和的和平主义者的橄榄叶色 | 穏やかな平和主義者のオリーブリーフ色 |  |
| 193 | <img src="swatches/193.svg" width="38" height="18" alt="#6994A2"> | `#6994A2` | ALPINE CEDAR | **阿尔卑斯杉** | アルプスの杉の木 | 守护阿尔卑斯山麓的杉林色 | アルプスの麓を護る杉林色 |  |
| 194 | <img src="swatches/194.svg" width="38" height="18" alt="#54ADA9"> | `#54ADA9` | SHARP START | **冰冷一日之始** | 凍える1日の始まり | 冷得令人精神一振的清晨六点开场色 | 身が引き締まるほど凍えるa.m.6:00の始まり色 |  |
| 195 | <img src="swatches/195.svg" width="38" height="18" alt="#0B7065"> | `#0B7065` | PERFECT PINE | **完美青松** | 完璧な松 | 陆奥之地的白沙青松色 | みちのくの白砂青松の色 |  |
| 196 | <img src="swatches/196.svg" width="38" height="18" alt="#5D6C6B"> | `#5D6C6B` | FOREST STRETCH | **森林伸展** | 森でのストレッチ | 万籁俱寂、屏息凝神的森林精灵色 | 静寂が張りつめた森の精の色 |  |
| 197 | <img src="swatches/197.svg" width="38" height="18" alt="#D8D467"> | `#D8D467` | BUTTERNUT HARVEST | **黄南瓜丰收** | 黄色いかぼちゃの収穫 | 香甜温柔的奶油南瓜硕果色 | 甘く優しいバターナッツかぼちゃの実り色 |  |
| 198 | <img src="swatches/198.svg" width="38" height="18" alt="#CFAA96"> | `#CFAA96` | COOKIE DOUGH | **曲奇面团** | クッキーのタネ | 送进烤箱前还在抗拒的曲奇面团色 | オーブンに入れる前に抵抗するクッキー生地の色 |  |
| 199 | <img src="swatches/199.svg" width="38" height="18" alt="#CD6267"> | `#CD6267` | MERRY MERLOT | **欢快红酒** | 陽気な赤ワイン | 多谢！产自波尔多的欢快红酒色 | メルシー！ ボルドー生まれの陽気な赤ワイン色 |  |
| 200 | <img src="swatches/200.svg" width="38" height="18" alt="#A03347"> | `#A03347` | GLAZED CHERRY | **糖浆樱桃** | シロップ漬けのチェリー | 泡在糖浆里的甜蜜犒赏樱桃色 | シロップにつけた甘いごほうびのチェリー色 |  |

<h3 id="theme-11">11. 甜点（SWEETS）｜No.201–220</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 201 | <img src="swatches/201.svg" width="38" height="18" alt="#F19598"> | `#F19598` | PARFAIT SODA | **芭菲苏打** | パフェ・ソーダ | 融进止不住怦怦心跳的苏打色 | 止まらない胸のドキドキを溶かしたソーダ色 |  |
| 202 | <img src="swatches/202.svg" width="38" height="18" alt="#F89977"> | `#F89977` | NECTARINE FLESH | **新鲜油桃** | 新鮮なネクタリン | 咬着果实的那个女孩，水嫩香甜的唇色 | 果実をかじるあの子のぷるんと甘い唇色 |  |
| 203 | <img src="swatches/203.svg" width="38" height="18" alt="#F09756"> | `#F09756` | GALLANT GRAPEFRUIT | **堂堂西柚** | 堂々としたグレープフルーツ | 在西柚的微苦中醒来的勇气之色 | グレープフルーツの苦味で目覚める勇気の色 |  |
| 204 | <img src="swatches/204.svg" width="38" height="18" alt="#F9C399"> | `#F9C399` | MELON MAGIC | **蜜瓜魔法** | メロンの魔法 | 快为我着迷吧！咒语是令人神魂颠倒的“迷迷蜜瓜”色 | 私に夢中になって！魔法の言葉はメロメロメロン色 |  |
| 205 | <img src="swatches/205.svg" width="38" height="18" alt="#FEB052"> | `#FEB052` | TANGERINE TWIST | **蜜柑果皮** | ミカンの皮のピール | 柑橘千层酥般的晚霞色 | シトラスミルフィーユの夕焼け色 |  |
| 206 | <img src="swatches/206.svg" width="38" height="18" alt="#E2DE7E"> | `#E2DE7E` | BITTER LEMON | **微苦柠檬** | ほろ苦いレモン | 越想忘记就越忘不掉的微苦回忆色 | 忘れたいと願うほどに忘れられないほろ苦い思い出色 |  |
| 207 | <img src="swatches/207.svg" width="38" height="18" alt="#3EB3C7"> | `#3EB3C7` | LEMONADE LOLLY | **柠檬水糖果** | レモネードの砂糖菓子 | 清凉夏日树荫下幽会的记忆色 | 涼やかな夏の木陰での逢瀬の記憶色 |  |
| 208 | <img src="swatches/208.svg" width="38" height="18" alt="#70C3D8"> | `#70C3D8` | ICY POP | **冰凉棒棒糖** | つめたいポップキャンディ | 冰棒化作指挥棒，描绘出的夏日轨迹色 | アイスキャンディーのタクトが描く夏の軌跡色 |  |
| 209 | <img src="swatches/209.svg" width="38" height="18" alt="#B6C2E0"> | `#B6C2E0` | BLUEBERRY CHEESECAKE | **蓝莓芝士蛋糕** | ブルーベリーチーズケーキ | 尝遍酸甜百味的蓝莓芝士蛋糕色 | 酸いも甘いもすべて知り尽くしたブルーベリーチーズケーキ色 |  |
| 210 | <img src="swatches/210.svg" width="38" height="18" alt="#C29ACB"> | `#C29ACB` | FAIRY FLOSS | **棉花糖** | 綿菓子 | 万物皆似慢动作的黄昏云朵蹦床色 | すべてがスローモーションに見える黄昏雲のトランポリンの色 |  |
| 211 | <img src="swatches/211.svg" width="38" height="18" alt="#A86FAA"> | `#A86FAA` | CANDY SURPRISE | **惊喜糖果** | ビックリキャンディ | 混在满捧糖果里的一颗小心机色 | 両手いっぱいのキャンディーにまぎれたひと粒のたくらみ色 |  |
| 212 | <img src="swatches/212.svg" width="38" height="18" alt="#D48CA9"> | `#D48CA9` | GRAPE GUMBALL | **葡萄泡泡糖** | ぶどうのガムボール | 吹鼓泡泡糖气球，轻飘飘飞上天空的幻想色 | ぷうっと膨らんだガム風船でふんわり空を飛ぶ妄想色 |  |
| 213 | <img src="swatches/213.svg" width="38" height="18" alt="#ECB4D5"> | `#ECB4D5` | BONBON BABE | **甜点宝贝** | お菓子の赤ちゃん | 甜点与女孩难舍难分的欢喜冤家色 | 切っても切れないお菓子と女の子の腐れ縁色 |  |
| 214 | <img src="swatches/214.svg" width="38" height="18" alt="#F6D4D9"> | `#F6D4D9` | MARSHMALLOW MAD | **痴迷棉花软糖** | マシュマロが好きすぎて | 埋在棉花软糖里睡午觉的梦色 | マシュマロにうずもれて眠るシエスタの夢色 |  |
| 215 | <img src="swatches/215.svg" width="38" height="18" alt="#E38D9B"> | `#E38D9B` | SHERBERT SHAKE | **雪酪奶昔** | シャーベットシェーク | 又甜又冰的旋涡！心甘情愿任她摆布的颜色 | 甘い冷たいスパイラル！振り回されたい彼女の采配色 |  |
| 216 | <img src="swatches/216.svg" width="38" height="18" alt="#E97BA5"> | `#E97BA5` | DONUT DECADENCE | **戒不掉甜甜圈** | ドーナツがやめられない | 透过甜甜圈的洞望见的松软沙发色 | ドーナツの穴の向こうに見えるふかふかソファーの色 |  |
| 217 | <img src="swatches/217.svg" width="38" height="18" alt="#EA7392"> | `#EA7392` | MACARON MARVELLOUS | **美妙马卡龙** | 素晴らしきマカロン | 令玫瑰也黯然失色的马卡龙小姐微笑色 | バラすらかすむマカロン嬢のほほえみ色 |  |
| 218 | <img src="swatches/218.svg" width="38" height="18" alt="#E66897"> | `#E66897` | STRAWBERRY SORBET | **草莓雪葩** | イチゴのソルベ | 是甜还是冷？把我撩拨得团团转的眼神色 | 甘い？冷たい？僕を翻弄する彼女のまなざし色 |  |
| 219 | <img src="swatches/219.svg" width="38" height="18" alt="#DE4663"> | `#DE4663` | RED LICORICE | **红甘草糖** | 赤いリコリスキャンディ | 挑衅意味十足的红甘草糖色 | 挑発的な赤いリコリスキャンディー色 |  |
| 220 | <img src="swatches/220.svg" width="38" height="18" alt="#BC624B"> | `#BC624B` | SWEET CHOCOLATE | **香甜巧克力** | あまいチョコレート | 一旦陷进去就爬不出来！魅惑的巧克力沼泽色 | 一度はまったら抜け出せない！魅惑のチョコレート沼の色 |  |

<h3 id="theme-12">12. 鲜果（FRUITFUL）｜No.221–240</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 221 | <img src="swatches/221.svg" width="38" height="18" alt="#E66D9D"> | `#E66D9D` | DRAGONFRUIT JUICE | **火龙果汁** | ドラゴンフルーツのジュース | 甜美果汁滴落的南国果实色 | 甘い果汁を滴らせる、南国の果実の色 |  |
| 222 | <img src="swatches/222.svg" width="38" height="18" alt="#E884A9"> | `#E884A9` | RASPBERRY SHAKE | **树莓奶昔** | ラズベリーのシェイク | 熟透的树莓华丽变身而成的奶昔色 | 熟れすぎたラズベリーの華麗なる変身シェイク色 |  |
| 223 | <img src="swatches/223.svg" width="38" height="18" alt="#FB9AC6"> | `#FB9AC6` | BERRY BOUNCE | **跳跃浆果** | 跳ねるベリー | 去采浆果时轻快的脚步色 | ベリーを摘みに行く軽快な足取り色 |  |
| 224 | <img src="swatches/224.svg" width="38" height="18" alt="#FABEC8"> | `#FABEC8` | LOVE LYCHEE | **我爱荔枝** | アイ・ラブ・ライチ | 从初尝第一口起就迷上荔枝的颜色 | 初めて口にしたその日から、ライチのとりこ色 |  |
| 225 | <img src="swatches/225.svg" width="38" height="18" alt="#BFA3D8"> | `#BFA3D8` | GRAPE ICECREAM | **葡萄冰淇淋** | グレープのアイスクリーム | 葡萄色嘴唇泄了密，小小冰淇淋小偷色 | ぶどう色の唇でバレちゃう、小さなアイス泥棒の色 |  |
| 226 | <img src="swatches/226.svg" width="38" height="18" alt="#A6A6D9"> | `#A6A6D9` | BLUEBERRY CREAM | **蓝莓奶油** | ブルーベリークリーム | 限时供应！想在高原公路驿站吃的蓝莓软冰淇淋色 | 期間限定！ 高原のドライブインで食べたいブルーベリーソフト色 |  |
| 227 | <img src="swatches/227.svg" width="38" height="18" alt="#93B719"> | `#93B719` | LIME SOUR | **酸爽青柠** | 酸っぱいライム | 酸得脊背一紧、气泡嘶嘶炸开的青柠炸弹色 | 背筋がキュッとなる、しゅわっと酸っぱいライムボム色 |  |
| 228 | <img src="swatches/228.svg" width="38" height="18" alt="#B4D500"> | `#B4D500` | HONEYDEW SPLASH | **蜜露甜瓜水花** | ハネデューメロンのしぶき | 闪闪发亮的蜜瓜甜汁飞溅色 | きらめくメロンの甘いスプラッシュ色 |  |
| 229 | <img src="swatches/229.svg" width="38" height="18" alt="#E8EF91"> | `#E8EF91` | SWEET SQUEEZE | **甘甜果汁** | あまい果汁 | 榨果汁时攥紧手才发觉的初恋色 | 果汁をしぼる手の強さで気づいた初恋色 |  |
| 230 | <img src="swatches/230.svg" width="38" height="18" alt="#E4E8A0"> | `#E4E8A0` | SERIOUSLY STARFRUIT | **彻头彻尾的杨桃** | どこまでいってもスターフルーツ | 每多切一片，就离满天星斗更近一步的杨桃色 | 切れば切るほど満天に近づく星の数の色 |  |
| 231 | <img src="swatches/231.svg" width="38" height="18" alt="#F5E16B"> | `#F5E16B` | SUNRISE SMOOTHIE | **拂晓果昔** | 夜明けのスムージー | 盛满朝阳、毛茸茸的云朵果昔色 | 朝日がたっぷり入ったもこもこ雲のスムージー色 |  |
| 232 | <img src="swatches/232.svg" width="38" height="18" alt="#F6C828"> | `#F6C828` | BANANA BELLE | **香蕉美人** | バナナ美人 | 连太阳都嫉妒的香蕉美人阳光笑脸色 | 太陽も嫉妬する、バナナ小町のヘルシー笑顔色 |  |
| 233 | <img src="swatches/233.svg" width="38" height="18" alt="#FCC559"> | `#FCC559` | GOLDEN KIWI | **黄金奇异果** | 金色のキウイ | 宣告熟透的太阳眨眼色 | 完熟を告げる太陽のウインク色 |  |
| 234 | <img src="swatches/234.svg" width="38" height="18" alt="#FFB942"> | `#FFB942` | MANGO MAGIC | **魔法芒果** | 魔法のマンゴー | 以甘甜浓郁的香气迷住你的诱惑芒果色 | 甘く濃厚な香りで魅了する、誘惑のマンゴー色 |  |
| 235 | <img src="swatches/235.svg" width="38" height="18" alt="#FFA30A"> | `#FFA30A` | MANDARIN APEEL | **柑橘果皮** | マンダリンオレンジのピール | 夫人亲手做的，裹满砂糖的糖渍橙皮色 | マダムお手製、お砂糖をたっぷりまとったオレンジピールの色 |  |
| 236 | <img src="swatches/236.svg" width="38" height="18" alt="#ED754F"> | `#ED754F` | CLEMENTINE DIVINE | **蜜柑之神** | ミカンの神様 | 捧在掌心的无籽蜜橘宝珠色 | 手のひらで包み込むクレメンティンのオーブ色 |  |
| 237 | <img src="swatches/237.svg" width="38" height="18" alt="#EE8E89"> | `#EE8E89` | WATERMELON WASHOVER | **西瓜汁滴** | かぶりついたスイカのしずく | 夏天的味道，大口咬下西瓜时的汁水色 | 夏の味、かじりついたスイカのしずく色 |  |
| 238 | <img src="swatches/238.svg" width="38" height="18" alt="#FFA2A0"> | `#FFA2A0` | GUAVA GOODNESS | **番石榴的美德** | グアバの美徳 | 甜香只为你一人。番石榴的美德色 | 甘い香りはあなただけに。グアバの美徳色 |  |
| 239 | <img src="swatches/239.svg" width="38" height="18" alt="#EE898F"> | `#EE898F` | JELLY JIGGLE | **弹润果冻** | ぷるぷるのゼリー | 羞红了脸颊，微微颤抖的蜜桃果冻色 | 恥じらいに頬を染めて、身をふるわせる桃のゼリー色 |  |
| 240 | <img src="swatches/240.svg" width="38" height="18" alt="#F0757E"> | `#F0757E` | ROSE APPLE | **玫瑰色苹果** | バラ色のリンゴ | 熟得让人不禁期待起玫瑰色未来的苹果色 | バラ色の未来を期待してしまうほどに円熟したりんご色 |  |

<h3 id="theme-13">13. 心绪（MOOD）｜No.241–260</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 241 | <img src="swatches/241.svg" width="38" height="18" alt="#AC3859"> | `#AC3859` | SWEET EMBRACE | **甜蜜拥抱** | 甘い抱擁 | 能融化毛躁心情的甜蜜拥抱色 | ささくれた気持ちをとろけさせる、甘やかなハグの色 |  |
| 242 | <img src="swatches/242.svg" width="38" height="18" alt="#D35686"> | `#D35686` | LOVING TOUCH | **爱的触碰** | 愛のふれあい | 哼着“爱就是触碰”的沙哑嗓音色 | 愛はふれあい、と口ずさむハスキーボイスな色 |  |
| 243 | <img src="swatches/243.svg" width="38" height="18" alt="#E07991"> | `#E07991` | BLUSHING BLAH | **不着边际的闲话** | 他愛もない話 | 一句不着边际的闲话，也能让少女心忽喜忽忧色 | 他愛もない話に一喜一憂する乙女心色 |  |
| 244 | <img src="swatches/244.svg" width="38" height="18" alt="#E678AD"> | `#E678AD` | SO JELLY | **宛如果冻** | ジェリーのよう | 太羡慕了！果冻般弹润的小脸蛋色 | うらやましすぎる！ ゼリーのようなぷるるんほっぺ色 |  |
| 245 | <img src="swatches/245.svg" width="38" height="18" alt="#E590B2"> | `#E590B2` | FRIENDLY FLIRT | **温柔嬉戏** | 優しい戯れ | 从温柔举止中传来，你正想着我的颜色 | やさしい仕草で伝わるの、あなたが私を想う色 |  |
| 246 | <img src="swatches/246.svg" width="38" height="18" alt="#E9B8C7"> | `#E9B8C7` | GIDDY GIRLS | **爱聊天的她** | おしゃべりな彼女 | 总爱说话的她，意味深长的沉默色 | いつもおしゃべりな彼女の思わせぶりな沈黙色 |  |
| 247 | <img src="swatches/247.svg" width="38" height="18" alt="#D2ABB5"> | `#D2ABB5` | PEACE OUT | **宁静漫步** | 平和な散策 | 那么，再见啦。依依不舍的短暂分别色 | じゃあ、またね。名残惜しいつかの間のお別れ色 |  |
| 248 | <img src="swatches/248.svg" width="38" height="18" alt="#5E9B90"> | `#5E9B90` | BEAN THINKING | **冷知识** | ちょっとした豆知識 | 琢磨着“冷知识要用得恰到好处”的沉思色 | 豆知識は効果的に使うべし、と考察する色 |  |
| 249 | <img src="swatches/249.svg" width="38" height="18" alt="#34AFA8"> | `#34AFA8` | FEELING JADED | **筋疲力尽** | もうへとへと | 已经累瘫了，现在只想静静一个人待着的颜色 | もうへとへと、今はこのままそっとしといてほしい色 |  |
| 250 | <img src="swatches/250.svg" width="38" height="18" alt="#00C0B0"> | `#00C0B0` | HOLIDAY DREAMIN' | **梦幻假日** | 夢見る休日 | 沐浴着明亮日光，打着瞌睡的假日小憩色 | 明るい日差しを浴びながらうとうとする、休日のまどろみ色 |  |
| 251 | <img src="swatches/251.svg" width="38" height="18" alt="#83D1C9"> | `#83D1C9` | MAD VIBES | **醉人氛围** | 夢中になるバイブス | 再荒唐的气氛，有你在也是安心惬意之色 | ばかげた雰囲気もあなたといればくつろぎの色 |  |
| 252 | <img src="swatches/252.svg" width="38" height="18" alt="#8DC0BB"> | `#8DC0BB` | TOTALLY EUPHORIC | **全然陶醉** | すっかり酔いしれて | 沉醉于露天音乐现场，心情超好的夜幕色 | 野外ライブに酔いしれる、超ご機嫌な宵闇色 |  |
| 253 | <img src="swatches/253.svg" width="38" height="18" alt="#6CA2A1"> | `#6CA2A1` | LONELY LOVER | **孤独恋人** | 孤独な恋人 | 明明幸福却又微酸，等待恋人的时光色 | しあわせなのにちょっぴり切ない、恋待ち時間色 |  |
| 254 | <img src="swatches/254.svg" width="38" height="18" alt="#7171C6"> | `#7171C6` | AURA-SOME | **气场非凡** | オーラがすごい | 映亮内在之美的专属之镜——灵性彩油色 | 内面の美しさを輝かせる自分だけの鏡、オーラソーマの色 |  |
| 255 | <img src="swatches/255.svg" width="38" height="18" alt="#9E78C8"> | `#9E78C8` | PURE RADIANCE | **纯粹光辉** | ピュアな輝き | 纯粹有时是残酷的，连这份残酷也能颠覆的耀眼光辉色 | 純粋さはときに残酷、それさえくつがえす圧倒的な輝き色 |  |
| 256 | <img src="swatches/256.svg" width="38" height="18" alt="#989CD7"> | `#989CD7` | MULBERRY TEMPTATION | **桑葚的诱惑** | 桑の実の誘惑 | 从枝叶阴影里悄悄招手，熟透浆果的诱惑色 | 枝葉の影からそっと手招き、完熟ベリーの誘惑色 |  |
| 257 | <img src="swatches/257.svg" width="38" height="18" alt="#7F98D9"> | `#7F98D9` | MORNING BUZZ | **匆忙晨光** | 慌ただしい朝の時間 | 面对热闹的晨间声响，嘟囔着“再让我睡一会儿嘛”色 | 活気ある朝の音たちに、もう少し眠らせてとむにゃむにゃ色 |  |
| 258 | <img src="swatches/258.svg" width="38" height="18" alt="#779DD9"> | `#779DD9` | SILLY SOMBER | **傻气忧郁** | ばかみたいな憂鬱 | 一定能笑着说句“真傻”然后一脚踢开的那种忧郁色 | ばっかみたいって笑って蹴飛ばせるはずさ、そんな憂鬱色 |  |
| 259 | <img src="swatches/259.svg" width="38" height="18" alt="#95B6DF"> | `#95B6DF` | RAIN DROP | **雨滴** | 雨粒 | 洗去咸涩泪水，滑过脸颊的雨滴色 | しょっぱい涙を洗い流してくれる、ほおを伝う雨粒色 |  |
| 260 | <img src="swatches/260.svg" width="38" height="18" alt="#9BBCDD"> | `#9BBCDD` | SLEEP DAZE | **半梦半醒** | まどろみ | 与困意抗争的眼皮，合上前最后望见的云色 | 眠たい重力と闘うまぶたが最後に見た雲の色 |  |

<h3 id="theme-14">14. 南国（TROPICAL）｜No.261–280</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 261 | <img src="swatches/261.svg" width="38" height="18" alt="#FF8B1B"> | `#FF8B1B` | FIRE DANCE | **火焰之舞** | 炎のダンス | 热烈跃动、肆意摇曳的火焰之舞色 | ダイナミックに揺らぐ炎のダンス色 |  |
| 262 | <img src="swatches/262.svg" width="38" height="18" alt="#FFB850"> | `#FFB850` | GOLDEN HOUR | **黄金时刻** | ゴールデンタイム | 祈祷明日幸福的昼夜交界时分色 | 明日のしあわせを祈る昼と夜の境界時間色 |  |
| 263 | <img src="swatches/263.svg" width="38" height="18" alt="#F6D71B"> | `#F6D71B` | PINEAPPLE BREEZE | **菠萝微风** | パイナップルのそよ風 | 轻抚脸颊的太阳色果实低语色 | ほほをなでる太陽色の果実のささやき色 |  |
| 264 | <img src="swatches/264.svg" width="38" height="18" alt="#FCCB00"> | `#FCCB00` | SUNSCREEN SMOOTH | **柔滑防晒霜** | 滑らかな日焼け止め | 滑过细腻肌肤，如蜂蜜般的防晒霜色 | 滑らかな肌をすべるハチミツのような日焼け止め色 |  |
| 265 | <img src="swatches/265.svg" width="38" height="18" alt="#F7D800"> | `#F7D800` | BIKINI SPRITE | **比基尼精灵** | ビキニの妖精 | 比基尼女神撒下的细沙仙尘色 | ビキニの女神が振りまく砂のフェアリーダスト色 |  |
| 266 | <img src="swatches/266.svg" width="38" height="18" alt="#54D0B0"> | `#54D0B0` | MINT MOJITO | **薄荷莫吉托** | ミント・モヒート | 献给夏夜。冰镇薄荷莫吉托的透心清凉色 | 夏の夜に。キンと冷えたミントモヒートの清涼感色 |  |
| 267 | <img src="swatches/267.svg" width="38" height="18" alt="#00C5B5"> | `#00C5B5` | IBIZA TIDE | **伊比萨涨潮** | イビサの満ち潮 | 刹那闪耀的伊比萨岛离别色 | 刹那に輝くイビザ島での別れ色 |  |
| 268 | <img src="swatches/268.svg" width="38" height="18" alt="#33AFB7"> | `#33AFB7` | AFTERNOON RIPPLE | **午后涟漪** | 午後のさざ波 | 听着细浪低语如摇篮曲入眠的午后天空色 | 小波のさざめきを子守唄に眠る午後の空色 |  |
| 269 | <img src="swatches/269.svg" width="38" height="18" alt="#008CA3"> | `#008CA3` | BLUE HAWAIIAN | **夏威夷蓝** | ハワイアン・ブルー | 包容一切、如柔软毛毯般的暖浪色 | すべてを許容する暖かい波のふかふか毛布色 |  |
| 270 | <img src="swatches/270.svg" width="38" height="18" alt="#0075C1"> | `#0075C1` | REEF DIVE | **珊瑚礁潜水** | サンゴ礁でダイビング | 想悄悄交付身心的珊瑚森林深处色 | そっと身をゆだねたい、サンゴの森の奥の方色 |  |
| 271 | <img src="swatches/271.svg" width="38" height="18" alt="#8A66BA"> | `#8A66BA` | WAIMEA SUNDOWN | **怀梅阿落日** | ワイメアの落日 | 椰影起舞的怀梅阿落日舞池色 | ヤシの影が踊るワイメアの落陽ダンスフロア色 |  |
| 272 | <img src="swatches/272.svg" width="38" height="18" alt="#8452B1"> | `#8452B1` | WATERLILY LAKE | **睡莲之湖** | 睡蓮咲く湖 | 清雅点缀湖面画布的睡莲花瓣色 | 湖面のキャンパスを清楚に彩る睡蓮の花びら色 |  |
| 273 | <img src="swatches/273.svg" width="38" height="18" alt="#9441B9"> | `#9441B9` | AQUA ACAI | **水润巴西莓** | みずみずしいアサイー | 唤醒清晨的鲜榨巴西莓果汁色 | 目覚めを導くフレッシュなアサイージュース色 |  |
| 274 | <img src="swatches/274.svg" width="38" height="18" alt="#E58FBD"> | `#E58FBD` | FOREVER FRANGIPANI | **誓约永恒的花环** | 永遠を誓うレイ | 在永夏盛放的鸡蛋花花冠之色 | 常夏に咲き誇るプルメリアの花冠の色 |  |
| 275 | <img src="swatches/275.svg" width="38" height="18" alt="#EC7C8D"> | `#EC7C8D` | FLIP FLOP | **人字拖啪嗒** | ビーサンパタパタ | 夏日回忆。沙滩人字拖形状的晒痕色 | 夏の思い出。ビーチサンダル型に残る日焼け色 |  |
| 276 | <img src="swatches/276.svg" width="38" height="18" alt="#F07376"> | `#F07376` | BEACH BALM | **惬意海滩** | 心地いいビーチ | 缓缓吹过轻挠脸颊的温暖海滩风色 | ゆっくり吹き抜けてほおをくすぐる あたたかなビーチの風色 |  |
| 277 | <img src="swatches/277.svg" width="38" height="18" alt="#E24B7D"> | `#E24B7D` | FLAMINGO FLAUNT | **骄傲火烈鸟** | 誇らしげなフラミンゴ | 凛然而立的火烈鸟眼神色 | 凛と立つフラミンゴの眼差し色 |  |
| 278 | <img src="swatches/278.svg" width="38" height="18" alt="#D53D3F"> | `#D53D3F` | STARFISH SANCTUARY | **海星乐园** | ヒトデの楽園 | 在浅滩嬉戏的星形红宝石色 | 浅瀬でたわむれる星のルビー色 |  |
| 279 | <img src="swatches/279.svg" width="38" height="18" alt="#D93745"> | `#D93745` | HEAVENLY HIBISCUS | **天国扶桑** | 天国のハイビスカス | 沐浴太阳之爱闪耀的天真烂漫扶桑色 | 太陽の愛を受けて輝く天真爛漫なハイビスカス色 |  |
| 280 | <img src="swatches/280.svg" width="38" height="18" alt="#D7344E"> | `#D7344E` | CARIBBEAN CORAL | **加勒比珊瑚** | カリブ海のサンゴ | 加勒比海里打盹的珊瑚色 | カリブ海のうたたねサンゴ色 |  |

<h3 id="theme-15">15. 栖居（HOME）｜No.281–300</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 281 | <img src="swatches/281.svg" width="38" height="18" alt="#516264"> | `#516264` | GOODNIGHT KISS | **晚安之吻** | おやすみのキス | 愿你好梦！入睡前温柔的仪式之色 | HAVE A GOOD DREAM ! 眠る前のやさしい儀式色 |  |
| 282 | <img src="swatches/282.svg" width="38" height="18" alt="#4F7448"> | `#4F7448` | LUSCIOUS LAWN | **松软草坪** | ふかふかの芝生 | 舒适胜过刺痒的松软草坪色 | チクチクよりも心地よさが勝るふかふかの芝生色 |  |
| 283 | <img src="swatches/283.svg" width="38" height="18" alt="#767747"> | `#767747` | PESTO PRESTO | **快手青酱** | パパッとバジルソース | 只要淋上去就好，卖相却也不差的罗勒青酱色 | かけるだけ。でも、それなりに見栄えするバジルソース色 |  |
| 284 | <img src="swatches/284.svg" width="38" height="18" alt="#7B776E"> | `#7B776E` | COUNTRY SHINGLE | **乡间砾石滩** | 田舎の砂利浜 | 与秋日天空相融的木瓦屋顶怀旧色 | 秋空になじむこけら屋根のノスタルジー色 |  |
| 285 | <img src="swatches/285.svg" width="38" height="18" alt="#9A7872"> | `#9A7872` | GINGERBREAD BITES | **咬一口姜饼** | かじったジンジャーブレッド | 趁妈妈不注意偷咬一口就溜走的姜饼蛋糕色 | ママの目を盗んでかじって逃げるジンジャーケーキ色 |  |
| 286 | <img src="swatches/286.svg" width="38" height="18" alt="#CFA798"> | `#CFA798` | CARROT CAKE | **我家胡萝卜蛋糕** | わが家のキャロットケーキ | 我家祖传的胡萝卜蛋糕色 | わが家秘伝のキャロットケーキ色 |  |
| 287 | <img src="swatches/287.svg" width="38" height="18" alt="#CCB1A5"> | `#CCB1A5` | BEACHOUSE SAND | **海滨小屋的沙** | ビーチハウスの砂 | 回过神来已在那儿。海边小屋里悄无声息的入侵者色 | 気付けばそこに。海の家の足音なき侵入者色 |  |
| 288 | <img src="swatches/288.svg" width="38" height="18" alt="#B4A5A8"> | `#B4A5A8` | HUMBLE HABITAT | **质朴居所** | 質実な住まい | 知足常乐，踏实生活中诞生的安心感色 | 足るを知る、堅実な暮らしで生まれる安心感色 |  |
| 289 | <img src="swatches/289.svg" width="38" height="18" alt="#AAAAAA"> | `#AAAAAA` | FRESH LINEN | **刚洗好的亚麻** | 洗い立てのリネン | 刚洗好的亚麻清爽呼吸色 | 洗い立てのリネンの清浄な呼吸色 |  |
| 290 | <img src="swatches/290.svg" width="38" height="18" alt="#B7ADA1"> | `#B7ADA1` | CRADLE CAREFUL | **摇篮之诗** | ゆりかごの詩 | 舒适的摇晃唤起记忆深处的小憩色 | 心地よい揺れが呼び起こす記憶の奥のまどろみ色 |  |
| 291 | <img src="swatches/291.svg" width="38" height="18" alt="#B7A592"> | `#B7A592` | COBBLESTONE MEMORIES | **小石子的回忆** | 石ころの思い出 | 在庭院石板上踏出轻快节拍跳波尔卡的回忆色 | 庭の敷石を軽快に鳴らしてポルカを踊った思い出色 |  |
| 292 | <img src="swatches/292.svg" width="38" height="18" alt="#C4A279"> | `#C4A279` | MOM'S RECIPE | **妈妈的食谱** | ママのレシピ | 主菜是爱意。爸爸妈妈餐桌的记忆色 | メインディッシュは愛情。ママとパパの食卓の記憶色 |  |
| 293 | <img src="swatches/293.svg" width="38" height="18" alt="#CAC66C"> | `#CAC66C` | MARIGOLD MAGIC | **万寿菊魔法** | マリーゴールドの魔法 | 明天一定会更好！采花背影里强撑的元气色 | 明日はきっと！ 花摘む背中の空元気色 |  |
| 294 | <img src="swatches/294.svg" width="38" height="18" alt="#DCD87C"> | `#DCD87C` | NURSERY RHYMES | **童谣** | わらべ歌 | 幸福的记忆。伴着童谣回旋的童年旋转木马色 | しあわせな記憶。わらべ歌の回想メリーゴーランド色 |  |
| 295 | <img src="swatches/295.svg" width="38" height="18" alt="#AEAE74"> | `#AEAE74` | BROCCOLI MASH | **西兰花泥** | ブロッコリーのマッシュ | 像聚拢了一粒粒宝石的西兰花沙拉色 | 粒宝石を集めたみたいなブロッコリーサラダ色 |  |
| 296 | <img src="swatches/296.svg" width="38" height="18" alt="#C2C091"> | `#C2C091` | ROCKING CHAIR | **摇椅** | ロッキングチェア | 只感受摇晃的舒适，至福的摇椅色 | 揺られ心地をただ感じる、至福のロッキングチェア色 |  |
| 297 | <img src="swatches/297.svg" width="38" height="18" alt="#BBDA9A"> | `#BBDA9A` | CUCUMBER CRISP | **爽脆黄瓜** | サクサクきゅうり | 提着捕虫笼奔跑过的暑假菜园色 | 虫かごを持って走った夏休みの野菜畑色 |  |
| 298 | <img src="swatches/298.svg" width="38" height="18" alt="#97A9A9"> | `#97A9A9` | PLANTATION SHUTTER | **庄园百叶窗** | 農園のシャッター | 百叶窗铺出的光之通道色 | プランテーションシャッターがつくる光の通り道色 |  |
| 299 | <img src="swatches/299.svg" width="38" height="18" alt="#9BB1AB"> | `#9BB1AB` | SUMMER QUILT | **夏日绗缝薄被** | 夏のキルトケット | 舒展身体、打着滚，梦见海中世界的夏日薄被色 | のびのび、ごろごろ。海中を夢に見る夏のキルトケット色 |  |
| 300 | <img src="swatches/300.svg" width="38" height="18" alt="#B6B68A"> | `#B6B68A` | BUNGALOW BRILLIANT | **美好木屋** | 素敵なバンガロー | 木香萦绕、阳光洒入，一切都惹人怜爱的森林木屋色 | 木の香り、差し込む光、すべてが愛しい森のバンガロー色 |  |

<h3 id="theme-16">16. 森林（FOREST）｜No.301–320</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 301 | <img src="swatches/301.svg" width="38" height="18" alt="#36B19C"> | `#36B19C` | RAINFALL ROAR | **倾盆大雨** | 土砂降りの雨 | 敲打大地的雨声鼓点色 | 地面を打ち鳴らす雨音ドラム色 |  |
| 302 | <img src="swatches/302.svg" width="38" height="18" alt="#43B395"> | `#43B395` | WILD BASIL | **野生罗勒** | 自生するバジル | 深得阳光宠爱、蓬蓬茂长的野生罗勒色 | 太陽に愛されてもこもこ増えるワイルドバジル色 |  |
| 303 | <img src="swatches/303.svg" width="38" height="18" alt="#00B964"> | `#00B964` | JUNGLE FRUIT | **丛林果实** | ジャングルの果実 | 丛林探险中发现的、森林之王般的果实色 | ジャングル探検で見つけた森の王様のような果実色 |  |
| 304 | <img src="swatches/304.svg" width="38" height="18" alt="#4C953B"> | `#4C953B` | FOLIAGE RUSTLE | **枝叶摩挲声** | 葉擦れの音 | 随风嬉戏的森林精灵脚步声之色 | 風に遊ぶ森の妖精の足音の色 |  |
| 305 | <img src="swatches/305.svg" width="38" height="18" alt="#33883C"> | `#33883C` | JURASSIC FERNS | **侏罗纪蕨丛** | ジュラ紀のシダ | 穿越时空！躲避恐龙的重重蕨叶帘幕色 | タイムスリップ！ 恐竜から身を隠す幾重ものシダのカーテン色 |  |
| 306 | <img src="swatches/306.svg" width="38" height="18" alt="#128A45"> | `#128A45` | MISTY BUSH | **雾中灌木** | 霧の茂み | 来自异世界的诱惑？让人不知不觉走近的雾中灌木丛色 | 異世界からの誘惑？ なぜか足が向く霧がかった茂み色 |  |
| 307 | <img src="swatches/307.svg" width="38" height="18" alt="#3C6949"> | `#3C6949` | MOSS VEIL | **苔藓面纱** | 苔のベール | 从覆苔青石上招手的森林精灵眨眼色 | 苔むす石から手招きする森の精のウインク色 |  |
| 308 | <img src="swatches/308.svg" width="38" height="18" alt="#517938"> | `#517938` | GLISTENING GLADES | **苔藓湿地** | 苔蒸した湿地 | 阳光洒落的林间空地色 | 太陽の光指す木立の吹き抜けスポット色 |  |
| 309 | <img src="swatches/309.svg" width="38" height="18" alt="#69643C"> | `#69643C` | SNAKE BITE | **蛇的问候** | ヘビのあいさつ | 久久不散的失恋隐痛色 | いつまでも消えない失くした恋の鈍い痛み色 |  |
| 310 | <img src="swatches/310.svg" width="38" height="18" alt="#907657"> | `#907657` | SQUIRREL SQUEAK | **松鼠呼鸣** | リスが呼び合う声 | 松鼠们的闺蜜夜话色 | リスたちのガールズトーク色 |  |
| 311 | <img src="swatches/311.svg" width="38" height="18" alt="#CA9B39"> | `#CA9B39` | RUSTIC STEPS | **原木台阶** | 丸太作りの階段 | 小鸟停驻歇息。森林小屋朴素的台阶色 | 小鳥が宿ってひとやすみ。森小屋の素朴な階段色 |  |
| 312 | <img src="swatches/312.svg" width="38" height="18" alt="#E8C319"> | `#E8C319` | TWINKLING STARS | **闪烁星辰** | きらめく星 | 点缀夜空的星星轻快蹦跳色 | 夜空を彩る星の軽やかなスキップ色 |  |
| 313 | <img src="swatches/313.svg" width="38" height="18" alt="#FFBA49"> | `#FFBA49` | DAWN RAYS | **破晓晨光** | 夜明けの光 | 在曙色天空中融化晕开的暖阳黄油色 | あけぼの空にじゅわっと広がるおひさまバター色 |  |
| 314 | <img src="swatches/314.svg" width="38" height="18" alt="#DD9B30"> | `#DD9B30` | RUSTIC WOODLAND | **乡野森林** | 田舎の森 | 森林里的甜点屋。层层堆叠的地层千层酥色 | 森のパティスリー。積み重なった地層ミルフィーユ色 |  |
| 315 | <img src="swatches/315.svg" width="38" height="18" alt="#D0815A"> | `#D0815A` | SIMBA'S GAME | **辛巴的游戏** | シンバのゲーム | 脚缓缓陷进泥里的雨后归途色 | じんわり足が沈む雨上がりの家路色 |  |
| 316 | <img src="swatches/316.svg" width="38" height="18" alt="#D38E62"> | `#D38E62` | CHESTNUT HILLS | **栗树山丘** | 栗の木の丘 | “总有一天再见吧”，在栗树下许下的约定色 | 「いつかまた会おうね」 栗の木の下で交わした約束色 |  |
| 317 | <img src="swatches/317.svg" width="38" height="18" alt="#D48A78"> | `#D48A78` | TIGER'S CALL | **虎王咆哮** | トラの王様の咆哮 | 不合群的信条。森林之王的咆哮色 | 群れないポリシー。森の王者の咆哮色 |  |
| 318 | <img src="swatches/318.svg" width="38" height="18" alt="#7E6752"> | `#7E6752` | GRIZZLY BEAR | **勇猛灰熊** | 勇猛な熊 | 灰熊的一瞥。强大带来的沉稳色 | グリズリーのひと睨み。強さゆえの落ち着き色 |  |
| 319 | <img src="swatches/319.svg" width="38" height="18" alt="#8A3253"> | `#8A3253` | RICH SOIL | **肥沃大地** | 肥沃な大地 | 绵延到遥远地平线的肥沃大地色 | 遥か地平線まで続く肥沃な大地色 |  |
| 320 | <img src="swatches/320.svg" width="38" height="18" alt="#6E3957"> | `#6E3957` | SILENT BEETLE | **安静独角仙** | 静かなカブトムシ | 即将迎来初飞的威风独角仙色 | 初飛行に臨む凛々しいカブトムシ色 |  |

<h3 id="theme-17">17. 洗练（SOPHISTICATED）｜No.321–340</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 321 | <img src="swatches/321.svg" width="38" height="18" alt="#E6B47C"> | `#E6B47C` | CLEOPATRA'S TEMPLE | **埃及艳后神殿** | クレオパトラの神殿 | 连干涸沙地都能润泽的埃及艳后芳泽之色 | 乾いた砂地さえ潤すクレオパトラの艶の色 |  |
| 322 | <img src="swatches/322.svg" width="38" height="18" alt="#E5C49F"> | `#E5C49F` | ANCIENT SANDSTONE | **古代砂岩** | 古代の砂岩 | 砂岩所怀念的远古记忆之色 | 砂岩が懐かしむ古の記憶の色 |  |
| 323 | <img src="swatches/323.svg" width="38" height="18" alt="#B5B3A0"> | `#B5B3A0` | SEABED SAND | **海底细沙** | 海底の砂 | 从海面传到海底的早安唤醒色 | 水面から海底に届いたモーニングコール色 |  |
| 324 | <img src="swatches/324.svg" width="38" height="18" alt="#ABA887"> | `#ABA887` | YOGA MEDITATION | **瑜伽冥想** | ヨガの瞑想 | 在冥想的虚无中抵达的脑海最深处色 | 瞑想の無の中でたどり着いた頭の中の奥の奥色 |  |
| 325 | <img src="swatches/325.svg" width="38" height="18" alt="#66787B"> | `#66787B` | DISTINGUISHED DARLING | **时代宠儿** | 時代の寵児 | 打破沉默的时代宠儿现身前夜的混沌色 | 沈黙を破る時代の寵児の出現前夜の混沌色 |  |
| 326 | <img src="swatches/326.svg" width="38" height="18" alt="#B5C2BE"> | `#B5C2BE` | LADY LUXE | **盛装贵妇** | 着飾った婦人 | 华服盛装仍难满足，贵妇侧脸落下的阴影色 | 着飾れど満たされない貴婦人の横顔に落ちる影の色 |  |
| 327 | <img src="swatches/327.svg" width="38" height="18" alt="#ABB5B0"> | `#ABB5B0` | CREATIVE COOL | **创意酷感** | クリエイティブクール | 宣告灵感乍现的眼镜框微光色 | ひらめきを告げるメガネの縁の鈍い輝き色 |  |
| 328 | <img src="swatches/328.svg" width="38" height="18" alt="#4D8D88"> | `#4D8D88` | GOWN GRAND | **高贵长袍** | 気高いガウン | 披上就觉威严倍增的固执祖父长袍色 | 羽織れば威厳が増す気がする、頑固な祖父のガウン色 |  |
| 329 | <img src="swatches/329.svg" width="38" height="18" alt="#568A90"> | `#568A90` | NAUTICAL SLUMBER | **停泊客船** | 停泊中の客船 | 温柔摇晃船身的海浪摇篮曲色 | 穏やかに船を揺らす波のララバイ色 |  |
| 330 | <img src="swatches/330.svg" width="38" height="18" alt="#B3C6CD"> | `#B3C6CD` | PERPLEXED POLISH | **迷惘的雅致** | 当惑した洗練 | 反复推敲情书、不知所措的破晓云色 | 恋文の推敲に途方に暮れる明け方の雲の色 |  |
| 331 | <img src="swatches/331.svg" width="38" height="18" alt="#48667C"> | `#48667C` | CAMELOT CURTSY | **卡美洛屈膝礼** | キャメロットのお辞儀 | 如天鹅降落般优雅屈身的贵妇行礼色 | 白鳥が舞い降りたように優雅に沈む貴婦人のお辞儀色 |  |
| 332 | <img src="swatches/332.svg" width="38" height="18" alt="#889CAA"> | `#889CAA` | FLIGHT FABULOUS | **绝妙飞行** | 素晴らしいフライト | 身经百战的阴天飞行。飞行员的骄傲色 | 百戦錬磨の曇天飛行。パイロットのプライド色 |  |
| 333 | <img src="swatches/333.svg" width="38" height="18" alt="#AEB2DA"> | `#AEB2DA` | ROYAL PRINCE | **皇室王子** | 皇室の王子さま | 眺望窗外的皇室王子百无聊赖色 | 窓の外を眺めるロイヤルプリンスの退屈色 |  |
| 334 | <img src="swatches/334.svg" width="38" height="18" alt="#BCBCBF"> | `#BCBCBF` | CHIC SHATTER | **别致碎片** | シックなパーツ | 微服散步的公主藏不住的气质碎片色 | お忍びお散歩姫の隠しきれない気品の欠片色 |  |
| 335 | <img src="swatches/335.svg" width="38" height="18" alt="#C7A9D3"> | `#C7A9D3` | LILAC DROP | **紫丁香露滴** | ライラックのしずく | 初恋终未结果。紫丁香滑落的泪滴色 | 初恋は実らない。ライラックが流した涙色 |  |
| 336 | <img src="swatches/336.svg" width="38" height="18" alt="#C090C2"> | `#C090C2` | ENLIGHTENED TRIUMPH | **荣耀胜利** | 誇り高き勝利 | 引领胜利的女神高贵指尖色 | 勝利へ導く女神の気高き指先色 |  |
| 337 | <img src="swatches/337.svg" width="38" height="18" alt="#AFA6B1"> | `#AFA6B1` | BRIDESMAID'S GOWN | **伴娘礼服** | ブライズメイドのガウン | 愿你幸福。祝福挚友的伴娘祈愿之色 | しあわせに。親友を祝福するブライズメイドの祈り色 |  |
| 338 | <img src="swatches/338.svg" width="38" height="18" alt="#B580AA"> | `#B580AA` | PLUM PERFECTION | **完美李子** | 完璧なプラム | 如幽暗燃烧的日全食般熟透的李子色 | ほの暗く燃ゆる皆既日食のような完熟プラム色 |  |
| 339 | <img src="swatches/339.svg" width="38" height="18" alt="#823968"> | `#823968` | CORNER CONVERSATIONS | **角落悄悄话** | 片すみのないしょ話 | 窃窃私语是调味料！角落里的悄悄话色 | ひそひそ声がスパイス！ 片隅のないしょ話色 |  |
| 340 | <img src="swatches/340.svg" width="38" height="18" alt="#84365B"> | `#84365B` | VIOLET BEAUTY | **紫色佳人** | 紫の美女 | 以高贵香气迷倒四周的神秘夫人色 | 高貴な香りで周囲を魅了する神秘の婦人色 |  |

<h3 id="theme-18">18. 暮色（EVENING）｜No.341–360</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 341 | <img src="swatches/341.svg" width="38" height="18" alt="#A83A59"> | `#A83A59` | DINNER DATE | **晚餐约会** | ディナーデート | 干劲十足！与心上人约会的口红色 | 気合充分！ 本命デートのルージュ色 |  |
| 342 | <img src="swatches/342.svg" width="38" height="18" alt="#784B67"> | `#784B67` | WINE TASTING | **品酒** | ワインのお味見 | 摇晃酒杯中浮现的葡萄过往色 | たゆたうグラスの中に浮かぶ葡萄の過去色 |  |
| 343 | <img src="swatches/343.svg" width="38" height="18" alt="#714A7E"> | `#714A7E` | WITCHING HOUR | **丑时三刻** | 丑三つ時 | 被风吹进夜色里、魔女最爱的那顶帽子色 | 風に吹かれて夜に消えた魔女のお気に入り帽子色 |  |
| 344 | <img src="swatches/344.svg" width="38" height="18" alt="#543D65"> | `#543D65` | SLEEPY BEAUTY | **困倦美人** | 眠そうな美女 | 连打哈欠都那么美，让人暗自嫉妒的美人色 | あくび姿すら美しい、美女に感じる静かな嫉妬色 |  |
| 345 | <img src="swatches/345.svg" width="38" height="18" alt="#3F3F45"> | `#3F3F45` | COBALT CLOUDS | **钴蓝云** | コバルト色の雲 | 涌向晚霞天际的钴蓝浪花问候色 | 夕焼け空に打ち寄せるコバルトの波の挨拶色 |  |
| 346 | <img src="swatches/346.svg" width="38" height="18" alt="#244581"> | `#244581` | DEEP SLEEP | **熟睡之夜** | 熟睡の夜 | 想潜得更深，沉睡之海的森林色 | もっと深く潜りたい、眠りの海の森の色 |  |
| 347 | <img src="swatches/347.svg" width="38" height="18" alt="#004FA5"> | `#004FA5` | TWILIGHT TALES | **黄昏故事** | 黄昏れ時の物語 | 面对与平日不同的神情不知所措，黄昏微光色 | いつもと違う表情に戸惑う、黄昏れ時の薄明かり色 |  |
| 348 | <img src="swatches/348.svg" width="38" height="18" alt="#007BA1"> | `#007BA1` | TEAL RIVER | **水鸭青河** | マガモ色の河 | 倒映暮色林木的林间小溪潺潺色 | 宵闇の木々を映す森の小川のさざめき色 |  |
| 349 | <img src="swatches/349.svg" width="38" height="18" alt="#00666B"> | `#00666B` | BEDTIME STORIES | **睡前故事** | ベッドタイムのお話 | 温柔的朗读引向梦的入口色 | やさしい読み語りが誘う夢の入り口色 |  |
| 350 | <img src="swatches/350.svg" width="38" height="18" alt="#0A5F51"> | `#0A5F51` | MOONLIGHT DANCE | **月光之舞** | 月明かりのダンス | 月光优美起舞的满月之夜湖面色 | 月明かりが優美に踊る満月の夜の湖面色 |  |
| 351 | <img src="swatches/351.svg" width="38" height="18" alt="#386650"> | `#386650` | EVENING PINETREE | **暮色青松** | 夕暮れの松 | 投下影子凝望远方的黄昏松林色 | 影を落として遠くを見つめる夕暮れの松原色 |  |
| 352 | <img src="swatches/352.svg" width="38" height="18" alt="#417040"> | `#417040` | GARDENIA GORGEOUS | **栀子叶** | クチナシの葉 | 暮色中泛着润泽幽光的栀子叶色 | 夕闇に艶っぽく色づくクチナシの葉の色 |  |
| 353 | <img src="swatches/353.svg" width="38" height="18" alt="#5E6067"> | `#5E6067` | OPERA LULLABY | **歌剧摇篮曲** | オペラの子もり歌 | 惦记故事后续而睡不着的歌剧摇篮曲色 | 物語の続きが気になって眠れないオペラの子守唄色 |  |
| 354 | <img src="swatches/354.svg" width="38" height="18" alt="#72663E"> | `#72663E` | OLD OLIVE | **陈年橄榄** | 古いオリーブ | 橄榄油灯照亮的旧日记纸色 | オリーブのオイルランプが照らす古い日記の紙の色 |  |
| 355 | <img src="swatches/355.svg" width="38" height="18" alt="#9C927B"> | `#9C927B` | CASHMERE BLANKET | **羊绒毯** | カシミアのブランケット | 令人梦见母亲回忆的羊绒毯拥抱色 | 母との思い出を夢に見るカシミアブランケットの抱擁色 |  |
| 356 | <img src="swatches/356.svg" width="38" height="18" alt="#69635B"> | `#69635B` | TAUPE TEMPER | **鼹鼠灰的沉着** | モグラ色の沈着 | 说完“晚安”之后，在暗处偷偷玩耍的微暗夜色 | 「おやすみ」の後、こそこそ遊んだギリギリの暗闇色 |  |
| 357 | <img src="swatches/357.svg" width="38" height="18" alt="#A4763F"> | `#A4763F` | CARAMELLO DRIZZLE | **滴落焦糖** | カラメロのしたたり | 在卡布奇诺奶泡上奔跑的热焦糖色 | カプチーノの泡の上を駆け回るホットキャラメル色 |  |
| 358 | <img src="swatches/358.svg" width="38" height="18" alt="#854F3E"> | `#854F3E` | CHOCOLATE BROWNIE | **巧克力布朗尼** | チョコレートブラウニー | 深夜厨房里初次烤出的巧克力布朗尼色 | 夜更けのキッチン。初めて焼いたチョコレートブラウニー色 |  |
| 359 | <img src="swatches/359.svg" width="38" height="18" alt="#764E41"> | `#764E41` | HAZELNUT PUDDING | **榛果布丁** | ヘーゼルナッツ・プリン | 我知道哦。凌晨三点妈妈的秘密点心色 | 僕、知ってるよ。午前3時のママの秘密のおやつ色 |  |
| 360 | <img src="swatches/360.svg" width="38" height="18" alt="#CC7B62"> | `#CC7B62` | CAFE AU LAIT | **欧蕾咖啡** | カフェ・オ・レ | 凝望欧蕾咖啡时，不知不觉抵达的睡眠之门色 | カフェ・オレを見つめるうちにたどり着いた眠りの扉色 |  |

<h3 id="theme-19">19. 至福（BLISS）｜No.361–380</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 361 | <img src="swatches/361.svg" width="38" height="18" alt="#EDBECB"> | `#EDBECB` | SWEET PARADISE | **甜蜜乐园** | あまいパラダイス | 想在梦的续集里再相见，睡回笼觉的幸福色 | 夢の続きでまた会いたい、二度寝するしあわせ色 |  |
| 362 | <img src="swatches/362.svg" width="38" height="18" alt="#F6DCD3"> | `#F6DCD3` | ARCADIA DREAM | **理想乡之梦** | 理想郷の夢 | 在心中反复浮现的那日天空云朵色 | 心の中でリフレインするあの日の空の雲の色 |  |
| 363 | <img src="swatches/363.svg" width="38" height="18" alt="#ECD9C9"> | `#ECD9C9` | JOYFUL JUMPS | **雀跃欢欣** | 飛び上がるような喜び | 察觉到“开心的时候人会蹦起来！”那天的惊讶色 | うれしいときって跳ねるんだ！ と気づいた日の驚き色 |  |
| 364 | <img src="swatches/364.svg" width="38" height="18" alt="#F8D2A3"> | `#F8D2A3` | DAZED DELIGHT | **忘我欢愉** | 我を忘れる喜び | 仰望苍天道谢，人生中最大的喜悦色 | 天を仰いで感謝する、自分史上最高のよろこび色 |  |
| 365 | <img src="swatches/365.svg" width="38" height="18" alt="#F3DC89"> | `#F3DC89` | HEAVENLY CANARY | **天堂金丝雀** | 天国のカナリア | 如在梦中。风送来的金丝雀歌声色 | 夢見心地。風が運ぶカナリアの歌声色 |  |
| 366 | <img src="swatches/366.svg" width="38" height="18" alt="#EFE693"> | `#EFE693` | TWINKLE TWINKLE | **闪闪小星星** | きらきら星 | 天真闪烁的星星眨眼色 | 無邪気にはじける星のウインクの色 |  |
| 367 | <img src="swatches/367.svg" width="38" height="18" alt="#F1E79D"> | `#F1E79D` | DANDELION WISHES | **蒲公英绒冠** | タンポポのわたぼうし | 屈指数着飞上天空那一天的蒲公英色 | 空に舞う日を指折り数えるタンポポ色 |  |
| 368 | <img src="swatches/368.svg" width="38" height="18" alt="#EBE9B1"> | `#EBE9B1` | POWDER PUFF | **蓬松粉扑** | ふわふわなパフ | 给我自信、轻拂肌肤的粉扑色 | 私に自信をくれる、肌をくすぐるパウダーパフ色 |  |
| 369 | <img src="swatches/369.svg" width="38" height="18" alt="#CAEB9A"> | `#CAEB9A` | MINT HIT | **薄荷沁爽** | ミントの刺激 | 薄荷香换来好心情，清爽的深呼吸色 | ミントの香りが気分を変える、爽やかなひと息色 |  |
| 370 | <img src="swatches/370.svg" width="38" height="18" alt="#A2DFBD"> | `#A2DFBD` | SPEARMINT TULLE | **薄荷绿薄纱** | ミント色のチュールレース | 春风轻轻拂动、宛如翅膀声的薄纱裙色 | 春風がふわりと揺らす羽音のようなチュールスカート色 |  |
| 371 | <img src="swatches/371.svg" width="38" height="18" alt="#B5C5C1"> | `#B5C5C1` | ELIXIR FRESH | **不老不死灵药** | 不老不死の妙薬 | 就算拥有也舍不得用。不老不死的灵药色 | 持っていたって使わない。不老不死の妙薬色 |  |
| 372 | <img src="swatches/372.svg" width="38" height="18" alt="#C6E4D9"> | `#C6E4D9` | EDEN HORIZON | **伊甸地平线** | エデンの地平線 | 隐隐照亮明日希望的地平线光辉色 | 明日への希望をほのかに照らす地平線の輝き色 |  |
| 373 | <img src="swatches/373.svg" width="38" height="18" alt="#B6D9DA"> | `#B6D9DA` | FAIRY FLAKE | **精灵星屑** | 妖精のキラキラ | 精灵般的女孩四处撒下的亮晶晶笑脸色 | 妖精のようなあの子がふりまくキラキラ笑顔色 |  |
| 374 | <img src="swatches/374.svg" width="38" height="18" alt="#96D0DC"> | `#96D0DC` | POLAR WONDERLAND | **南极奇境** | 南極ワンダーランド | 极地探险队遇见的冰之精灵狂欢色 | 極地探検隊が出会った氷精のカーニバル色 |  |
| 375 | <img src="swatches/375.svg" width="38" height="18" alt="#C0D9DB"> | `#C0D9DB` | NAUTICAL HALCYON | **沧海神话** | 海の神話 | 在神话之海中长眠的宝玉色 | 神話の海で悠久の眠りについた宝玉色 |  |
| 376 | <img src="swatches/376.svg" width="38" height="18" alt="#B1B8C5"> | `#B1B8C5` | UNUSUALLY UTOPIA | **梦幻乌托邦** | 夢のユートピア | 旅途尽头抵达的安息乌托邦色 | 旅路の果てにたどり着いた安息のユートピア色 |  |
| 377 | <img src="swatches/377.svg" width="38" height="18" alt="#D2CFE0"> | `#D2CFE0` | SHEER AMETHYST | **透明紫水晶** | 透明なアメシスト | 透过紫水晶窥探他真心的诚恳色 | アメシストをのぞいて量る彼の誠実色 |  |
| 378 | <img src="swatches/378.svg" width="38" height="18" alt="#C6C2DD"> | `#C6C2DD` | CLOUD NINE | **无上至福** | この上なき至福 | 攀上积雨云阶梯抵达的至高乐园色 | 積乱雲の階段を登ってたどり着く至高の楽園色 |  |
| 379 | <img src="swatches/379.svg" width="38" height="18" alt="#BF9ED5"> | `#BF9ED5` | BLESSED BREAK | **祝福假期** | 祝福の休暇 | 准备就绪！无人打扰的至福假日色 | スタンバイOK！ 誰にも邪魔されない至福の休日色 |  |
| 380 | <img src="swatches/380.svg" width="38" height="18" alt="#D6B1BC"> | `#D6B1BC` | WARM HUG | **温暖拥抱** | あたたかなハグ | 温暖包裹世界的拥抱之环色 | 世界をあたたかく包む抱擁の輪の色 |  |

<h3 id="theme-20">20. 雅致（GRACE）｜No.381–400</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 381 | <img src="swatches/381.svg" width="38" height="18" alt="#ACB4B1"> | `#ACB4B1` | BORN ELEGANCE | **天生优雅** | 生まれながらの優雅 | 不经意间便带着气质的大理石色 | 無意識に気品をまとう大理石色 |  |
| 382 | <img src="swatches/382.svg" width="38" height="18" alt="#D3D8CB"> | `#D3D8CB` | ENCHANTING DANCE | **魅惑之舞** | 魅惑のダンス | 令人移不开眼、说不出的优美身姿色 | 目を奪われるなんともいえない身のこなし色 |  |
| 383 | <img src="swatches/383.svg" width="38" height="18" alt="#D5DDD7"> | `#D5DDD7` | GLASS SLIPPER | **水晶鞋** | ガラスの靴 | 和那孩子一样，意外摔不碎的坚韧水晶鞋色 | あの子みたい。意外と割れないガラスの靴のタフネス色 |  |
| 384 | <img src="swatches/384.svg" width="38" height="18" alt="#D4DDDA"> | `#D4DDDA` | WAVE CHILL | **潮汐微寒** | 波の肌寒さ | 如海浪般涌来又退去的初冬微寒色 | 波のように寄せては引く、冬の始めの肌寒さ色 |  |
| 385 | <img src="swatches/385.svg" width="38" height="18" alt="#D0DEDB"> | `#D0DEDB` | CHARMED CALL | **魔法师之邀** | 魔法使いの誘い | 不由自主迈步走近，残留魔法的森林晨雾色 | 不思議と足が向く 魔法が残る森の朝もや色 |  |
| 386 | <img src="swatches/386.svg" width="38" height="18" alt="#D2DBDC"> | `#D2DBDC` | DAZZLING AIR | **眩目空气** | くらくらするような空気 | 耀眼得让人踌躇迈步的璀璨之色 | 踏み出すことをためらうほどのまばゆさの色 |  |
| 387 | <img src="swatches/387.svg" width="38" height="18" alt="#CBCED4"> | `#CBCED4` | NIMBLE ENIGMA | **机敏谜题** | 機敏な謎かけ | 在脑海里奔腾的谜团残影之色 | 頭の中を駆け巡る謎の残像の色 |  |
| 388 | <img src="swatches/388.svg" width="38" height="18" alt="#A6A7B8"> | `#A6A7B8` | PROM NIGHT | **毕业舞会之夜** | 卒業ダンスパーティの夜 | 带着紧张与感伤想着明日，最后一场派对的落幕色 | 緊張と感傷で明日を想う、最後のパーティーの幕引き色 |  |
| 389 | <img src="swatches/389.svg" width="38" height="18" alt="#C6C3C3"> | `#C6C3C3` | SWEET LILAC | **甜美紫丁香** | 甘いライラック | 偶尔从妈妈身上飘来的甜甜紫丁香香水色 | ときどきママから香る、甘いライラックの香水色 |  |
| 390 | <img src="swatches/390.svg" width="38" height="18" alt="#D9D5D5"> | `#D9D5D5` | MYSTICAL MUSE | **神秘女神** | 神秘的な女神 | 神秘女神淡淡的忧郁色 | 神秘的な女神のかすかな憂鬱色 |  |
| 391 | <img src="swatches/391.svg" width="38" height="18" alt="#DCD0CD"> | `#DCD0CD` | PIROUETTE PERFECT | **完美旋转** | 完全なスピン | 单足旋转时优雅绽开的芭蕾舞裙色 | ピルエットで優雅に広がるチュチュの色 |  |
| 392 | <img src="swatches/392.svg" width="38" height="18" alt="#E5DBCB"> | `#E5DBCB` | PALACE SHEETS | **王宫床单** | 王宮のシーツ | 想把脸埋进去睡着的柔软床单色 | 顔をうずめて眠りに落ちたい、やわらかなベッドシーツ色 |  |
| 393 | <img src="swatches/393.svg" width="38" height="18" alt="#ECE2CE"> | `#ECE2CE` | SUAVE ENTRANCE | **雅致门廊** | 品のある入口 | 心跳微快，初次造访餐厅门前的深呼吸色 | ちょっとドキドキ、初めてのレストランの前で深呼吸色 |  |
| 394 | <img src="swatches/394.svg" width="38" height="18" alt="#F2D1AD"> | `#F2D1AD` | IVORY ALLURE | **魅惑象牙** | 魅惑の象牙 | 越看越叹息的精巧象牙雕件色 | 見つめるほどにため息がもれる精巧な象牙細工の色 |  |
| 395 | <img src="swatches/395.svg" width="38" height="18" alt="#CEB99B"> | `#CEB99B` | EFFORTLESS STYLE | **自在随性** | 自然体 | 不必拘谨，与你聊得轻松愉快色 | 肩肘張らずに楽しめるあなたとの会話色 |  |
| 396 | <img src="swatches/396.svg" width="38" height="18" alt="#CFB596"> | `#CFB596` | FLAWLESS FORM | **无瑕造型** | 非の打ち所のないかたち | 孩子们沙坑里的艺术。完美形状的泥丸子色 | 子どもたちの砂場の芸術。完璧なフォルムの泥団子色 |  |
| 397 | <img src="swatches/397.svg" width="38" height="18" alt="#ABA499"> | `#ABA499` | YOUR MAJESTY | **向陛下致敬** | 陛下に敬礼 | 阴晴不定的家中“陛下”脸色 | 雲行きあやしい我が家の陛下のご機嫌色 |  |
| 398 | <img src="swatches/398.svg" width="38" height="18" alt="#CBC9AC"> | `#CBC9AC` | NATURAL SOPHISTICATION | **天赐雅韵** | 自然が与えたもう洗練 | 与生俱来的洗练举止色 | 生まれながらに身にまとう洗練された物腰色 |  |
| 399 | <img src="swatches/399.svg" width="38" height="18" alt="#DCD9B3"> | `#DCD9B3` | PRINCESS POLISH | **公主雅韵** | 姫君の洗練 | 毫无破绽、打磨到极致的公主气质色 | 寸分の隙もない磨きがかかった姫君の気品色 |  |
| 400 | <img src="swatches/400.svg" width="38" height="18" alt="#E3E1C9"> | `#E3E1C9` | CHAMPAGNE BUBBLE | **香槟气泡** | シャンパンの泡 | 升腾的气泡藏不住兴奋，珍藏的香槟色 | 湧き上がる泡にワクワクが隠せない とっておきのシャンパン色 |  |

<h3 id="theme-21">21. 安恬（COMFORT）｜No.401–420</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 401 | <img src="swatches/401.svg" width="38" height="18" alt="#E5D7C9"> | `#E5D7C9` | SANDY FEET | **陷在沙里的双脚** | 砂浜に埋もれた足 | 气喘吁吁跑过海滩、沾满细沙的双脚色 | 息を切らせてビーチを駆け抜けた砂だらけの足の色 |  |
| 402 | <img src="swatches/402.svg" width="38" height="18" alt="#E4DDC7"> | `#E4DDC7` | MOUSSE WHIP | **慕斯奶霜** | ムースホイップ | 入口即化、蓬松绵软的西洋梨慕斯色 | ふんわり口どけ、ほわほわ食感の洋ナシのムース色 |  |
| 403 | <img src="swatches/403.svg" width="38" height="18" alt="#EBE3DB"> | `#EBE3DB` | CREAM PUFF | **奶油泡芙** | シュークリーム | 妈妈亲手做的、烤得蓬松饱满的奶油泡芙色 | 上手にふくらんだママの手づくりシュークリームの色 |  |
| 404 | <img src="swatches/404.svg" width="38" height="18" alt="#F1DEDC"> | `#F1DEDC` | SOFT-PEDAL | **钢琴柔音踏板** | ピアノのソフトペダル | 隔壁传来的轻柔钢琴旋律色 | 隣の家から聞こえてくる、やわらかなピアノの旋律色 |  |
| 405 | <img src="swatches/405.svg" width="38" height="18" alt="#ECD5C9"> | `#ECD5C9` | FEELING LUSTY | **元气渐盈** | 元気が満ちてくる | 身心充满电、力量渐渐盈满时的颜色 | 心もからだも充電して、力が満ち満ちてくるときの色 |  |
| 406 | <img src="swatches/406.svg" width="38" height="18" alt="#EECBC4"> | `#EECBC4` | GOOEY S'MORE | **拉丝夹心饼** | ねばねばのお菓子 | 小心烫嘴！篝火晚会少不了的烤棉花糖夹心饼色 | やけどにご用心！ キャンプファイヤーに欠かせないおやつ色 |  |
| 407 | <img src="swatches/407.svg" width="38" height="18" alt="#ECC1B7"> | `#ECC1B7` | FLOWER BED | **繁花眠床** | 花たちの寝床 | 花之精灵入眠的芬芳花床色 | 花の妖精たちが眠りにつく、香しいお花のベッド色 |  |
| 408 | <img src="swatches/408.svg" width="38" height="18" alt="#E0BBAB"> | `#E0BBAB` | WELL RESTED | **充足休息** | じゅうぶんな休息 | 一觉睡到日落那天的天空色 | 日が暮れるまで眠った日の空の色 |  |
| 409 | <img src="swatches/409.svg" width="38" height="18" alt="#E7BA9B"> | `#E7BA9B` | PRALINE PARFAIT | **果仁糖芭菲** | プラリネパフェ | 宠溺自己、令人陶醉融化的甜点色 | 自分を甘やかす、うっとりとろけるデザートの色 |  |
| 410 | <img src="swatches/410.svg" width="38" height="18" alt="#F9CAA4"> | `#F9CAA4` | BEACHY KEEN | **屏息海滩** | 息をのむようなビーチ | 美得令人屏息、忍不住想奔跑起来的海滩色 | 思わず駆け出したくなる、息をのむほど美しいビーチの色 |  |
| 411 | <img src="swatches/411.svg" width="38" height="18" alt="#F5D1B8"> | `#F5D1B8` | SUNDAY SOLACE | **周日疗愈** | 日曜日の癒し | 找回真实自我的疗愈假日色 | 本当の自分を取り戻す、癒やしの休日色 |  |
| 412 | <img src="swatches/412.svg" width="38" height="18" alt="#F2D9C7"> | `#F2D9C7` | HUSH DARLING | **静偎恋人** | 静かに寄り添う恋人 | 只需轻轻依偎便心意相通的静谧爱意之色 | そっと寄り添いあうだけでわかりあえる静寂の愛情色 |  |
| 413 | <img src="swatches/413.svg" width="38" height="18" alt="#EACAA0"> | `#EACAA0` | AFTERNOON AIR | **午后气息** | 午後の空気 | 沐浴着温和空气、从容做家务的午后色 | おだやかな空気に包まれて家事をこなす昼下がりの色 |  |
| 414 | <img src="swatches/414.svg" width="38" height="18" alt="#EEC89F"> | `#EEC89F` | IVORY SHELTER | **珍宝象牙** | 宝物の象牙 | 守护家人的珍贵家园色 | 家族を守ってくれる大切な我が家の色 |  |
| 415 | <img src="swatches/415.svg" width="38" height="18" alt="#E6C29F"> | `#E6C29F` | MISO PEAS | **手作味噌豆** | 手づくり味噌の豆 | 亲手做味噌，刚煮好的大豆色 | 手塩にかけて味噌に育てる、ゆでたて大豆の色 |  |
| 416 | <img src="swatches/416.svg" width="38" height="18" alt="#DABC9A"> | `#DABC9A` | ALMOND GLAZE | **糖浆杏仁** | アーモンドシロップがけ | 香甜酥脆、淋了糖浆的杏仁诱惑色 | 甘く香ばしいシロップがけアーモンドの誘惑色 |  |
| 417 | <img src="swatches/417.svg" width="38" height="18" alt="#D1B799"> | `#D1B799` | SALTED SEASHELL | **藏着海声的贝壳** | 海の音がする貝殻 | 静卧沙滩的贝壳追忆遥远往昔之色 | 浜辺に寝そべる貝殻の遠い日の回想色 |  |
| 418 | <img src="swatches/418.svg" width="38" height="18" alt="#C8B4A9"> | `#C8B4A9` | HOT CHOCOLATE | **热巧克力** | ホットチョコレート | 满满倒入杯中、暖暖身子的巧克力牛奶色 | たっぷりとカップに注いであたたまるチョコレートミルクの色 |  |
| 419 | <img src="swatches/419.svg" width="38" height="18" alt="#D5BCB5"> | `#D5BCB5` | WOOLEN BLANKET | **羊毛毯** | ウールの毛布 | 有点起毛、软塌塌让人舍不得放手的毯子色 | ちょっと毛羽立ったくったり感が手放せない毛布の色 |  |
| 420 | <img src="swatches/420.svg" width="38" height="18" alt="#E9D9D7"> | `#E9D9D7` | TONE DOWN | **慵懒系好友** | 脱力系の友人 | 与无需客气的朋友相处的惬意空间色 | 気の置けない友人とのくつろぎ空間色 |  |

<h3 id="theme-22">22. 静谧（SERENITY）｜No.421–440</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 421 | <img src="swatches/421.svg" width="38" height="18" alt="#D9E99A"> | `#D9E99A` | LUSTLED LEAVES | **枝叶私语** | 葉ずれのささやき | 风奏响的绿叶私语交响曲色 | 風が奏でる葉っぱのささやきオーケストラ色 |  |
| 422 | <img src="swatches/422.svg" width="38" height="18" alt="#D4EDA8"> | `#D4EDA8` | EVERLY ELDERFLOWER | **永恒接骨木花** | 永遠なるエルダーフラワー | 唤来夏天的万能香草，如麝香葡萄般的甜香色 | 夏を招く万能ハーブのマスカットみたいな甘い香り色 |  |
| 423 | <img src="swatches/423.svg" width="38" height="18" alt="#E1EBC6"> | `#E1EBC6` | GRACEFUL UNISON | **优雅齐奏** | 優雅なユニゾン | 翩翩起舞的新绿行道树色 | 優雅な舞を披露する、新緑の街路樹たちの色 |  |
| 424 | <img src="swatches/424.svg" width="38" height="18" alt="#DCE7C4"> | `#DCE7C4` | CHAMOMILE MIST | **洋甘菊喷雾** | カモミールミスト | 转换心情时不可或缺的清爽喷雾色 | リフレッシュタイムに欠かせない、スプレーミストのさわやか色 |  |
| 425 | <img src="swatches/425.svg" width="38" height="18" alt="#B3D8B2"> | `#B3D8B2` | MERRY MATCHA | **欢愉茶席** | 楽しいお茶席 | 时令和果子配抹茶，连腿麻也乐在其中的茶席色 | 季節の和菓子と抹茶、足のしびれも楽しいお茶席の色 |  |
| 426 | <img src="swatches/426.svg" width="38" height="18" alt="#9BCCB0"> | `#9BCCB0` | TREE POSE | **瑜伽树式** | 木のポーズ | 慢慢深呼吸锻炼核心的瑜伽色 | ゆっくりと深い呼吸で体幹を鍛えるヨガの色 |  |
| 427 | <img src="swatches/427.svg" width="38" height="18" alt="#B6D9D4"> | `#B6D9D4` | QUIET LIFE | **恬静日常** | 落ち着いた暮らし | 以安稳与宁静抚平心绪的人生基石之色 | 安定と静寂が気持ちを落ち着かせる、人生の基盤色 |  |
| 428 | <img src="swatches/428.svg" width="38" height="18" alt="#B5D9DD"> | `#B5D9DD` | NEARLY NIRVANA | **彩虹桥畔** | 虹の橋のたもと | 彩虹起点与终点的柔和静谧之色 | 虹の始まりと終わりのやわらかな静寂色 |  |
| 429 | <img src="swatches/429.svg" width="38" height="18" alt="#C9E1D8"> | `#C9E1D8` | HAPPY PLACE | **幸福栖所** | しあわせの住むところ | 幸福青鸟居住的鸟笼色 | しあわせの青い鳥が暮らすかごの色 |  |
| 430 | <img src="swatches/430.svg" width="38" height="18" alt="#E1E3DC"> | `#E1E3DC` | SERENE SECLUSION | **恬静隐居** | 穏やかな隠遁 | 自给自足的庭院里舒展的柔嫩新芽色 | 自給自足の庭に広がるやわらかな新芽の色 |  |
| 431 | <img src="swatches/431.svg" width="38" height="18" alt="#CCCDD0"> | `#CCCDD0` | OASIS CRUISE | **绿洲巡航** | オアシスクルーズ | 纯白游艇轻盈划出的温柔波浪色 | 真っ白なクルーザーがなめらかに立てる穏やかな波の色 |  |
| 432 | <img src="swatches/432.svg" width="38" height="18" alt="#BECED0"> | `#BECED0` | JUST ZEN | **至纯禅境** | ザ・禅 | 凝神静气通往神秘的禅意之色 | 精神統一が神秘につながる禅の色 |  |
| 433 | <img src="swatches/433.svg" width="38" height="18" alt="#A9B8C0"> | `#A9B8C0` | LUCID DREAMS | **清晰梦境** | はっきり覚えている夢 | 光是想起就心生舒畅的梦境记忆色 | 思い出すだけで心地よい、夢の記憶色 |  |
| 434 | <img src="swatches/434.svg" width="38" height="18" alt="#99B2C0"> | `#99B2C0` | COLLECTED COOL | **酷感私藏** | クールなコレクション | 收集心爱之物，不知不觉形成酷感世界观色 | 好きなものを集めていたら、クールな世界観を形成していた色 |  |
| 435 | <img src="swatches/435.svg" width="38" height="18" alt="#81A9BA"> | `#81A9BA` | OCEAN DRIFT | **碧海漂流** | 海の漂流 | 游历七大洋的海浪终于歇息的欢喜之色 | 七つの海を旅した波の安息の喜び色 |  |
| 436 | <img src="swatches/436.svg" width="38" height="18" alt="#9BBCCC"> | `#9BBCCC` | SKY STILL | **晴空依旧** | 空はまだ | 碧空万里、纹丝不动的天空色 | 真っ青に晴れ渡る、微動だにしない空の色 |  |
| 437 | <img src="swatches/437.svg" width="38" height="18" alt="#B9D6E2"> | `#B9D6E2` | WATERFALL WISHES | **飞瀑祈愿** | 滝の願かけ | 许下心愿、咬牙坚持修行的瀑布色 | 願いをかけて歯を食いしばる、修行の滝の色 |  |
| 438 | <img src="swatches/438.svg" width="38" height="18" alt="#B7C8D5"> | `#B7C8D5` | RIVIERA RETREAT | **出逃里维埃拉** | リヴィエラに逃避行 | 追寻温暖阳光、启程一刻的朝霞色 | あたたかい日差しを求めて出立する瞬間の朝焼けの色 |  |
| 439 | <img src="swatches/439.svg" width="38" height="18" alt="#BFCDE2"> | `#BFCDE2` | BABY BOY | **喜得男宝** | 男の赤ちゃんですよ | 祈愿健康诞生而备好的男宝宝襁褓色 | 元気な誕生を願って準備した、男の子のおくるみの色 |  |
| 440 | <img src="swatches/440.svg" width="38" height="18" alt="#C7C3DE"> | `#C7C3DE` | QUARTZ CALM | **温润水晶** | 穏やかなクォーツ | 历经漫长岁月、漾起神秘微笑的水晶色 | 幾重もの年月を経て、謎めいた微笑を浮かべる水晶の色 |  |

<h3 id="theme-23">23. 午夜（MIDNIGHT）｜No.441–460</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 441 | <img src="swatches/441.svg" width="38" height="18" alt="#363636"> | `#363636` | GARDEN SHADOWS | **庭院暗影** | 庭の影 | 深夜不速之客身披的暗影色 | 深夜の招かれざる来客がまとう色 |  |
| 442 | <img src="swatches/442.svg" width="38" height="18" alt="#393939"> | `#393939` | ZERO HOURS | **午夜零点** | 深夜０時 | 宣告魔法之夜终结的钟声之色 | 魔法の一夜が終わりを告げる鐘の音色 |  |
| 443 | <img src="swatches/443.svg" width="38" height="18" alt="#414245"> | `#414245` | SABLE SOUND | **黑貂足音** | クロテンの音 | 黑貂拂动树叶疾驰而过的暗夜色 | クロテンが木の葉を揺らして駆け抜ける闇色 |  |
| 444 | <img src="swatches/444.svg" width="38" height="18" alt="#3F3C3B"> | `#3F3C3B` | LATE LEAVES | **夜深启程** | 遅くに発つ | 万物入睡后悄然踏上旅途之色 | すべてが寝静まった後にひっそりと旅立つ色 |  |
| 445 | <img src="swatches/445.svg" width="38" height="18" alt="#5C5C5C"> | `#5C5C5C` | FORESTER DUSK | **林居人的黄昏** | 森に住む人の夕暮れ | 为森林拉下夜幕的黄昏开关色 | 夜の帳をおろす森の黄昏スイッチ色 |  |
| 446 | <img src="swatches/446.svg" width="38" height="18" alt="#546063"> | `#546063` | EVENING AFTERGLOW | **暮色四合** | とっぷりと日が暮れて | 留在眼睑后的幸福一天的余韵色 | まぶたの裏に残る幸福な一日の名残色 |  |
| 447 | <img src="swatches/447.svg" width="38" height="18" alt="#394750"> | `#394750` | DIM ATTIC | **幽暗阁楼** | 薄暗い屋根裏 | 被遗忘在阁楼的宝箱钥匙色 | 屋根裏に忘れられた宝箱の鍵色 |  |
| 448 | <img src="swatches/448.svg" width="38" height="18" alt="#465867"> | `#465867` | JAGGED JADE | **棱角翡翠** | ギザギザの翡翠 | 翡翠深处暗暗发光的野性色 | 翡翠の奥で鈍く光る野性の色 |  |
| 449 | <img src="swatches/449.svg" width="38" height="18" alt="#0E5169"> | `#0E5169` | SLEEPING WHALE | **鲸鱼眠息** | クジラの寝息 | 边睡边游的鲸鱼潜意识之色 | 眠りながら泳ぐクジラの無意識色 |  |
| 450 | <img src="swatches/450.svg" width="38" height="18" alt="#504E62"> | `#504E62` | MIDNIGHT INK | **午夜墨水** | 真夜中のインク | 绊了一跤的星星打翻在夜空里的午夜墨水色 | つまづいた星が夜空にこぼした真夜中インク色 |  |
| 451 | <img src="swatches/451.svg" width="38" height="18" alt="#434873"> | `#434873` | NIGHT SWIM | **夜色泳者** | 夜を泳ぐ人 | 当心星星和云朵！如梦似幻的夜空畅游色 | 星と雲にご用心！ 夢心地の夜空の遊泳色 |  |
| 452 | <img src="swatches/452.svg" width="38" height="18" alt="#423961"> | `#423961` | STARLESS SKY | **无星夜空** | 星のない空 | 忙碌的星星们请休息吧。静谧的夜空色 | 多忙な星たちに休息を。 静寂の空色 |  |
| 453 | <img src="swatches/453.svg" width="38" height="18" alt="#433751"> | `#433751` | CINDERELLA'S CURFEW | **灰姑娘的门禁** | シンデレラの門限 | 过了门禁，踮着脚尖溜回房间的紧张色 | 忍び足で部屋に戻る門限後の緊張色 |  |
| 454 | <img src="swatches/454.svg" width="38" height="18" alt="#4C3544"> | `#4C3544` | DARK VEIL | **暗夜面纱** | 暗いベール | 默许秘密出门的暗夜面纱色 | 内緒のお出かけを見逃してくれる暗闇ベール色 |  |
| 455 | <img src="swatches/455.svg" width="38" height="18" alt="#574966"> | `#574966` | LOW CLOUD | **低垂云霭** | 低い雲 | “就到那边转转”，想悄悄降临人间的神明的飞机色 | 「ちょっとそこまで」 地上に降りたい神様の飛行機色 |  |
| 456 | <img src="swatches/456.svg" width="38" height="18" alt="#5B4A44"> | `#5B4A44` | UMBER DUSK | **琥珀暮色** | 琥珀の夕暮れ | 从数亿年的神秘中醒来的琥珀般晚霞色 | 数億年の神秘から目覚めた琥珀のような夕映え色 |  |
| 457 | <img src="swatches/457.svg" width="38" height="18" alt="#483F3D"> | `#483F3D` | NIGHT CAP | **睡帽** | ナイトキャップ | 深沉无际。入睡的仪式色 | どこまでも深く。 眠りの儀式色 |  |
| 458 | <img src="swatches/458.svg" width="38" height="18" alt="#524740"> | `#524740` | REALLY RAVEN | **纯正渡鸦** | 本物のワタリガラス | 终于抵达的暗夜终点站色 | ついに到着した夜の終着地色 |  |
| 459 | <img src="swatches/459.svg" width="38" height="18" alt="#325749"> | `#325749` | FOREST DREAMS | **森林之梦** | 森の夢 | 在森林中做的白日梦的结局色 | 森で見た白昼夢の結末色 |  |
| 460 | <img src="swatches/460.svg" width="38" height="18" alt="#324D3A"> | `#324D3A` | AFTER-DINNER MINT | **餐后薄荷** | 夕食後のミント | 神清气爽！清爽微甜的薄荷茶色 | リフレッシュ！ さっぱり甘いミントティーの色 |  |

<h3 id="theme-24">24. 派对（PARTY）｜No.461–480</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 461 | <img src="swatches/461.svg" width="38" height="18" alt="#CCFF33"> | `#CCFF33` | LIGHTNING STRIKES | **闪光之箭** | 閃光の矢 | 直击心房的一见钟情爱神箭色 | ハート直撃する一目ぼれの恋の矢の色 | 荧光色 |
| 462 | <img src="swatches/462.svg" width="38" height="18" alt="#FFAD5B"> | `#FFAD5B` | BRIGHT FIZZ | **耀眼气泡** | まぶしい泡 | 装作大人模样、第一次喝的蜜桃菲士鸡尾酒色 | 背伸びして、初めて飲んだピーチフィズ色 | 荧光色 |
| 463 | <img src="swatches/463.svg" width="38" height="18" alt="#FF8000"> | `#FF8000` | GLOWING EYES | **熠熠眼眸** | キラキラ光る瞳 | 电流窜过发烫！视线交汇的路口色 | ビビッと発熱！見つめる視線の交差点色 | 荧光色 |
| 464 | <img src="swatches/464.svg" width="38" height="18" alt="#FF6600"> | `#FF6600` | BRAIDED RIBBON | **辫间发带** | 編み込まれたリボン | 倔强的女孩悄悄编进鱼骨辫里的丝带色 | 勝気なあの子がフィッシュボーンヘアに忍ばせたリボン色 | 荧光色 |
| 465 | <img src="swatches/465.svg" width="38" height="18" alt="#FF3300"> | `#FF3300` | BIRTHDAY GIRL | **少女生日会** | 少女のお誕生日会 | HAPPY BIRTHDAY！装满幸福的礼物色 | HAPPY BIRTHDAY！ しあわせがつまった贈り物色 | 荧光色 |
| 466 | <img src="swatches/466.svg" width="38" height="18" alt="#FF0033"> | `#FF0033` | BITTERSWEET ZING | **微甜微苦** | ほろ甘ほろ苦 | 恋爱的博弈，微苦又微甜的漩涡色 | 恋のかけひきはほろ苦ほろ甘スパイラル色 | 荧光色 |
| 467 | <img src="swatches/467.svg" width="38" height="18" alt="#CC0066"> | `#CC0066` | FESTIVAL FANATIC | **狂热庆典** | 熱狂的な祭り | 余温未散的派对之夜狂热色 | 冷めやらぬパーティーの夜の熱狂色 | 荧光色 |
| 468 | <img src="swatches/468.svg" width="38" height="18" alt="#FF0066"> | `#FF0066` | GIRL'S NIGHT | **深夜女子会** | 夜の女子会 | 周五深夜口无遮拦的闺蜜夜话色 | 歯に衣着せぬ金曜深夜のガールズトーク色 | 荧光色 |
| 469 | <img src="swatches/469.svg" width="38" height="18" alt="#FF66CC"> | `#FF66CC` | SHE’S FIERCE | **火辣女友** | 彼女は気が荒い | 防线濒临失守！火辣女友的猛烈示爱色 | 陥落寸前、モーレツ彼女のラブ・アタック色 | 荧光色 |
| 470 | <img src="swatches/470.svg" width="38" height="18" alt="#FF99CC"> | `#FF99CC` | FEELING FLURRY | **悸动难掩！** | 興奮気味！ | 嘴笨女孩藏不住的兴奋红颊色 | 紅潮したほおでわかる口下手あの子の興奮色 | 荧光色 |
| 471 | <img src="swatches/471.svg" width="38" height="18" alt="#660099"> | `#660099` | AWARD CEREMONY | **庆功盛典** | 祝賀会 | 在主宾胸前因喜悦颤抖的花束色 | 主賓の胸で喜びにふるえるブーケ色 | 荧光色 |
| 472 | <img src="swatches/472.svg" width="38" height="18" alt="#8675B4"> | `#8675B4` | WHOOP WHOOP | **好耶！** | ワーイ！ | 心情莫名高涨、忍不住喊“咻咻！”的颜色 | むやみやたらと気持ちがたかぶる「ヒューヒュー！」な色 | 荧光色 |
| 473 | <img src="swatches/473.svg" width="38" height="18" alt="#330099"> | `#330099` | I’LL BE LATE | **今夜或许晚归** | 今夜は遅くなるかも | 尽情狂欢的夜晚过后，想慢慢享受的大人余韵色 | 思い切りはじけた夜に楽しみたい大人の余韻色 | 荧光色 |
| 474 | <img src="swatches/474.svg" width="38" height="18" alt="#6633FF"> | `#6633FF` | JUST FOR YOU | **只为你** | あなたのために | 藏在心底深处、时刻牵挂着你的存在之色 | 心の深いところでいつも想う あなたの存在色 | 荧光色 |
| 475 | <img src="swatches/475.svg" width="38" height="18" alt="#0066CC"> | `#0066CC` | ENDLESS POSSIBILITY | **无限可能** | 無限の可能性 | 夜与晨的夹缝间突然感受到的今日无限可能 | 夜と朝の狭間にふと感じた 今日の無限の可能性 | 荧光色 |
| 476 | <img src="swatches/476.svg" width="38" height="18" alt="#0099FF"> | `#0099FF` | EXPERT ESPRIT | **匠人之魂** | 職人魂 | 专注目光中燃起的沉静斗志色 | 集中した眼差しにともる静かな闘志色 | 荧光色 |
| 477 | <img src="swatches/477.svg" width="38" height="18" alt="#33FF66"> | `#33FF66` | ECSTATIC HAZE | **迷醉薄霭** | 恍惚としたもや | 平息兴奋的月光路标色 | 興奮を鎮める月明かりの道しるべ色 | 荧光色 |
| 478 | <img src="swatches/478.svg" width="38" height="18" alt="#33CC33"> | `#33CC33` | EMERALD NIGHTS | **祖母绿之夜** | エメラルドの夜 | 搅动天空、飘扬的极光帘幕色 | 天をかき混ぜてなびくオーロラのカーテン色 | 荧光色 |
| 479 | <img src="swatches/479.svg" width="38" height="18" alt="#66FF00"> | `#66FF00` | LIME YOURS | **专属青柠** | あなたのライム | 适合天然系女孩小麦肤色的泳装色 | 天然娘の小麦肌に似合う水着の色 | 荧光色 |
| 480 | <img src="swatches/480.svg" width="38" height="18" alt="#FFFF66"> | `#FFFF66` | CARNIVAL FLOWERS | **嘉年华之花** | カーニバルの花 | 沐浴欢呼声，灿烂闪耀的嘉年华花朵色 | 歓声を浴びてさんさんと輝くカーニバルフラワー色 | 荧光色 |

<h3 id="theme-25">25. 星辉（STARLIGHT）｜No.481–500</h3>

| No. | 色块 | 色值 | 英文名 | 中文简名 | 日文名（官方INS） | 中文长名 | 日文名（官方博客/随附信息卡） | 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 481 | <img src="swatches/481.svg" width="38" height="18" alt="#828282"> | `#828282` | POMEGRANATE ILLUSION | **石榴幻影** | ざくろイリュージョン | 静待隐秘热情绽放的石榴果皮小心思色 | 秘めたパッションの開花を待つ果皮のたくらみ色 | 金属色 |
| 482 | <img src="swatches/482.svg" width="38" height="18" alt="#A1B2A8"> | `#A1B2A8` | DOVE DIVE | **振翅鸽群** | 飛び立つ鳩の群れ | 鸽子恋人们的浪漫轨迹色 | ハトの恋人たちのロマンティックな軌跡色 | 金属色 |
| 483 | <img src="swatches/483.svg" width="38" height="18" alt="#807EAF"> | `#807EAF` | SEABED BEAUTY | **海底佳人** | 海底の美女 | 海底美人们的泡沫私语色 | 海底の美女たちのシャボンのささやき色 | 金属色 |
| 484 | <img src="swatches/484.svg" width="38" height="18" alt="#C9C7B9"> | `#C9C7B9` | MINERAL MAGIC | **矿物魔法** | ミネラルの魔法 | 让我心神不宁的质朴女孩，毫无防备的迷人气息色 | 僕を悩ませる素朴なあの子の無防備なフェロモンの色 | 金属色 |
| 485 | <img src="swatches/485.svg" width="38" height="18" alt="#748CA5"> | `#748CA5` | AQUAMARINE ENVY | **海蓝宝石的妒意** | アクアマリンの嫉妬 | 月光抚慰下不由滑落的人鱼眼泪色 | 月灯りの慰めに思わずこぼれた人魚の涙色 | 金属色 |
| 486 | <img src="swatches/486.svg" width="38" height="18" alt="#A583AA"> | `#A583AA` | BLUEBELL BREAK | **蓝铃花假日** | ブルーベルの休日 | 诱人入眠的蓝铃花小憩绒毯色 | 眠りに誘うブルーベルのうたた寝絨毯色 | 金属色 |
| 487 | <img src="swatches/487.svg" width="38" height="18" alt="#BCA6AD"> | `#BCA6AD` | VIOLET RAINDROPS | **紫罗兰雨滴** | バイオレットの雨粒 | 落满掌心的紫罗兰花瓣祝福色 | てのひらに降り積もるすみれの花びらの祝福色 | 金属色 |
| 488 | <img src="swatches/488.svg" width="38" height="18" alt="#D69FAF"> | `#D69FAF` | PERIWINKLE HAZE | **蔓长春花薄霭** | ツルニチニチソウのかすみ | 映出温柔追忆的薄霞银幕色 | やさしい追憶を映し出す薄霞のスクリーン色 | 金属色 |
| 489 | <img src="swatches/489.svg" width="38" height="18" alt="#9B8F80"> | `#9B8F80` | LAVISHED LUCK | **好运纷至** | 次々訪れる幸運 | 从天而降、毫不吝啬的幸运色 | 空から降りそそぐ惜しみない幸運色 | 金属色 |
| 490 | <img src="swatches/490.svg" width="38" height="18" alt="#A0A0A0"> | `#A0A0A0` | CHERRY CRYSTAL | **樱桃水晶** | チェリー・クリスタル | 与命运之人一起绽放的喜悦樱桃色 | 運命の相手と咲くよろこびのチェリー色 | 金属色 |
| 491 | <img src="swatches/491.svg" width="38" height="18" alt="#BAB9B6"> | `#BAB9B6` | JACARANDA SNOW | **蓝花楹飞雪** | ジャカランダの雪 | 蓝花楹花瓣纷飞飘落的转瞬即逝之色 | 舞い散るジャカランダの花弁の儚さ色 | 金属色 |
| 492 | <img src="swatches/492.svg" width="38" height="18" alt="#AF9B8B"> | `#AF9B8B` | SPELLBOUND SPARKLE | **咒语星芒** | おまじないのキラキラ | 从念咒语的嘴边洒落的闪闪微光色 | おまじないを唱える口元からこぼれるキラキラ色 | 金属色 |
| 493 | <img src="swatches/493.svg" width="38" height="18" alt="#AFA569"> | `#AFA569` | FAIRY FOREST | **精灵之森** | 妖精の森 | 追逐精灵的少年柔软发丝色 | 妖精を追いかける少年の柔らかな髪の色 | 金属色 |
| 494 | <img src="swatches/494.svg" width="38" height="18" alt="#B78B32"> | `#B78B32` | CALM COPPER | **沉静古铜** | 静かな銅 | 与趁手铜杯日久相伴的信赖色 | 手になじんだコッパーカップとの信頼関係の色 | 金属色 |
| 495 | <img src="swatches/495.svg" width="38" height="18" alt="#A5894A"> | `#A5894A` | LEAFY WANDER | **漫游叶片** | さまよう葉っぱ | 赴风之约、脚步轻盈飘荡的叶片色 | 風との逢瀬に足どり軽くたゆたう葉っぱ色 | 金属色 |
| 496 | <img src="swatches/496.svg" width="38" height="18" alt="#BE8C41"> | `#BE8C41` | MOONLIGHT CHARM | **月光魅惑** | 月明かりの誘惑 | 胜负在满月之夜！月光诱惑的开关色 | 勝負は満月の夜に！ 月明かりの誘惑スイッチ色 | 金属色 |
| 497 | <img src="swatches/497.svg" width="38" height="18" alt="#D1955A"> | `#D1955A` | ORCHID SHIMMER | **幽兰流光** | 蘭の煌めき | 裹着高雅气质的淑女妩媚色 | 気品でコーティングした淑女の妖艶色 | 金属色 |
| 498 | <img src="swatches/498.svg" width="38" height="18" alt="#8BBCB2"> | `#8BBCB2` | EVERGREEN GULLY | **绿荫水道** | 緑に包まれる水路 | 描绘细长峡谷的常绿路标色 | 細い峡谷をなぞる常緑の道しるべ色 | 金属色 |
| 499 | <img src="swatches/499.svg" width="38" height="18" alt="#A3BDC1"> | `#A3BDC1` | LAGOON SWOON | **潟湖迷醉** | ラグーンの気絶 | 被珊瑚礁拥抱的恍惚乐园色 | サンゴ礁に抱かれた恍惚の楽園色 | 金属色 |
| 500 | <img src="swatches/500.svg" width="38" height="18" alt="#B5A895"> | `#B5A895` | MYSTIC MOOD | **神秘意境** | 神秘のムード | 已无需言语的神秘静谧之色 | もはや言葉はいらない神秘的な静謐色 | 金属色 |
