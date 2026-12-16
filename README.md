# 🏠 Family & Personal Serverless Web Apps

这是一个基于 **HTML5 + JavaScript (Vanilla / Vue 3)** 与 **Supabase / LeanCloud Serverless** 架构的轻量级个人与家庭管理工具集。

所有应用均为独立的单页 HTML 应用，**无需购买或搭建后端服务器**，用浏览器直接打开即可运行，数据安全同步于您自己的云端数据库。

---

## 📂 应用列表

1. **💰 家庭费用清单** (`expense_tracker.html`)
   - 基于 **Supabase** 云同步与 **Chart.js / ECharts** 可视化图表，支持多维度收支记录、预算控制、月度复盘与 AI 文本/账单图片识别及批量微调。
2. **📦 肉肉的香蕉大窝 · 保质期与用品管家** (`shelf_life_manager.html`)
   - 基于 **Supabase** 云同步，支持商品数量即时加减与按件核销、开封二次保质期、四阶段鲜度监控提醒、AI 文本/多图联合识图与纠错、保鲜大厨语音播报、功劳复盘及 CSV 导入导出。
3. **👗 我的衣橱** (`wardrobe_manager.html`)
   - 基于 **Vue 3 + Tailwind CSS + LeanCloud**，支持衣橱单品分类管理、自由搭配组合、OOTD 每日穿搭记录以及 AI 穿搭灵感配置。

---

## ⚙️ 云端数据库与配置说明

### 1. Supabase（`expense_tracker.html` & `shelf_life_manager.html`）

两款核心生活管家应用使用 Supabase 作为云端数据库，并在浏览器本地 `localStorage` 中共享基础连接与偏好配置：

| 应用名称 | 默认数据表名 | 关键说明 |
| --- | --- | --- |
| **家庭费用清单** (`expense_tracker.html`) | `rourou_yellow_chamber_pot` | 代码内家庭标识常量 `MY_FAMILY_ID = "big banana house"`；多成员需保持该标识一致以共享账本。 |
| **保质期与用品管家** (`shelf_life_manager.html`) | `rourou_banana_nest` / `rourou_banana_config` | `rourou_banana_nest` 存商品明细（含 `quantity`、`is_opened`、`opened_date`、`opened_shelf_life` 等字段）；`rourou_banana_config` 存自定义分类、存放地点与复盘历史；设置弹窗内置 **「复制建表 / 升级 SQL」** 一键建表。 |

**共享浏览器本地配置与成员身份**：
- 两款应用共用 `sb_url`（Supabase Project URL）、`sb_key`（Supabase Anon Key）、`sb_current_user`（当前成员身份）以及大模型配置（`lc_ai_configs` / `lc_ai_key`），在一端填写后另一端可无缝复用。
- `shelf_life_manager.html` 的“家庭名称”可在设置界面直接填写或修改，无需改代码。

### 2. LeanCloud（`wardrobe_manager.html`）

`wardrobe_manager.html` 使用 LeanCloud 数据存储与文件服务，主要用到以下内置及自定义 Class：

| 用途 | Class 名称 |
| --- | --- |
| **衣橱业务数据** | `WardrobeItem`、`WardrobeCategory`、`WardrobeOutfit`、`WardrobeOOTD`、`WardrobeModel` |
| **图片与账号系统** | `_File`、`_User`（LeanCloud 内置表，不可修改） |

---

## 🚀 快速开始

### 1. 准备云端凭证
- **使用费用清单 / 保质期管家（Supabase）**：
  1. 登录 [Supabase 控制台](https://supabase.com/dashboard) 创建项目，获取 **Project URL** 与 **Anon Key**。
  2. 打开 `shelf_life_manager.html` 右上角「设置」，点击 **「复制建表 / 升级 SQL」**，在 Supabase 的 **SQL Editor** 中执行即可初始化（或升级）所需数据表及 RLS 策略；`expense_tracker.html` 同样在设置中填入 URL 与 Anon Key 即可连接 `rourou_yellow_chamber_pot`。
- **使用我的衣橱（LeanCloud）**：
  1. 注册并登录 LeanCloud 控制台，创建应用并在 **设置 > 应用凭证** 获取 `AppID`、`AppKey` 与 API 域名，在网页配置界面填入即可。
- **启用 AI 智能识别（可选）**：
  - 在设置中填写兼容 OpenAI Chat Completions 格式的接口地址（如 OpenRouter）、API Key 与模型名称（识图需选择支持 Vision 的多模态模型）。

### 2. 运行方式
1. 将本仓库中的 `.html` 文件下载到本地。
2. 推荐使用 Chrome / Edge 浏览器直接打开对应 `.html` 文件即可使用；如需自定义家庭账本标识，可在 `expense_tracker.html` 中修改 `MY_FAMILY_ID`。

---

## 🛠️ 功能特性详解

### 1. 💰 家庭费用清单 (`expense_tracker.html`)
- **账单与图表**：支持按月/按周切换、小日常流水、看图表（Chart.js & ECharts 多维分析）与月复盘评分。
- **AI 记账**：支持手动记账、文本智能识别及多模态小票/账单截图识别，识别结果支持批量对话微调。
- **多端云同步**：依托 Supabase 实时保存与本地缓存兜底，支持成员切换与预算管理。

### 2. 📦 保质期与用品管家 (`shelf_life_manager.html`)
- **四阶段鲜度与开封计算**：按生产日期与保质时长自动计算「新鲜 / 陈旧 / 临期 / 过期」四阶段状态，支持开封后二次保质期倒计时。
- **商品数量管理**：卡片、列表与总览均支持 `+` / `-` 快捷加减及点击数字直接编辑（带防抖云同步），吃完/报废支持按件核销并联动复盘。
- **AI 拆解与大厨播报**：支持一句话多商品文本拆解（含离线规则兜底）、多图联合包装识别与 AI 对话纠错；内置「保鲜大厨」食谱建议与语音播报。
- **空间管理与复盘**：支持自定义分类图标与存放地点、空间分组折叠视图、功劳复盘与撤回恢复，以及 CSV 导入导出。

### 3. 👗 我的衣橱 (`wardrobe_manager.html`)
- **衣橱单品管理**：按自定义分类管理衣物单品（最多 20 个分类），支持图片上传与筛选查看。
- **搭配与 OOTD**：支持创建自由穿搭组合、记录每日 OOTD 穿搭日志。
- **AI 穿搭灵感**：支持配置 AI 模型与令牌，辅助生成穿搭灵感建议。

---

## 📄 许可协议 (License)

本项目采用 **非商业用途许可 (Non-Commercial License)**。

- ✅ **允许**：您可以出于个人学习、家庭使用或教育目的，自由地复制、修改、二次开发本项目代码。
- ❌ **禁止**：**严禁将本项目（包含源代码及修改后的版本）用于任何形式的商业用途**，包括但不限于打包出售、作为商业项目交付、植入广告盈利或封装为收费 SaaS 服务。

---

## 🌟 支持与鼓励

如果这个项目对你有帮助，或者你觉得这些小工具很有趣，**请在 GitHub 页面右上角点亮一个 Star ⭐️**。

你的支持是我持续维护和更新的动力！

- **Issue**: 如果发现 Bug 或有新的功能建议，欢迎提交 Issue。

**Disclaimer**: 本项目与 Supabase、LeanCloud 官方无关联，仅使用其提供的客户端 SDK 与云存储服务。请妥善保管您的各类密钥与 API Key，避免泄露。
