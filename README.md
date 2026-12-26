# UI集结库 · 一键复制使用

73 个真代码 UI 动效演示，零依赖、纯 HTML/CSS/JS，每个演示一个独立文件，双击就能打开运行，复制代码粘进自己项目就能用。

在线体验：https://ui-motion-library-regional-yak-d5gxs23kb19e5356e.webapps.tcloudbase.com/

## 简介

光标拖尾、磁吸按钮、极光背景、灵动岛、果冻弹簧……73 个能直接互动的 UI 动效，全部是真代码活组件，不是截图或视频。分类筛选、搜索、一键复制，手机和电脑都能打开。想给页面加点动效，挑一个复制走就行。

## 怎么用

- **看全部**：打开根目录 `index.html`，就是完整的 UI集结库网页（分类筛选、搜索、一键复制做法都在里面）。
- **用单个**：进 `demos/` 文件夹，每个演示一个 `.html` 文件，单独打开就能玩；把文件里的 `<style>` 和 `<script>` 段复制到你的页面即可，示例文字都是通用的，换成自己的内容。
- **查清单**：`demos.json` 是机器可读的 73 项索引（编号/名称/分类/来源/说明）。

## 部署成公开网页（Cloudflare）

本仓库根目录就是一个可直接部署的静态站，不需要构建：

1. Cloudflare 控制台 → Workers & Pages → 创建 → 上传资产（或连接 Git 仓库）。
2. 把本仓库全部文件上传（至少 `index.html` + `demos/` + `demos.json`）。
3. 在该 Worker/Pages 的「自定义域」里绑定自己的域名即可。

也可以用命令行：`npx wrangler deploy`（已备好 `wrangler.toml`，部署前把里面的 `name` 改成自己的项目名）。

## 73 个演示清单


### 光标实验室

| # | 演示 | 来源 | 效果 |
|---|---|---|---|
| 1 | [拖尾](demos/01-cursor-trail.html) | 自研 | 滑动时生成彩色圆点拖尾，缩小上浮淡出 |
| 2 | [点击波纹](demos/02-click-ripple.html) | 自研 | 点击处圆环波纹扩散淡出 |
| 3 | [磁吸](demos/03-magnetic-button.html) | 自研 | 指针靠近时按钮被轻微吸向指针，位移封顶 |
| 4 | [iPad吸附](demos/04-ipad-cursor.html) | 苹果风 | 方块光标靠近按钮时吸附并变形贴合按钮 |
| 5 | [星星拖尾](demos/05-star-trail.html) | 自研 | 划过撒金色星星，旋转上升淡出 |
| 6 | [泡泡拖尾](demos/06-bubble-trail.html) | 自研 | 划过冒出描边泡泡上浮放大淡出 |
| 7 | [涂抹残影](demos/07-smear-trail.html) | 自研 | 划过留下紫青渐变涂抹条并横向拉伸淡出 |

### 组件源图鉴

| # | 演示 | 来源 | 效果 |
|---|---|---|---|
| 8 | [动画文字与背景（流光扫过标题）](demos/08-shine-title.html) | React Bits | 渐变流光在标题文字内循环扫过 |
| 9 | [聚光灯/3D卡/Bento](demos/09-spotlight-3d-card.html) | Aceternity | 划过卡片时聚光跟随指针且卡片3D倾斜 |
| 10 | [克制的微交互（数字滚动）](demos/10-count-up.html) | Motion Primitives | 数字以 easeOutCubic 滚动到目标值，可点再滚一次 |
| 11 | [苹果味的成品件（苹果开关）](demos/11-apple-switch.html) | Cult UI | 开关滑块带回弹滑动，开启变绿 |
| 12 | [给现有组件加动画（手风琴）](demos/12-accordion.html) | Animate UI | 内容高度平滑展开/收起，箭头旋转180度 |
| 13 | [AI界面特效（思考光球+边框光束）](demos/13-thinking-orb.html) | Libraries.dev | 彩色光球旋转脉冲，胶囊边框有光束绕行 |

### 苹果风动效

| # | 演示 | 来源 | 效果 |
|---|---|---|---|
| 14 | [果冻+弹簧网](demos/14-jelly-spring-net.html) | 自研 | 方块坠落触网压扁、网下陷、回弹过冲后落定，可重播 |
| 15 | [弹簧物理](demos/15-spring-physics.html) | 苹果风 | 调劲度/阻尼滑杆，小球以弹簧积分弹向另一端并过冲 |

### 背景实验室

| # | 演示 | 来源 | 效果 |
|---|---|---|---|
| 16 | [极光渐变](demos/16-aurora-bg.html) | 自研 | 三团彩色光晕缓慢漂移变色，适合 Hero 大标题底 |
| 17 | [点阵网格](demos/17-dot-grid-bg.html) | Aceternity | 细点阵打底，一团光晕左右扫过 |
| 18 | [等高线地形](demos/18-contour-bg.html) | 自研 | 同心线圈扩散如地图等高线 |

### 竖屏动效

| # | 演示 | 来源 | 效果 |
|---|---|---|---|
| 19 | [竖屏动效节奏](demos/19-vertical-rhythm.html) | 自研 | 1080×1920节奏：1秒钩子、五章推进、胶囊字幕、五段进度条 |

### Logo规范

| # | 演示 | 来源 | 效果 |
|---|---|---|---|
| 20 | [Logo规范测试台](demos/20-logo-testbench.html) | 自研 | 拖动改 Logo 尺寸、切黑底反白、套圆形头像裁切、看16px小尺寸 |

### 文字

| # | 演示 | 来源 | 效果 |
|---|---|---|---|
| 21 | [打字机](demos/21-typewriter.html) | React Bits · TextType | 等宽字逐格打出，末尾光标闪 |
| 22 | [逐字弹跳](demos/22-split-bounce.html) | React Bits · Split Text | 每个字错开延迟上下弹跳 |
| 23 | [渐变流动字](demos/23-gradient-text.html) | React Bits · Gradient Text | 彩虹渐变在字内流动 |
| 24 | [模糊揭示](demos/24-blur-reveal.html) | Motion Primitives · Text Effect | 文字从模糊到清晰并上浮入场 |
| 25 | [词语轮播](demos/25-word-rotator.html) | 落地页 Hero 常用 | 固定句式中关键词纵向滚动轮换 |

### 按钮控件

| # | 演示 | 来源 | 效果 |
|---|---|---|---|
| 26 | [液态填充按钮](demos/26-liquid-button.html) | Libraries.dev 液态感 | 悬停/点按时液体从底部涨起 |
| 27 | [描边绘制按钮](demos/27-border-draw-button.html) | Aceternity · Hover Border | 边框像画笔绕一圈完整画出闭合 |
| 28 | [加载变形按钮](demos/28-loading-button.html) | Cult UI · Loading | 点击缩成圆转圈，完成后变绿打勾 |
| 29 | [滑动解锁](demos/29-slide-unlock.html) | 苹果滑动接听同款 | 拖滑块到头变绿解锁，拖回左边重新上锁 |
| 30 | [长按确认](demos/30-hold-confirm.html) | 防误触设计 | 按住不放进度涨满才确认 |
| 31 | [滑动分段控件](demos/31-segmented-control.html) | 苹果分段控件 | 拖动滑块松手吸附最近一项，也可直接点选 |
| 32 | [星级评分](demos/32-star-rating.html) | 评价控件 | 点星星左侧全亮并带弹跳 |
| 33 | [数量步进器](demos/33-stepper.html) | 购物车控件 | 点加减数字从上方跳落换新值 |

### 卡片布局

| # | 演示 | 来源 | 效果 |
|---|---|---|---|
| 34 | [Bento便当格](demos/34-bento-grid.html) | Aceternity · Bento Grid | 大小格拼版式，主格跨两行 |
| 35 | [堆叠卡片](demos/35-stacked-cards.html) | Cult UI 卡片组 | 点一下三张卡扇形展开 |
| 36 | [翻转卡](demos/36-flip-card.html) | 3D Card 变体 | 点击3D翻面看背面 |
| 37 | [展开卡](demos/37-expand-card.html) | Cult UI · Expandable | 点标题平滑展开/收起详情 |
| 38 | [骨架屏](demos/38-skeleton.html) | 加载占位 | 数据未到先占位，微光扫过灰条 |
| 39 | [视差星层](demos/39-parallax-stars.html) | Aceternity · Hero Parallax | 划过时星层按远近不同幅度偏移 |
| 40 | [毛玻璃卡](demos/40-glass-card.html) | 苹果材质 | 半透明加背景模糊压在彩色底上 |
| 41 | [旋转渐变边框](demos/41-rotating-border.html) | Libraries.dev 光束变体 | 彩虹渐变边框持续旋转 |

### 反馈状态

| # | 演示 | 来源 | 效果 |
|---|---|---|---|
| 42 | [Toast堆叠](demos/42-toast-stack.html) | 通知反馈 | 点按钮通知逐条弹入堆叠 |
| 43 | [进度环](demos/43-progress-ring.html) | 活动圆环同款 | 圆环动画画到75%，点舞台重播 |
| 44 | [条纹进度条](demos/44-striped-progress.html) | 上传进度 | 斜纹流动且宽度涨到78%，点重播 |
| 45 | [在线脉冲点](demos/45-online-pulse.html) | 状态指示 | 绿点加扩散光圈表示在线直播 |
| 46 | [成功打勾绘制](demos/46-success-check.html) | 支付成功页 | 圆圈和勾逐笔绘制，点重播 |
| 47 | [错误摇晃](demos/47-error-shake.html) | 表单校验 | 输入框留空提交时红框摇晃 |
| 48 | [徽章弹跳](demos/48-badge-bounce.html) | 未读数 | 点击数字+1且徽章弹一下 |
| 49 | [铃铛摇摆](demos/49-bell-swing.html) | 通知图标 | 点铃铛绕顶部支点衰减摇摆 |

### 导航浮层

| # | 演示 | 来源 | 效果 |
|---|---|---|---|
| 50 | [底部导航指示器](demos/50-bottom-nav.html) | 移动端 Tab 栏 | 白色指示块滑到选中项 |
| 51 | [标签页下划线](demos/51-tab-underline.html) | Animate UI · Tabs | 下划线跟随选中标签滑动 |
| 52 | [侧边抽屉](demos/52-side-drawer.html) | 移动端菜单 | 点菜单抽屉从左边滑出 |
| 53 | [弹窗缩放](demos/53-modal-zoom.html) | Animate UI · Dialog | 弹窗带回弹放大出现，遮罩淡入 |
| 54 | [工具提示](demos/54-tooltip.html) | Animate UI · Tooltip | 悬停或点按提示从上方弹出 |
| 55 | [下拉菜单](demos/55-dropdown.html) | Animate UI · Dropdown | 菜单从按钮下方带缩放展开 |
| 56 | [面包屑](demos/56-breadcrumb.html) | 层级导航 | 当前位置胶囊高亮，路径一眼可见 |
| 57 | [程序坞放大](demos/57-dock-magnify.html) | macOS Dock / React Bits | 悬停图标放大隆起，邻居跟随 |

### 背景氛围

| # | 演示 | 来源 | 效果 |
|---|---|---|---|
| 58 | [极光背景](demos/58-aurora-wall.html) | React Bits · Aurora | 三团彩光缓慢流动变色 |
| 59 | [点阵网格](demos/59-dot-grid-wall.html) | Aceternity 点阵底 | 细点阵打底营造科技感 |
| 60 | [星空闪烁](demos/60-starfield.html) | 夜空背景 | 星星错开延迟闪烁 |
| 61 | [波浪底](demos/61-wavy-bg.html) | Aceternity · Wavy | 两层波浪错速漂移 |
| 62 | [噪点颗粒](demos/62-noise-grain.html) | 胶片质感 | 细颗粒跳动去掉数码塑料感 |
| 63 | [光晕跟随](demos/63-glow-follow.html) | 聚光灯背景 | 手指/鼠标划过光晕跟随 |
| 64 | [放射光线](demos/64-rays-bg.html) | 海报/抽奖背景 | 放射光线缓慢旋转 |
| 65 | [透视网格地面](demos/65-perspective-grid.html) | 复古未来风 | 透视网格地面向观者推进 |

### 苹果风

| # | 演示 | 来源 | 效果 |
|---|---|---|---|
| 66 | [灵动岛展开](demos/66-dynamic-island.html) | Cult UI · Dynamic Island | 点黑岛展开露出录音状态 |
| 67 | [通知堆叠展开](demos/67-notification-stack.html) | iOS 通知中心 | 点一下三条堆叠通知展开 |
| 68 | [橡皮筋滚动](demos/68-rubber-scroll.html) | iOS 列表回弹 | 下拉列表松手弹回 |
| 69 | [弹性列表](demos/69-elastic-list.html) | iOS 按压反馈 | 点任意行压扁再弹回 |
| 70 | [照片放大](demos/70-photo-zoom.html) | iOS 照片查看 | 点照片平滑放大，再点还原 |
| 71 | [控制中心开关](demos/71-control-center.html) | iOS 控制中心 | 点圆钮开关放大变蓝 |
| 72 | [亮度滑杆](demos/72-brightness-slider.html) | iOS 亮度调节 | 拖滑杆太阳变大变亮 |
| 73 | [大标题滚动收缩](demos/73-large-title.html) | iOS 大标题 | 框内下滚大标题收缩成导航栏样式 |
## 说明

- 演示为代码活组件，不是截图或视频；页面里另有液态玻璃放大镜、设计系统数字等交互，未计入 73。
- 来源与授权：React Bits / Animate UI 为 MIT + Commons Clause；Aceternity 为自有许可，不可转分发其源码（本仓库演示为按效果自研实现，非其源码）；Motion Primitives / Cult UI / Libraries.dev 库为 MIT。用在商业项目前请再核对各来源的最新授权。
- 全部示例文字为通用示例，不含任何个人或地域内容。
