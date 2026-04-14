# 复刻小抖商家助手技术拆解

- Time: 2026-04-14 15:57 (Asia/Shanghai)
- Source: current session, previous assistant answer
- Topic: 小抖商家助手的技术栈、实现方式、平台对接与架构推断

## User request

记录上面的对话，我后续要复刻这个软件。

## Saved answer

继续扒完了，结论已经很明确：**它不是纯 API 客户端，而是“API + 浏览器自动化/内嵌页面”混合架构，而且偏浏览器自动化很明显。**

### 现在能确认的技术画像

**1）基础平台**
- **C# + .NET 6**
- **Windows Desktop**
- **主程序版本：2.4.8**

**2）界面层**
- **WPF**
- **WinForms**
- **SunnyUI**
- **WebView2**

**3）浏览器能力很重**
除了 WebView2，它还内置了：
- **CefSharp.WinForms**
- **CefSharp.OffScreen**
- **libcef.dll**
- `CefSharp.BrowserSubprocess.exe`

这说明它不仅能“显示网页”，还具备：
- 嵌入 Chromium 页面
- 无界面页面处理（OffScreen）
- 更强的页面脚本执行/抓取能力

这类组合，通常就是：
- 登录态接管
- 页面自动化
- 抓 DOM / 执行 JS
- 某些场景下规避单纯 HTTP 请求拿不到的数据

---

## 它明显在对接哪些平台

从程序里扫出来的 URL 和关键字，核心就是 **抖音电商 / 巨量 / 千川** 这一整套生态：

### 抖店 / 店铺后台
大量命中：
- `fxg.jinritemai.com`
- 例如：
  - `/login/common`
  - `/passport/sso/login/callback`
  - `/order/orderservice/list/v2`
  - `/api/order/orderDetail`
  - `/product/tproduct/launchProduct`
  - `/product/tproduct/updateStock`
  - `/product/tproduct/batchEdit`
  - `/product/tproduct/batchDelete`
  - `/freight/template/getFreightTemplateList`
  - `/settlement/account/getAccountList`

这已经不是“可能对接”，是**直接写死了很多抖店后台接口/页面路径**。

### 精选联盟 / 达人合作 / 带货相关
命中：
- `buyin.jinritemai.com`
- 例如：
  - `/pc/api/promotion/getDeliveredProductList`
  - `/api/promotion/getProducts`
  - `/pc/api/strategy/promotionCreate`
  - `/pc/api/strategy/getStrategyList`
  - `/api/kolSquare/invite/applyPromotionList`
  - `/api/kolSquare/invite/shopInviteDetail`
  - `/connection/pc/im/account`
  - `/connection/pc/im/card/sender/msg`

这个很像：
- 达人邀约
- 带货合作
- 推广策略
- IM 联系达人
- 精选联盟商品推广管理

### 千川
直接命中：
- `qianchuan.jinritemai.com`

### 字节系其他
- `open-welfare.bytedance.com`
- 关键字里还有：
  - `bytedance`
  - `douyin`
  - `toutiao`
  - `qianchuan`

---

## 这说明它的实现方式是什么

### 不是单纯“官方开放 API 工具”
因为我扫到的不只是 `openapi`，还有大量：
- 后台页面 URL
- 登录回调页
- 商家后台内部接口路径
- CEF / WebView2 / OffScreen
- `Jint`（JS 解释器）
- `HtmlAgilityPack`（HTML 解析）

这套组合强烈说明它是：

### **“网页登录态 + 页面/接口混合调用 + 本地桌面任务编排”**
也就是：
1. 先通过内嵌浏览器处理登录
2. 复用 cookie / local storage / 登录态
3. 调后台接口、抓取页面数据、执行自动化动作
4. 本地存储任务和缓存，再批处理执行

---

## 一个关键实锤：它真的用 WebView2 做登录态

日志里直接写了：

- `登录页面自定义WebView2运行时不存在，使用系统默认`
- `登录页面WebView2初始化成功，版本 46.0.3856.109`

而且它目录里真的有：

- `douShopTool.exe.WebView2\\Login_User\\EBWebView\\Default\\Login Data`
- `Local Storage`
- `IndexedDB`
- `Session Storage`

这说明：
- 它把 **登录页放在 WebView2 里跑**
- 会保留浏览器用户数据
- 很可能直接复用商家后台登录态

这个不是猜，是基本实锤。

---

## 本地数据库和安全性侧面信息

它用了：
- **SQLite**
- **SQLCipher**
- **LiteDB**

含义一般是：
- 配置、账号、任务、缓存存本地
- 部分 SQLite 数据可能加密
- 但是否“所有敏感数据都安全”不好说，很多商家工具只是“有加密能力”，不等于用得严谨

另外发现：
- `DBBackups\\data-backup_20260414154033503.db`

说明它还会：
- 自动做数据库备份
- 本地状态比较重，不是无状态工具

---

## 我对这个软件的更准确判断

如果让我一句话定性：

> **这是一个基于 .NET 6 开发的抖音电商运营桌面工具，采用 WPF/WinForms + WebView2/CEF 混合架构，通过内嵌浏览器登录态和后台接口/页面自动化来完成商品、订单、营销、达人合作等商家操作。**

换成更白话一点：

> 它本质上是个“抖店运营外挂型桌面工具”，不是纯网页壳，也不是纯开放 API 客户端。

---

## 顺手给你几个风险判断

从技术实现上看，这类软件通常会有这些特点：

- **强依赖平台后台页面结构**
  - 页面一改就容易失效
- **依赖登录态**
  - 账号风控、失效、异地校验会影响功能
- **可能调用非公开接口或后台内部接口**
  - 合规性要看具体功能
- **本地会缓存较多数据**
  - 包括 cookie、登录信息、业务数据、任务记录

尤其你看到它有：
- WebView2 登录数据
- 本地 db
- 精选联盟/IM/推广接口
这类软件如果权限大，**账号安全面要留意**。

---

## 还能继续深挖的两个方向

### A. 看它到底有没有“自动化操作”能力到什么程度
比如是不是会：
- 自动发消息
- 自动邀约达人
- 自动改库存/改价格
- 自动上下架商品
- 自动创建营销活动

### B. 看它是否存在“远程控制 / 云端下发任务”
我已经扫到这些可疑地址：
- `http://system.fandikj.com/prod-api/version/getVersion?versionType=2`
- `https://fankui.fandikj.com/`
- `http://47.92.24.118:8082/`
- `https://ceshi-dy.zndapp.com/`

这说明它除了对接抖音生态，**自身还有厂商后台服务**，可能用于：
- 版本检查
- 登录授权
- 配置下发
- 用户反馈
- 云端任务/策略

如果你要，我下一步可以直接继续做这两个：

1. **梳理它支持的“具体业务功能”**
2. **分析它自己的厂商服务在干嘛**

这两步做完，基本就能把这个软件的实现思路摸透了。
