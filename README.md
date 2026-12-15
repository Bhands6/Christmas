# 圣诞树 · 情话答题

一棵会发光的 3D 圣诞树，配上「情话申请书」答题互动。打开页面先看到旋转的圣诞树，选择是否上传照片，然后进入「照片展示 → 答题」的循环，5 道题走完出成绩单。

在线预览：<https://christmas-quiz-tree.app.workbuddy.host/?sharecode=QGBLYFOMKS>

## 功能特性

- **3D 圣诞树**：Three.js 场景，11500 根松针、彩球、灯串、星星、礼物盒、雪花与萤火虫，UnrealBloom 辉光后期。
- **选择性辉光**：星星、灯泡、礼物照常发光；上传的照片从 bloom 计算中排除，永远清晰不泛光。
- **照片挂树**：最多 5 张，上传后变成树上的相框，始终正面朝向镜头、不自转、不飘出树身范围。
- **自动流程**：开场选择 → 3 秒逐渐散开礼物 → （照片展开 1.4 秒、停留 3 秒、收回 1.4 秒 → 出题）× 5 → 成绩单。
- **情话答题卡**：20 道情话题库随机抽 5 道，15 秒/题，熊猫敲锤动画、彩纸、连击加分、四档评级。
- **背景音乐**：本地 MP3 循环播放，右上角 ♪ 开关。
- **响应式**：桌面、平板、手机竖屏/横屏适配；支持上传照片、缩放旋转，保留手势控制入口。

## 交互流程

| 步骤 | 行为 |
|---|---|
| 1 | 加载动画（0.8 秒）后弹出开场卡片，选「添加照片」或「不添加，直接开始」 |
| 2 | 树持续旋转，礼物与挂饰在 3 秒内逐渐散开 |
| 3 | 有照片时：逐张从树上展开到屏幕正中，停留 3 秒后收回；无照片则跳过 |
| 4 | 出一道题，点选或按 A/B/C/D 作答，反馈停留 2.2 秒 |
| 5 | 题目淡出收回 1 秒 → 树继续转 3 秒 → 回到步骤 3，共 5 轮 |
| 6 | 成绩单：得分、最高连击、平均用时，可「再申请一次」或「回到圣诞树」 |

## 技术栈

- 单文件 HTML，内嵌 CSS / JS，无构建步骤
- Three.js 0.160.0（importmap 从 jsDelivr CDN 加载）
- 后处理：EffectComposer + RenderPass + UnrealBloomPass + ShaderPass + OutputPass（双 composer 实现选择性辉光）
- Web Audio / HTML5 `<audio>` 背景音乐
- 字体：Google Fonts（Ma Shan Zheng、ZCOOL KuaiLe）
- 匿名访问统计：WorkBuddy Analytics CDN

## 文件结构

```
.
├── noel-threejs-christmas-tree-pro-fixed.html   # 主页面（单文件应用）
├── jingle-bells.mp3                             # 背景音乐（由 FLAC 转 192kbps MP3）
├── README.md                                    # 本说明
└── .gitignore                                   # 忽略 *.bak*.html 与 .workbuddy/
```

`*.bak-*.html` 是开发过程中的快照备份，不入库、不参与部署。

## 本地运行

因为是 ES module + importmap，需要通过 HTTP 打开（不能直接双击 `file://`）：

```bash
cd F:/UE/Christmas
python -m http.server 8000
# 浏览器打开 http://localhost:8000/noel-threejs-christmas-tree-pro-fixed.html
```

> 环境提示：本机 PATH 里的 `python` 可能是 Python 2，建议用 `py -3 -m http.server 8000`。

## 部署

- 静态站点，入口 `noel-threejs-christmas-tree-pro-fixed.html`，`jingle-bells.mp3` 需一同上传。
- 已部署到 WorkBuddy 应用（见顶部链接），目录 `F:/UE/Christmas`。
- GitHub 仓库：`git@github.com:Bhands6/Christmas.git`，主分支 `main`。

## 注意事项

- 依赖外网 CDN（Three.js、Google Fonts、Analytics），离线时 3D 场景与字体无法正常加载。
- 背景音乐需用户交互后才能播放（浏览器自动播放策略），点开场按钮即启动；右上角可静音。
- 上传照片只在当前会话生效，不持久化到服务器。
