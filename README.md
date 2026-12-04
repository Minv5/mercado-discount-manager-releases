简体中文 | [English](README_en.md)

# 美客多活动管家 · 跨境全链路 ERP 工作台

[![Latest Release](https://img.shields.io/github/v/release/Minv5/mercado-discount-manager-releases?color=brightgreen&label=Latest%20Release)](https://github.com/Minv5/mercado-discount-manager-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20macOS%20arm64-informational.svg)](https://github.com/Minv5/mercado-discount-manager-releases/releases/latest)
[![Official API](https://img.shields.io/badge/API-Mercado%20Libre%20Official-FFE600.svg)](#highlights)
[![MiniApp](https://img.shields.io/badge/Mobile-WeChat%20MiniProgram-07C160.svg)](#mobile-sync)

专为**美客多（Mercado Libre）跨境多店铺卖家**打造的原生桌面端全链路 ERP 工作台，配套**微信小程序移动工作台**。直连美客多官方接口，全面覆盖 **🇲🇽 墨西哥（MLM）、🇧🇷 巴西（MLB）、🇨🇱 智利（MLC）、🇨🇴 哥伦比亚（MCO）、🇦🇷 阿根廷（MLA）** 五大拉美站点，原生支持 **Windows（x64）** 与 **macOS（Apple Silicon）** 双端免安装运行。

> 本仓库为**正式版免安装成品包发布与自动更新通道**（不含源码），点击 **[Latest Releases](https://github.com/Minv5/mercado-discount-manager-releases/releases/latest)** 即可下载最新版。

---

## 🖼️ 界面全景画廊（点击任意截图放大查看高清原图）

<table>
  <tr>
    <td align="center" width="33%">
      <a href="screenshots/01_overview.png"><img src="screenshots/01_overview.png" alt="概览首页" width="100%"></a><br/>
      <sub><b>① 概览首页</b> · 双轨经营曲线与五站时钟</sub>
    </td>
    <td align="center" width="33%">
      <a href="screenshots/02_listing_vault.png"><img src="screenshots/02_listing_vault.png" alt="刊登管理" width="100%"></a><br/>
      <sub><b>② 刊登管理</b> · 本地产品库卡片流与批处理</sub>
    </td>
    <td align="center" width="33%">
      <a href="screenshots/03_online_items.png"><img src="screenshots/03_online_items.png" alt="商品后台" width="100%"></a><br/>
      <sub><b>③ 商品后台</b> · 在线利润与库存同步运维</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="screenshots/04_item_cleaner.png"><img src="screenshots/04_item_cleaner.png" alt="商品清理" width="100%"></a><br/>
      <sub><b>④ 合规清理</b> · 僵尸品体检与在售保护</sub>
    </td>
    <td align="center" width="33%">
      <a href="screenshots/05_orders.png"><img src="screenshots/05_orders.png" alt="订单管理" width="100%"></a><br/>
      <sub><b>⑤ 订单管理</b> · 发货倒计时与单单利润核算</sub>
    </td>
    <td align="center" width="33%">
      <a href="screenshots/06_promotions.png"><img src="screenshots/06_promotions.png" alt="活动中心" width="100%"></a><br/>
      <sub><b>⑥ 活动中心</b> · 官方风格促销矩阵与净回款算价</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="screenshots/07_ads.png"><img src="screenshots/07_ads.png" alt="广告管理" width="100%"></a><br/>
      <sub><b>⑦ 广告管理</b> · Product Ads 诊断与扣广告纯利</sub>
    </td>
    <td align="center" width="33%">
      <a href="screenshots/08_service_center.png"><img src="screenshots/08_service_center.png" alt="客服售后" width="100%"></a><br/>
      <sub><b>⑧ 客服售后</b> · 西/葡语即时翻译与纠纷处置</sub>
    </td>
    <td align="center" width="33%">
      <a href="screenshots/09_miniapp.png"><img src="screenshots/09_miniapp.png" alt="微信小程序" width="100%"></a><br/>
      <sub><b>⑨ 微信小程序</b> · 手机随时看纯利、查单与回信</sub>
    </td>
  </tr>
</table>

---

<a id="highlights"></a>
## 🌟 核心产品特色

* **官方 API 直连 + 全链路写前二次确认**：100% 直连美客多官方接口，所有线上改动（批报/调折/退活动、下架删品、广告调预算、售后退款等）均强制二次确认预览，并内置**改价防亏自动退出旧活动**守护。
* **全链路统一利润中枢**：对接官方净回款（佣金与运费构成）与实时人民币汇率，只需维护一次 SKU 采购成本与店铺贴单费，即可在**概览、刊登、商品、订单、活动、广告与小程序**全线穿透算出真实纯利。
* **墨绿金原生桌面体验 + 全局多店联动**：原生客户端响应丝滑不卡顿，统一墨绿金终端视觉；切换顶部店铺筛选可跨模块自动联动记忆，支持多 ID / 多 SKU 批量粘贴检索。
* **桌面端 + 微信小程序移动协同**：手机微信扫码即可安全绑定，随时随地查看今日/本周/本月销量纯利、全维度订单详情，并用中文直接双语转译回复买家。
* **AI 语音播报 + 微信实时告警 + 腾讯文档同步库存**：支持按店铺中文语音播报新单/提问/私信/索赔，支持 PushPlus 微信推送与活动 24h 到期提醒，并可直连腾讯文档/Excel 每日定时自动同步库存。

---

## 🧩 核心功能模块介绍

### 1. 📊 概览首页（经营驾驶舱）
一屏聚合多店铺经营核心数据与每日待办，打开软件 10 秒掌握全局生意状态。
* **双轨经营与流量走势**：按 7 / 14 / 30 天及多店铺筛选，联动展示订单数、人民币净收益、纯利润与 5 大站点独立可开关的每日浏览量曲线。
* **五站实时时钟 & 分布环形图**：内置拉美 5 国双盘世界时钟（自动区分昼夜与跨日）及全店在售商品站点分布图。
* **整店声誉体检 & 快捷待办**：自动同步各站点官方声誉星级、索赔/延迟/取消率与近 30 天广告投产，聚合待打单、待回复、低库存预警与 24h 到期活动一键直达。

### 2. 📝 刊登管理（本地产品库 & CBT 发布）
毫秒级本地待刊登加工中转站，采用直观的商品卡片流，将高频选品编辑与线上发布彻底解耦。
* **多渠道入库与跨语种检索**：支持手工新建、表格批量创建、采购成本导入与商品克隆，支持中/西/葡/英标题自动识别及售价/成本/利润/重量区间组合筛选。
* **全套本地批量加工**：一键批量调价/改库存/设重量/按重估算体积、生成或裁剪变体、批量改属性与分类、关键词替换、图片预检及 4 步 **AI 标题翻译与差异化改写**。
* **CBT 批量刊登 & 线上组合回写**：支持多店铺断点续传批量发布，并可直接向线上链接批量同步净收益改价、库存、图片、按站点分流西/葡语视频与标题。

### 3. 📦 商品后台（在线运维 & 合规清理）
集中管理全店多站点在售商品，整合库存同步、违规排查、差评热搜与僵尸品批量清理。
* **腾讯文档 / 表格自动同步库存**：直连腾讯文档在线库存表或本地 Excel/CSV，自动生成“零库存暂停 / 补货上架 / 数量更新”计划并支持每日定时自动执行。
* **违规体检、佣金试算、热搜与差评监控**：实时拉取官方违规下架原因与类目佣金保本价，查看 5 大站点官方 Top 50 热搜选品词，并置顶暴露低星差评（≤ 3 星）。
* **内嵌「合规风控与清理」引擎**：按 0 浏览/低浏览、质量分、上架宽限期与违规子类精准扫描僵尸风险品，自动保护在售出单核心资产，支持高并发批量删除与警示清店模式。

### 4. 🚚 订单管理（跨境履约 & 单单利润）
围绕跨境发货与财务核算打造的订单中心，兼顾发货时效风控与仓库打单效率。
* **精准中国节假日 SLA 倒计时**：内置 2025–2027 年中国法定节假日与调休工作日历，结合备货期精确计算每单剩余发货时限，避免延迟扣分。
* **实时汇率与单单纯利结算**：自动拆解成交额、平台佣金、官方运费、采购成本与贴单费，逐单算出人民币纯利与利润率；支持单单手工修正成本并锁定防覆盖。
* **面单智能加印 SKU & 批量导出**：自动拆分多页 PDF 物流面单并在非条码空白区精准加印 `SKU*数量`，追踪已打单状态，支持一键导出财务利润 CSV 与仓库配货 Excel。

### 5. 🏷️ 活动中心（促销矩阵 & BuyBox 赢价）
美客多全类型促销活动提报与风控中枢，用权威净回款算价告别折扣亏本。
* **官方净回款权威算价**：读取官方净收益、固定运费与佣金费率，全额保护运费反推折后价，自动拦截原价锁定异常或不达最低折扣门槛的商品。
* **官方风格商品活动矩阵**：按商品聚合展示大促、闪购、限时特惠与自建活动，直观对比原价/折后价与折后纯利，支持单品或批量参与、调折扣、退出，并展示精准中文失败原因。
* **BuyBox 赢价扫描 & 防亏守护**：一键扫描购物车赢价并按最低利润率/纯利红线分级标示（可匹配 / 薄利 / 防亏拦截）；监听改价默认防亏退出旧活动，并对 24h 内到期活动多通道预警。

### 6. 📣 广告管理（Product Ads 投放与诊断）
跨店铺广告投放与投产分析中心，快速关停烧钱品、放大高 ROI 爆款。
* **全维 KPI 与五级单品诊断**：统计近 7–90 天曝光、点击、CTR、花费、CPC、出单、CVR、ACOS 与 ROAS，自动标出 `🟢 投产优秀`、`🟡 ACOS 偏高`、`🔴 耗钱未出单`，支持**一键关停烧钱品**。
* **扣广告真实纯利核算**：联动 SKU 采购成本、贴单费与汇率，精准算出扣除广告费后的单品真实人民币纯利。
* **一站式在线操作与报表导出**：支持直接新建广告活动、在线调日预算与目标 ACOS、一键全站加入广告、点击直达商品后台或官方广告后台，以及导出含纯利的广告 CSV 报表。

### 7. 💬 客服售后（多语言翻译 & 纠纷风控）
集中聚合**售前咨询、售后私信与订单索赔**，国内团队用中文即可流畅应对拉美全站点买家。
* **西/葡语即时双向翻译**：买家咨询自动附带中文对照，卖家输入中文一键转译为地道西班牙语/葡萄牙语发送，支持图片附件上传与订单/商品一键跳转。
* **售前自动 / 夜间值守回复**：支持自定义关键词触发规则与夜间/非工作时段定时自动回复，严格遵守官方单次回复规范。
* **纠纷风控 & AI 语音提醒**：标注索赔原因、退货进度与**是否影响店铺信誉**，支持二次确认发起部分退款、全额退款或平台调解，并配备桌面弹窗与分店铺中文语音播报。

<a id="mobile-sync"></a>
### 8. 📱 微信小程序移动工作台 & 系统安全底座
手机端轻量化协同搭配多店铺安全底座，随时随地掌握经营动态。
* **移动工作台与双语回信**：微信扫码绑定即可随时查看今日/本周/本月纯利、红点待办、完整订单利润抽屉，并支持手机端中文输入自动转西/葡语直发买家。
* **多店铺多应用 OAuth 2.0**：支持接入多个开发者应用与店铺账号、自定义店铺别名、全自动令牌续期与失效提醒。
* **双平台在线自动更新**：启动后台自动检测本仓库最新正式版本，一键下载校验并重启升级。

---

## 📥 下载与安装（免配置开箱即用）

前往 **[最新发行版发布区（Latest Releases）](https://github.com/Minv5/mercado-discount-manager-releases/releases/latest)** 下载对应系统的成品包（无需安装 Python 或任何依赖）：

* **Windows（Windows 10/11 · x64）**：下载 `美客多活动管家-Windows-x64-v*.zip` → 解压 → 双击 **`美客多活动管家.exe`** 启动。
* **macOS（macOS 12+ · Apple Silicon）**：下载 `美客多活动管家-macOS-arm64-v*.zip` → 解压 → 将 **`美客多活动管家.app`** 拖入 `/Applications` 启动。

---

## 🛡️ 本地数据与隐私安全

* **本地数据目录**：Windows 位于 `%LOCALAPPDATA%\MercadoDiscountManagerStandalone\data`；macOS 位于 `~/Library/Application Support/MercadoDiscountManagerStandalone/data`。
* **凭据本地强加密**：所有店铺 OAuth 令牌、应用密钥与授权信息均仅经由本机 `AES-GCM` 算法加密保存在本地，业务请求直连美客多官方服务器。
* **全链路显式确认**：任何涉及线上价格、活动折扣、库存下架、广告预算或售后退款的写操作均需经二次确认后才会提交。
