<p align="center">
  <img src="docs/screenshots/logo.png" width="96" alt="Amber" style="border-radius:22px">
</p>

<h1 align="center">Amber 待办</h1>

<p align="center">一款为 Windows 打造的液态玻璃风格待办与时间管理应用</p>

<p align="center">
  <a href="https://github.com/Y-Jiashang/Amber-Releases/releases/latest"><img src="https://img.shields.io/badge/下载-最新版本-E8912D?style=for-the-badge" alt="下载"></a>
  <img src="https://img.shields.io/badge/平台-Windows%2010%20%2F%2011%20x64-5B8DEF?style=for-the-badge" alt="平台">
  <img src="https://img.shields.io/badge/数据-纯本地%20%2B%20加密-6F9C5B?style=for-the-badge" alt="本地数据">
</p>

---

## 关于 Amber

Amber 是一款完全运行在本地的 Windows 桌面待办软件。它把「快速记录、任务管理、日历排期、专注与复盘」放在同一个界面里，并用半透明磨砂、背景折射、1px 高光描边与柔和内发光构建统一的**液态玻璃**视觉。除可选的 AI 能力和版本检查外，所有数据与功能都在你的电脑上完成，不依赖云端账号。

![Amber 主界面](docs/screenshots/today.png)

---

## 下载与安装

- 前往 [Releases](https://github.com/Y-Jiashang/Amber-Releases/releases/latest) 下载最新的 `Amber-Setup-x.x.x.exe`
- 双击安装，按向导完成即可；安装包会自动创建桌面快捷方式与开始菜单项
- 系统要求：**Windows 10 / 11 64 位**
- Release 中仅提供 Amber 的 Windows 安装包，不包含源码；源码仓库为私有

> 当前版本：**1.2.1**
>
> SHA256：`F59040127089AAE1F1B425E48A8BAB23A30045E50133AF65B57BFE31C7F0151B`

---

## 功能一览

### 一、快速待办与自然语言

在顶部输入框直接写一句话即可创建任务，支持「明天下午 3 点」「每周五」「每月 5 号」等自然语言解析；也可以使用全局速记窗（`Ctrl + Alt + N`）随时记录，不打断当前工作。

![快速待办](docs/screenshots/today.png)

### 二、多视图管理

- **智能视图**：今天、计划、旗标、全部、已完成
- **日历**：月视图 / 周视图，任务按日期铺排
- **看板**：待办 / 进行中 / 已完成，拖动卡片即可改状态
- **四象限**：按重要与紧急程度自动分组
- **甘特图**：展示任务时间轴、依赖关系与逾期状态
- **统计与周复盘**：完成数、完成率、逾期、专注时长与清单分布

![日历视图](docs/screenshots/calendar.png)

![看板视图](docs/screenshots/kanban.png)

![四象限](docs/screenshots/quadrant.png)

![甘特图](docs/screenshots/gantt.png)

### 三、AI 三件套（可选）

Amber 支持用户自行填写兼容 OpenAI 的接口地址、模型名称与 API Key：

1. **AI 批量建任务**：把一段文字交给 AI，拆成多条任务并逐条预览、修改后创建
2. **AI 任务拆解**：把复杂任务拆成可执行的子任务步骤
3. **AI 智能搜索**：用一句话描述条件，自动生成筛选并定位任务

API Key 使用 Windows 系统级加密存储，不会明文保存，也不会回显在界面上。不配置 AI 时，软件全部功能均可正常离线使用。

### 四、任务模板

内置「周报」「出差」「月度复盘」等模板，一键生成整套任务；也可以把任意任务保存为自定义模板，重复复用。

### 五、附件缩略图与内嵌预览

任务支持添加附件，图片直接显示缩略图，图片与 PDF 可在应用内预览，无需调用外部程序；附件可随本地数据一起加密。

### 六、任务依赖

为任务设置前置任务后，未完成的前置任务会在列表中标注阻塞状态；依赖关系也会同步显示在甘特图中，并自动阻止循环依赖。

### 七、专注、习惯与纪念日

- **专注计时**：番茄钟、15 / 25 / 45 分钟模式，记录最近的专注 session，可打开独立迷你专注窗
- **习惯打卡**：连续天数、最近打卡点阵与一键打卡
- **纪念日**：支持公历与农历，自动计算距离天数

![专注模式](docs/screenshots/focus.png)

![习惯打卡](docs/screenshots/habits.png)

### 八、统计与周复盘

统计页汇总近 7 天完成情况、清单与标签分布；周复盘自动生成本周完成数、到期完成率、逾期任务与专注时长，并可一键复制成文本周报。

![统计](docs/screenshots/stats.png)

![周复盘](docs/screenshots/review.png)

### 九、桌面组件与速记窗

- **桌面组件**：置顶显示待办，可直接勾选完成、快速添加任务，支持与主窗口一致的「今天」视图
- **速记窗**：`Ctrl + Alt + N` 全局唤起，输入即建任务
- **迷你专注窗**：专注时保持一个轻量的悬浮计时器

### 十、液态玻璃与主题

所有一级、二级、三级面板统一使用磨砂玻璃、背景模糊、顶部高光与内发光；支持浅色 / 深色主题与 6 种强调色（琥珀、雾蓝、玫瑰、鸢尾、橄榄、石墨）。

### 十一、快捷键

| 快捷键 | 功能 |
| --- | --- |
| `Ctrl + K` | 全局命令面板 |
| `Ctrl + Shift + N` | 快速待办 |
| `Ctrl + Alt + N` | 全局速记 |
| `Ctrl + Alt + A` | 显示 / 隐藏主窗口 |
| `Ctrl + F` | 搜索任务 |
| `Ctrl + N` | 新建任务 |

---

## 隐私与数据

- **纯本地**：任务、清单、标签、附件、习惯、纪念日、专注记录全部保存在本机
- **无账号、无同步、无云端**：不要求登录，不上传数据
- **可选加密**：可为本地数据与附件开启 AES-256 加密，启动时输入密码解锁
- **AI 可选**：只有在你主动配置并调用时才会连接你填写的接口
- **源码私有**：Amber 的源代码仓库仅作者可见；公开的只有安装包与更新说明

---

## 自动更新

Amber 启动后会检查本仓库的公开 Release。发现新版本时只提示，不会自动安装；在「设置 → 关于 → GitHub 更新」中确认后才会下载并覆盖安装，任务数据不受影响。

---

<p align="center"><sub>Amber · Copyright © 2026 Autumn</sub></p>
