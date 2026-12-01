# Co-create · 第 1 组工作室

> 一群真实的人，两款虚构的 AI 概念产品。让每一个脑洞，都能找到回声。

这是**北辰青年第四期 AI 线上实习第 1 组**的交互式工作室网站。2026 年 11 月 7 日，一场《根本没有这样的 AI 产品发布会》把大家聚在一起；我们从日常烦恼出发，在两间临时研发室里把独立的想法变成共同的脑洞，并最终做成这个可以浏览、搜索、对话和观看的网站。

网站包含五个章节：**首页、团队成员、产品展厅、共创故事、联系我们**。首页是一颗可交互的动态星云；团队章节用 3D 名片墙呈现 32 位伙伴；产品展厅提供两款可完整体验的情绪 AI 概念原型；共创故事复盘了四幕圆桌会；联系页面集中展示经确认的公开联系渠道。

> 两款产品都是圆桌会共创出的**概念原型**，不是已经上线的商业服务；角色、成员资料与联系方式均按本人确认的范围公开。

- **在线网站**：<https://beichen-group1-co-create.pages.dev/>
- **代码仓库**：<https://github.com/motoyatiago-cpu/beichen-task-cowork>
- **部署说明**：[docs/CLOUDFLARE_DEPLOYMENT.md](docs/CLOUDFLARE_DEPLOYMENT.md)

## 目录

- [项目简介](#项目简介)
- [功能特性](#功能特性)
- [技术栈](#技术栈)
- [快速开始](#快速开始)
- [项目架构](#项目架构)
- [数据、媒体与隐私](#数据媒体与隐私)
- [测试与验收](#测试与验收)
- [构建与部署](#构建与部署)
- [文档索引](#文档索引)
- [开发约定](#开发约定)
- [已知边界](#已知边界)

## 项目简介

**为什么做这个网站？** 这场实习的作业不是一份 PPT，而是一个真正可以被打开、被操作、被分享的作品。我们想验证一件事：一群人在两天里临时组成的团队，能不能把「想让别人被听见」这个模糊的念头，做成看得见、点得动的产品。

**网站做了什么？**

- 把 32 位成员变成一面可搜索、可翻转、可认识的立体名片墙；
- 把两次秘密研发室的成果做成两款可以实际体验的产品：**回音结**与**把感受剪成片**；
- 把圆桌会的四个瞬间整理成一条可回看的共创时间线；
- 用 Three.js 星云、章节切换与大量微交互，让「逛一个小组网站」变得像在逛一个真实的小工作室；
- 全程保持无后端、无账号、无广告：打开即用，数据尽量留在本地。

**设计基调**：深夜蓝紫的星云、奶油色的文字、三组人物色调（薰衣草 / 粉 / 青），以及「回声」「同频」「脑洞」这些属于第 1 组的词。页面在 320px–1440px 之间都可正常浏览，并尊重系统的「减少动态效果」设置。

## 功能特性

### 01 · 星云首页

- 基于 Three.js 的实时星云场景：星点、光晕与流星在页面上持续缓慢漂浮。
- 使用固定种子的伪随机数生成星点分布，每次刷新保持相同的构图。
- 尊重 `prefers-reduced-motion`：系统开启减少动态效果时自动降低或停止运动。
- 主标题、副标题与两个入口（进入工作室 / 看看我们的脑洞）均为真实 DOM 文案，可直接被搜索引擎与读屏软件读取。

### 02 · 32 人立体成员墙

- 使用 `CSS3DRenderer` 把真实 HTML 卡片排成透视网格，按屏宽自动切换 6 / 5 / 4 / 3 / 2 列。
- 名片带轻微漂浮动画，可随时暂停；支持按昵称、关键词、技能与角色搜索，实时显示结果数量。
- 点击名片打开原生 `<dialog>`：支持 Escape 关闭、Tab 焦点循环、关闭后焦点回到触发按钮。
- 成员详情内可查看个人简介、关键词与获选图库（55 张图片覆盖 29 位成员，图库按需加载，无图的成员不会出现空栏）。
- 头像加载失败时自动回退为姓名首字，不伪造照片；成员顺序只影响展示，不改变原始编号与媒体映射。

### 03 · 产品展厅

| 产品 | 定位 | 体验要点 |
| --- | --- | --- |
| **回音结** | 深夜情绪解码器 | 本地解码、断网可用、内容留在设备中；可进入共鸣页与十位人物对话，也可选择接入 AI 文学回声 |
| **把感受剪成片** | 个人情绪影像生成器 | 从一句感受出发，选画面、定节奏、回答两道问题，生成可导出的短片与海报；素材与生成均在本地完成 |

两款产品都以独立静态页面提供完整体验，从产品卡片可直达；主站只负责介绍与入口，不把体验逻辑耦合进 React 主包。

### 04 · 回音结 · AI 文学回声

在原「共鸣」体验中增加**本地 / AI** 双模式：

- AI 模式通过标准 Custom Element `<echo-literary-chat persona-id="…">` 接收当前人物，不读取原页面的框架实例。
- 十位人物的设定原样来自 `public/experiences/echo-knot/literary/personas.json`，按人物独立隔离会话：每人最多保留 40 条消息，请求只带最近 20 条、最多 12,000 字符。
- 使用用户自己填写、兼容 OpenAI Chat Completions 的 **HTTPS** 接口；API Key 只保存在当前页面内存，刷新需重填，不写入 `localStorage`。
- 超时、空响应、HTTP 异常、跨域失败都有明确提示，并可一键返回本地回声，不插入伪造的 AI 回应。
- 没有团队共享 Key、没有代理与后端；未配置时默认停留在本地模式。

### 05 · 共创故事

- 四幕时间线：先吃一口 → 敲敲房门 → 秘密研发 → 大幕拉开，复盘从美食墙到产品发布会的完整过程。
- 附手绘四格时间线与 A 组概念产品卡两张共创素材，按需展开。
- 可跳转到独立的「四格时间线」互动页面，完整回看当天发生了什么。

### 06 · 联系我们

- 集中展示 6 位伙伴经本人确认的公开邮箱卡片，点击即可发信。
- 成员名片中的联系方式仅呈现已获授权、已填写的字段，空项不编造。

### 07 · 无障碍与移动端

- 顶部提供「跳到团队成员」跳转链接；导航同时支持鼠标、键盘与触屏。
- 原生 `<dialog>` 焦点管理、可读的 `aria-label`、搜索结果 `role="status"`。
- 全局响应式：320 / 375 / 390 / 768 / 1024 / 1440px 均无横向溢出；手机端提供常驻导航。
- 减少动态效果、图片懒加载、失败回退均已覆盖。

## 技术栈

| 类别 | 选型 | 说明 |
| --- | --- | --- |
| 框架 | React 19 + TypeScript 7 | 组件化页面、严格类型 |
| 构建 | Vite 8 | 开发服务器与生产打包，`base: './'` 便于子路径托管 |
| 3D | Three.js 0.187 | 星云场景与 `CSS3DRenderer` 立体名片墙 |
| 样式 | 原生 CSS | CSS 变量、章节卡片、局部样式文件，无 UI 组件库 |
| 路由 | 原生 Hash | `#home` / `#team` / `#products` / `#story` / `#contact`，无路由库 |
| 测试 | Node Test Runner + Playwright | 单元测试与桌面/手机浏览器验收 |
| 部署 | Cloudflare Pages | 手动 Direct Upload，非 Git 自动部署 |

运行环境：**Node.js ≥ 22.12**（本次验证使用 Node 24）。

## 快速开始

```bash
npm ci
npm run dev
```

打开终端提示的本机地址即可。常用命令：

| 命令 | 作用 |
| --- | --- |
| `npm run dev` | 启动 Vite 开发服务器 |
| `npm run build` | 类型检查并生成生产构建到 `dist/` |
| `npm run preview` | 预览生产构建 |
| `npm run test:unit` | 运行 13 项 Node 单元测试 |
| `npm run test:e2e` | 运行 Playwright 桌面 + 手机用例 |
| `npm run test:patch` | 桥接校验 + 构建 + 单元测试 + 发布/审核两套浏览器测试 |
| `npm run test:echo` | 桥接校验 + 构建 + 单元测试 + 回音结浏览器测试 |

> Playwright 用例会自行启动对应端口的服务；也可通过 `PLAYWRIGHT_CHANNEL=msedge` 指定本机浏览器通道。

## 项目架构

### 架构总览

```
浏览器地址栏（Hash 路由）
        │
        ▼
     src/main.tsx（挂载 React）
        │
        ▼
      src/App.tsx（页面壳 / Hash 同步 / 全局点击代理）
        │
        ├── Navigation（五区导航、当前章节高亮）
        │
        └── ChapterDeck（章节舞台与切换动效）
              ├── ChapterField（章节背景层）
              ├── Hero（星云首页）
              ├── TeamSection
              │     └── MemberWall（搜索 / 暂停 / 空状态）
              │           ├── MemberGallery（Three.js CSS3D 立体名片墙）
              │           └── MemberCard（原生 dialog + 图库 + 联系方式）
              └── ModuleSlots
                    ├── Products（回音结 / 把感受剪成片）
                    ├── Story（四幕时间线 + 共创素材）
                    └── Contact（6 位联系人卡片）
```

主站之外，三个独立静态体验放在 `public/experiences/`，由 Vite 原样复制、不经 React 打包：

```
public/experiences/
├── echo-knot/      回音结（单文件应用 + 可回滚的文学 AI 桥接模块）
├── feeling-film/   把感受剪成片（原生 HTML/CSS/JS）
└── story/          四格时间线互动页
```

### 目录结构

```
Co-create/
├─ index.html                    # 入口 HTML（标题、描述、主题色）
├─ package.json                  # 依赖与脚本
├─ vite.config.ts                # Vite 配置（相对 base）
├─ playwright*.config.ts         # 三套浏览器测试配置
├─ src/
│  ├─ main.tsx                   # React 挂载与全局样式引入
│  ├─ App.tsx                    # Hash 路由、导航点击代理、页面骨架
│  ├─ components/
│  │  ├─ Navigation.tsx          # 五区导航
│  │  ├─ Hero.tsx                # 首页文案与入口
│  │  ├─ NebulaScene.tsx         # Three.js 星云 / 流星
│  │  ├─ ChapterDeck.tsx         # 章节舞台与激活状态
│  │  ├─ ChapterField.tsx        # 章节背景层
│  │  ├─ TeamSection.tsx         # 团队介绍与成员墙容器
│  │  ├─ MemberWall.tsx          # 搜索、暂停、空状态、选中状态
│  │  ├─ MemberGallery.tsx       # CSS3DRenderer 立体名片墙
│  │  ├─ MemberCard.tsx          # 成员名片 dialog、图库、联系方式
│  │  ├─ MemberPhotos.tsx        # 图库查看器
│  │  └─ Icon.tsx                # 内联图标
│  ├─ features/
│  │  ├─ products/               # 产品展厅（Products.tsx + products.css）
│  │  └─ story/                  # 共创故事（Story.tsx、StoryMaterials.tsx、story.css）
│  ├─ integration/
│  │  └─ ModuleSlots.tsx         # 产品 / 故事 / 联系三章的接入层
│  ├─ data/
│  │  ├─ copy.ts                 # 工作室名称、口号、简介、导航、公开联系人
│  │  ├─ members.ts              # 32 位成员名册与头像映射
│  │  ├─ memberPresentation.ts   # 展示顺序与联系人合并
│  │  ├─ memberContacts.ts       # 已获授权的联系方式
│  │  └─ memberGalleries.ts      # 获选图库与故事素材映射
│  ├─ hooks/
│  │  └─ useMemberMedia.ts       # 图库 / 素材按需加载
│  ├─ types/
│  │  └─ member.ts               # Member 类型定义
│  └─ styles/                    # global / home / team / chapter 样式
├─ public/
│  ├─ art/                       # 星云与月亮插画
│  ├─ team/avatars/              # 32 张统一视觉头像
│  ├─ team/gallery/              # 55 张成员图库（WebP）
│  ├─ products/ip/               # 4 张响应式产品 IP 封面
│  ├─ story/materials/           # 2 张共创素材
│  └─ experiences/               # 三个独立体验页面
├─ scripts/
│  └─ echo-literary-bridge.mjs   # 回音结 AI 面板的精确补丁 / 回滚脚本
├─ tests/                        # 单元测试 + Playwright 用例
└─ docs/                         # 交接、发布、授权与验收记录
```

### 页面与路由

`src/App.tsx` 没有引入路由库，而是用地址栏 Hash 维护当前章节：

1. `navigation`（`src/data/copy.ts`）定义五个合法页面 ID，`PAGE_IDS` 用于校验。
2. 初始状态直接读取 `location.hash`；非法值回退到 `home`。
3. 全局点击代理拦截站内 `a[href^="#"]`，命中合法 ID 时调用 `navigate`，更新 Hash 并把页面滚回顶部（保留浏览器前进/后退）。
4. 监听 `popstate` 与 `hashchange`，浏览器后退时页面状态同步。
5. 页面切换后由 `ChapterDeck` 给对应章节追加 `is-page-active` / `is-active`，其余章节保留在文档流中，供锚点与搜索使用。

### 成员墙数据流

```
members.ts（32 人原始名册）
   └─ memberPresentation.ts（展示顺序 + 合并公开联系方式）
         └─ TeamSection
               └─ MemberWall（关键词过滤）
                     └─ MemberGallery（CSS3D 排版 / 漂浮）
                           └─ MemberCard（dialog）
                                 ├─ useMemberMedia → memberGalleries.ts（获选图库）
                                 └─ publicMemberContacts（仅授权字段）
```

- **展示顺序**只调整前四位（冯丽娜、臧文琪、于幸繁、陈佳），不改变原始成员编号；媒体文件按成员 ID 绑定。
- **搜索**覆盖姓名、昵称、关键词、擅长、学习方向与已确认角色；结果为空时给出清除搜索的入口。
- **名片**使用原生 `<dialog>`，内部维护 Tab 焦点循环与 Escape 行为；打开图片查看器时 Escape 先退出查看器，再关闭名片。
- **媒体**默认只挂载成员单张头像；点开名片后才加载该成员图库，避免首页一次性下载全部图片。

### 回音结 AI 接入架构

回音结主体是一个用户提供的单文件应用。为了不重写、不覆盖它，AI 面板采用「精确补丁 + 独立模块」的过渡方案：

```
echo-literary-bridge.mjs
   │  校验基线 SHA256，仅允许 5 处精确锚点替换
   ▼
public/experiences/echo-knot/index.html
   ├─ literary/panel.js        自定义元素 <echo-literary-chat>（设置、发送、模式切换）
   ├─ literary/controller.js   状态机：发送 / 取消 / 切换 / 清空 / 导出
   ├─ literary/sessions.js     人物 ID 映射、会话隔离、上下文裁剪、存储校验
   ├─ literary/chat-completion.js  HTTPS OpenAI 兼容适配器（超时、体积上限、错误分类）
   └─ literary/preferences.js  偏好读写与旧版 Key 清理
```

设计要点：

- **会话隔离**：按人物 ID 分别保存，每人最多 40 条；请求只带最近 20 条、最多 12,000 字符。
- **隐私**：Key 仅页面内存；旧的持久化 Key 会在加载时清理；设置中明确提示请求去向与可能计费。
- **可回滚**：`node scripts/echo-literary-bridge.mjs` 校验补丁；`--rollback` 反向还原到基线 SHA；`--apply` 重新接入。
- **无后端**：浏览器直连用户填写的 HTTPS 服务商，因此需要服务商允许浏览器跨域；不提供团队共享代理。

### 样式体系

- `src/styles/global.css`：颜色变量、字体、容器、公共控件、减少动态效果。
- `src/styles/home.css`：首页与导航；`team.css`：成员墙与名片；`chapter.css`：章节舞台。
- `src/features/*/` 与 `src/components/member-photos.css` 使用独立前缀，避免覆写通用选择器。
- 三组人物色调 `tone-lavender` / `tone-pink` / `tone-cyan` 贯穿头像、名片与图库。

## 数据、媒体与隐私

- **成员**：32 位，资料来自团队名册的只读快照；匿名昵称原样保留，不推断真实姓名。
- **头像**：32 张团队统一卡通形象，并非真实照片；缺图时回退为姓名首字。
- **图库**：55 张 WebP，覆盖 29 位成员；仅发布明确获选的图片。
- **产品封面**：4 张 WebP（两款产品 × 桌面/手机），420px 及以下使用手机图。
- **故事素材**：2 张 WebP，展开时才加载。
- **联系方式**：只展示本人确认或已填写并获授权的字段；空项不编造。
- **不进入仓库的内容**：原始工作簿、源码 ZIP、内部 manifest、二维码、未使用的讨论截图、任何密钥。
- **运行期数据**：无账号、无后端；AI Key 只在页面内存，偏好保存在本机 `localStorage`（不含 Key）。

图片清单与 SHA256 见 [docs/APPROVED_MEDIA_RELEASE.json](docs/APPROVED_MEDIA_RELEASE.json)，成员媒体记录见 [docs/MEMBER_MEDIA_LEDGER.md](docs/MEMBER_MEDIA_LEDGER.md)。

## 测试与验收

**单元测试**（`npm run test:unit`，13 项）：人物 Prompt 映射、A→B→A 会话隔离、重复发送/迟到回复/清空/卸载、历史预算、适配器对不安全地址的拒绝、超时与错误分类、存储降级、人物设定完整性。

**浏览器测试**（Playwright，桌面 + iPhone 13 触屏模拟）：

| 用例文件 | 覆盖内容 |
| --- | --- |
| `site.spec.ts` | 五区导航、成员搜索与名片、45 人容量夹具、响应式 |
| `member-integration.spec.ts` | 32 位成员、排序、图库映射、匿名与联系人 |
| `member-patch.spec.ts` | 联系人补丁、音频、故事素材、图库交互 |
| `member-review.spec.ts` | 本机媒体审核视图 |
| `product-ip.spec.ts` | 产品 IP 封面与 420px 断点 |
| `onboarding.spec.ts` | 两款产品的新手路径 |
| `audio.spec.ts` | 音频开关、恢复与音量电平 |
| `literary.spec.ts` | AI 面板、人物切换、隔离、错误回退、密钥处理 |
| `yu-source.spec.ts` | 源码包优先版本的关键界面 |

发布记录中，2026-11-09 的整合版本通过了 **13 项单元测试 + 62 项浏览器测试**，覆盖 320/375/390/768/1024/1440px、420/421px 图片断点与桌面短屏；本次合并前重新执行了 `npm ci`、`npm run build` 与 13 项单元测试（均通过），未重跑全量浏览器测试。

> AI 测试使用假 Key 与拦截的模拟接口，没有产生真实模型费用；这不代表真实服务商的风格与质量已经验收。

## 构建与部署

```bash
npm ci
npm run build
```

构建产物在 `dist/`。Vite 使用相对 `base`，可部署在域名根路径或子路径下。

当前线上站点使用 **Cloudflare Pages（Direct Upload）**，推送 GitHub **不会**自动触发更新。需要发布时，在通过测试的提交上重新构建并上传：

```bash
npx --yes wrangler@4.158.0 pages deploy dist --project-name beichen-group1-co-create --branch main
npx --yes wrangler@4.158.0 pages deployment list --project-name beichen-group1-co-create --environment production
```

OAuth 凭据不要入库。历史部署记录、回退版本与验证证据见 [docs/CLOUDFLARE_DEPLOYMENT.md](docs/CLOUDFLARE_DEPLOYMENT.md)。

## 文档索引

| 文档 | 内容 |
| --- | --- |
| [HANDOFF.md](docs/HANDOFF.md) | 首页与团队模块的开发交接、模块边界 |
| [V1_1_HANDOFF.md](docs/V1_1_HANDOFF.md) | 正式成员资料、关键词探索与连续名片 |
| [V1_2_REPORT.md](docs/V1_2_REPORT.md) | 无限星河增强版、研究来源与验收报告 |
| [MERGE_PREVIEW.md](docs/MERGE_PREVIEW.md) | 双分支合并与 32 人预览 |
| [YU_SOURCE_IMPORT.md](docs/YU_SOURCE_IMPORT.md) | 源码包优先导入与验证 |
| [VERIFICATION.md](docs/VERIFICATION.md) | 验收与视觉比对记录 |
| [ASSETS.md](docs/ASSETS.md) | 插画来源与生成提示词 |
| [ECHO_LITERARY_INTEGRATION.md](docs/ECHO_LITERARY_INTEGRATION.md) | 回音结 AI 文学回声接入与回滚 |
| [ECHO_PERSONA_IMMERSION.md](docs/ECHO_PERSONA_IMMERSION.md) | 人物沉浸与身份声明策略 |
| [AUDIO_FIX.md](docs/AUDIO_FIX.md) | 音频播放状态与音量修复 |
| [PRODUCT_IP_INTEGRATION.md](docs/PRODUCT_IP_INTEGRATION.md) | 产品 IP 封面接入 |
| [ONBOARDING_DELIVERY.md](docs/ONBOARDING_DELIVERY.md) | 两款产品的新手引导 |
| [ONBOARDING_PATH_AUDIT.md](docs/ONBOARDING_PATH_AUDIT.md) | 新手路径审计 |
| [MEMBER_PATCH_20261109.md](docs/MEMBER_PATCH_20261109.md) | 成员联系方式补丁 |
| [MERGED_MEMBERS_AI_20261109.md](docs/MERGED_MEMBERS_AI_20261109.md) | 成员与 AI 整合记录 |
| [MEMBER_MEDIA_LEDGER.md](docs/MEMBER_MEDIA_LEDGER.md) | 成员媒体授权与文件映射 |
| [MEMBER_MEDIA_AUDIT](docs/member-media-audit.json) / [CONTACT_AUDIT](docs/member-contact-audit.json) | 媒体与联系方式的审计数据 |
| [RELEASE_ALL_LOCAL_20261109.md](docs/RELEASE_ALL_LOCAL_20261109.md) | 本地整合发布记录 |
| [CLOUDFLARE_DEPLOYMENT.md](docs/CLOUDFLARE_DEPLOYMENT.md) | 正式部署、更新与回退 |
| [USABILITY_TEST_PLAN.md](docs/USABILITY_TEST_PLAN.md) | 真人首次使用测试计划（待执行） |
| [AI_WORLD_SOURCE_AUDIT.md](docs/AI_WORLD_SOURCE_AUDIT.md) | 外部素材与来源审计 |

## 开发约定

1. **复用本工程，不要另起一套。** 新模块放进 `src/features/`，在 `src/integration/ModuleSlots.tsx` 接入。
2. **数据驱动。** 成员信息只改 `src/data/members.ts`；图库只改 `memberGalleries.ts`；文案统一放在 `copy.ts`。
3. **只公开已授权的信息。** 组织角色、联系方式、真实照片必须有明确确认；示例资料要标 `isExample`。
4. **样式加前缀。** 新模块使用独立 CSS 前缀，复用全局颜色与容器，避免覆写 `h1`、`button` 或成员选择器。
5. **产品定位准确。** 两款产品是共创概念原型，不承诺商业服务、不虚构用户量与上线状态。
6. **密钥不入库、不持久化。** AI 接口只接受用户自填的 HTTPS 地址；不要把任何 Key 写进代码、文档或截图。
7. **改动后自测。** 至少执行 `npm run build` 与 `npm run test:unit`；涉及界面的改动补充对应 Playwright 用例。

### 版本与分支

- `main` 为发布主线。2026-12-01，全部 7 个 feature 分支已通过 PR #2 合入 `main`。
- 各 feature 分支保留在远端，作为阶段性记录，未删除。
- 历史交接文档中的「仅本机 / 未发布 / 待确认」描述反映各自阶段；当前公开范围与线上状态以 `docs/CLOUDFLARE_DEPLOYMENT.md` 为准。

## 已知边界

- 5 名真人首次使用测试尚未执行，`USABILITY_TEST_PLAN.md` 仍为待人工验收状态；自动化通过不代表真实受试完成率。
- AI 文学回声只验证了模拟接口下的请求结构、会话隔离与错误回退；真实服务商的风格一致性、CORS、费用与质量尚未验收。
- 没有团队共享 Key 与后端代理，因此不适合直接开放无门槛的付费试用。
- 自动化测试使用 Edge 桌面与触屏模拟，不宣称实体手机、Safari 或所有地区网络均已验证。
- 工作室名称与口号为候选文案，集中定义在 `src/data/copy.ts`，便于统一替换。

## 团队与联系

**北辰青年第四期 AI 线上实习 · 第 1 组**（32 位成员）。

合作邀请与公开联系渠道见网站[「联系我们」](https://beichen-group1-co-create.pages.dev/#contact)章节，或查看各成员名片中经本人确认的联系方式。
