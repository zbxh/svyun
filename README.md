# 速维云产品选型指南

2026 年 12 月 28 日更新　·　[官网产品](https://www.svyun.com/)　[云服务器选购](https://www.svyun.com/cart.html?type=cloud)　[物理服务器选购](https://www.svyun.com/cart.html?type=dcim)　[产品文档](https://docs.svyun.com/fwqwd/)

打开 [index.html](index.html)，点击 GitHub 文件页的下载按钮。用浏览器打开下载的文件，即可按地区、线路或机型搜索 56 个官网产品入口。

**先按用途选机型，再看线路。** 个人网站或开发测试可以从轻量云看起。计划扩容的应用适合弹性云。游戏服务端要确认 CPU 型号和 UDP 支持。数据库、虚拟化平台等需要独占硬件的业务可比较物理服务器。

## 一、产品对比

| 产品 | 适用场景 | 选择时看什么 |
| --- | --- | --- |
| [轻量云服务器](https://www.svyun.com/cart.html?type=cloud&id=735) | 个人站点、小型应用、开发测试 | CPU、内存、磁盘和带宽按套餐组合，通常不能升降配。先核对镜像支持、流量额度和峰值带宽。 |
| [弹性云服务器](https://www.svyun.com/cart.html?type=cloud) | 企业网站、API、业务系统 | 可按节点选择 CPU、内存、磁盘和带宽。需要后续扩容或多机组网时，优先看可升级范围与 VPC 支持。 |
| [高频云服务器](https://www.svyun.com/cart/goodsList.htm?fpg_id=89&spg_id=125) | 游戏服务端、依赖单核性能的计算任务 | 部分节点可选 Ryzen 9 9950X、Core i9-14900K。选购页可能默认其他处理器，依赖 UDP 的应用还须核对协议限制。 |
| [物理服务器](https://www.svyun.com/cart.html?type=dcim) | 数据库、虚拟化平台、高 I/O 应用 | 独占整机硬件。比较处理器型号、内存、磁盘、上行与下行带宽，并核对防护规格。 |
| [服务器托管](https://www.svyun.com/) | 已有实体设备，需要机房和网络接入 | 官网按设备、机房、带宽需求提供定制方案，未列统一套餐价格。 |

## 二、配置与月价

以下为官网选购页在查阅当日显示的**单台、一个月**配置示例。各行链接可进入对应的商品页。价格随配置、库存和活动变化，未列作全系列最低价或续费承诺。

### 云服务器

| 商品与地区 | CPU / 内存 | 公网带宽与线路 | 月价 |
| --- | --- | --- | --- |
| [轻量云 · 香港 CN2](https://www.svyun.com/cart.html?type=cloud&id=735) | 4 核 / 8 GB | 6 Mbps 峰值，电信 CN2 | **39 元** |
| [轻量云 · 香港优化](https://www.svyun.com/cart.html?type=cloud&id=750) | 8 核 / 16 GB | 160 Mbps，CN2 + PCCW，按套餐限流量 | **120 元** |
| [弹性云 · 深圳电信](https://www.svyun.com/cart.html?type=cloud&id=779) | 2 核 / 2 GB | 2 Mbps 臻享带宽，可另选峰值带宽 | **49 元** |
| [弹性云 · 香港精品](https://www.svyun.com/cart.html?type=cloud&id=608) | 1 核 / 1 GB | 512 Mbps，三网直连，双向 500 GB / 30 天 | **50 元** |
| [弹性云 · 美国洛杉矶精品](https://www.svyun.com/cart.html?type=cloud&id=617) | 1 核 / 1 GB | 100 Mbps，CN2 + 9929 + CMIN2，双向 500 GB / 30 天 | **30 元**（原价） |
| [弹性云 · 德国法兰克福](https://www.svyun.com/cart.html?type=cloud&id=781) | 1 核 / 2 GB | 200 Mbps，CN2 + 9929，双向 500 GB / 30 天 | **35 元** |
| [高频云 · 厦门 BGP](https://www.svyun.com/cart/goods.htm?id=697) | 2 核 / 4 GB | 10 Mbps 固定带宽，默认网络限制 UDP | **158 元** |

- **活动价。** 美国精品 100M 当日页面显示满 30 元减 30 元，合计 0 元。优惠资格、活动时间和续费价格需以对应订单为准。
- **机型差异。** 厦门 BGP 的 158 元示例选中 Xeon Platinum 8272CL/8275CL、30 GB 系统盘与 50G 防护。改选 i9 或 R9 后需重新查看价格。
- **镜像限制。** 表内两款香港轻量云的商品说明均注明不支持 Windows 镜像。需要 Windows 时应选明示支持的机型。

### 物理服务器

| 商品与地区 | 硬件 | 带宽与防护 | 月价 |
| --- | --- | --- | --- |
| [宁波电信 · ABM1](https://www.svyun.com/cart.html?type=dcim&id=729) | 双路 Xeon E5-2680 v2，64 GB 内存，480 GB SSD | 上行 50 Mbps，下行 300 Mbps，100G 防护 | **399 元** |
| [宁波电信 · UBM](https://www.svyun.com/cart.html?type=dcim&id=724) | 双路 Xeon E5-2650 v4，32 GB 内存，480 GB SSD | 1,000 Mbps 独享，不限流量，100G 防护 | **7,999 元** |

**同一地区也要看上下行。** 例如宁波 ABM1 的 300 Mbps 是服务器接收数据的下行带宽。访客从服务器下载文件占用服务器上行，对应这款配置的 50 Mbps。

## 三、地区与线路

| 地区 | 官网产品示例 | 选型要点 |
| --- | --- | --- |
| 中国大陆 | 深圳电信、广州 BGP、宿迁 BGP、无锡双线、宁波电信、十堰 BGP | 按访客所在地和运营商缩小范围。大陆建站还要核对备案和域名白名单要求。 |
| 中国香港 | 精品大带宽、计算优化、内存优化、CN2、CMI、BGP | 带宽、线路与计算资源分别比较。香港优化款的 CN2 + PCCW 与香港 CN2 款线路不同。 |
| 日本东京 | 日本精品大带宽 | 官网商品列表显示三网直连、330 Mbps。查阅时该款已售罄。 |
| 美国洛杉矶 | 精品 100M、精品大带宽、高频 CN2、CN2 物理机 | 分清端口速率与流量包。100M 款与大带宽款是两个独立商品。 |
| 德国法兰克福 | 德国 CN2 · 200M | 流量档为 200 Mbps、500 GB / 30 天，另有 1–100 Mbps 的臻享带宽选项。 |

官网列出多款同名地区的产品。查阅时，[香港 CMI 轻量](https://www.svyun.com/cart.html?type=cloud&id=740)、[美国精品轻量](https://www.svyun.com/cart.html?type=cloud&id=736)等也显示售罄。产品目录保留这些入口，便于后续查询库存。

## 四、带宽与配置选择

| 计费方式 | 规则 | 适用场景 |
| --- | --- | --- |
| 弹性云 · 大带宽限流 | 允许持续使用带宽，受周期流量包限制。未特别注明时按上行与下行之和计费。 | 访问集中、月流量可预估的网站或文件分发。 |
| 弹性云 · 峰值带宽 | 按选定的带宽峰值计费，不限总流量，长时间占满可能被限速。 | 平时负载较低、偶尔出现访问高峰的应用。 |
| 弹性云 · 臻享带宽 | 按固定带宽计费，按文档允许全天持续占用所购带宽。 | 持续传输或需要长时间稳定占用带宽的服务。 |
| 轻量云 | 套餐标示峰值上限，高峰可能波动。带流量包的机型应核对额度与加购规则。 | 资源需求较明确的小型项目。 |
| 高频云 | 依节点提供固定带宽或按流量计费。按流量模式只计上行，免费额度用完后按量扣费。 | 先确定处理器，再按业务上行流量选择计费方式。 |

**500 GB 能用多久？** 假设某商品 30 天内有 500 GB 双向流量，服务器发出 300 GB、接收 250 GB，合计 550 GB，就超出 50 GB。即使端口标称 512 Mbps，周期额度也只有 500 GB。具体统计方式见[带宽计费模式](https://docs.svyun.com/fwqwd/wkrw4vxx/)。

**物理机系列。** [机型文档](https://docs.svyun.com/fwqwd/x6j9s5wx/)将 ABM 列为固定带宽、UBM 列为千兆不限流量，另有 LBM 月流量包系列。本次在物理机选购列表中未看到 LBM 款，实际供货以商品页为准。

**多机部署。** 有内网互联需求时，应先确认同一节点和 VPC 支持。备份与快照分开管理，分别查看可用份数和费用。可查阅[网络类型](https://docs.svyun.com/fwqwd/n7v4c2ep/)、[备份与快照](https://docs.svyun.com/fwqwd/backup-snapshot/)、[云服务器地域](https://docs.svyun.com/fwqwd/ifsr0t9v/)和[物理服务器地域](https://docs.svyun.com/fwqwd/32n6jtez/)。

## 五、官网产品目录

按产品和地区汇总官网主导航里的 56 个商品或分组入口。同一入口可能包含多种配置，名称和可售状态以打开后的商品页为准。

<details>
<summary>弹性云 · 中国大陆（18）</summary>

- [浙江宁波电信](https://www.svyun.com/cart.html?type=cloud&id=780)
- [宿迁 50G 电信全网通](https://www.svyun.com/cart.html?type=cloud&id=769)
- [宿迁BGP](https://www.svyun.com/cart.html?type=cloud&id=765&catalog=suqian-bgp)
- [无锡双线](https://www.svyun.com/cart.html?type=cloud&id=763)
- [常州双线](https://www.svyun.com/cart.html?type=cloud&id=762)
- [安徽芜湖 · 联通](https://www.svyun.com/cart.html?type=cloud&id=690)
- [江西九江 · 电信](https://www.svyun.com/cart.html?type=cloud&id=691)
- [深圳电信](https://www.svyun.com/cart.html?type=cloud&id=779)
- [广州 BGP · 大带宽](https://www.svyun.com/cart.html?type=cloud&id=716)
- [佛山电信](https://www.svyun.com/cart.html?type=cloud&id=751)
- [海南海口电信](https://www.svyun.com/cart.html?type=cloud&id=758)
- [郑州联通](https://www.svyun.com/cart.html?type=cloud&id=760)
- [新乡联通](https://www.svyun.com/cart.html?type=cloud&id=759)
- [武汉电信](https://www.svyun.com/cart.html?type=cloud&id=770&catalog=wuhan)
- [云南昆明 · 电信](https://www.svyun.com/cart.html?type=cloud&id=685)
- [鞍山电信](https://www.svyun.com/cart.html?type=cloud&id=757)
- [沈阳电信](https://www.svyun.com/cart.html?type=cloud&id=756)
- [西安电信](https://www.svyun.com/cart.html?type=cloud&id=761)

</details>

<details>
<summary>弹性云 · 中国香港及海外（10）</summary>

- [香港精品 · 大带宽](https://www.svyun.com/cart.html?type=cloud&id=608)
- [香港精品 · 计算优化](https://www.svyun.com/cart.html?type=cloud&id=615)
- [香港优化 · 200M](https://www.svyun.com/cart.html?type=cloud&id=749)
- [德国 CN2 · 200M](https://www.svyun.com/cart.html?type=cloud&id=781)
- [香港 CMI · 大带宽](https://www.svyun.com/cart.html?type=cloud&id=717)
- [日本精品 · 大带宽](https://www.svyun.com/cart.html?type=cloud&id=610)
- [美国精品 · 100M](https://www.svyun.com/cart.html?type=cloud&id=617)
- [香港 CN2 · 大带宽](https://www.svyun.com/cart.html?type=cloud&id=611)
- [美国精品 · 大带宽](https://www.svyun.com/cart.html?type=cloud&id=609)
- [香港精品 · 内存优化](https://www.svyun.com/cart.html?type=cloud&id=616)

</details>

<details>
<summary>轻量云（6）</summary>

- [香港 CN2 · 轻量](https://www.svyun.com/cart.html?type=cloud&id=735)
- [香港 CN2 · 轻量X](https://www.svyun.com/cart.html?type=cloud&id=748)
- [香港优化 · 轻量](https://www.svyun.com/cart.html?type=cloud&id=750)
- [香港 CMI · 轻量](https://www.svyun.com/cart.html?type=cloud&id=740)
- [美国精品 · 轻量](https://www.svyun.com/cart.html?type=cloud&id=736)
- [香港 BGP · 轻量](https://www.svyun.com/cart.html?type=cloud&id=734)

</details>

<details>
<summary>高频云（11）</summary>

- [厦门 · BGP](https://www.svyun.com/cart/goods.htm?id=697)
- [厦门 · 电信](https://www.svyun.com/cart/goods.htm?id=700)
- [济南 · 联通](https://www.svyun.com/cart/goods.htm?id=698)
- [济南 · 移动](https://www.svyun.com/cart/goods.htm?id=701)
- [宁波 · 电信](https://www.svyun.com/cart/goods.htm?id=710)
- [中国香港 · CN2](https://www.svyun.com/cart/goods.htm?id=704)
- [美国洛杉矶 · CN2](https://www.svyun.com/cart/goods.htm?id=776)
- [中国香港 · 高防CN2](https://www.svyun.com/cart/goods.htm?id=705)
- [宁波 · BGP](https://www.svyun.com/cart/goods.htm?id=713)
- [泉州 · 电信](https://www.svyun.com/cart/goods.htm?id=714)
- [十堰 · BGP](https://www.svyun.com/cart/goods.htm?id=733)

</details>

<details>
<summary>物理服务器（11）</summary>

- [佛山电信高防](https://www.svyun.com/cart/goodsList.htm?fpg_id=91&spg_id=100)
- [华南深圳电信](https://www.svyun.com/cart/goodsList.htm?fpg_id=91&spg_id=101)
- [宁波电信高防](https://www.svyun.com/cart/goodsList.htm?fpg_id=91&spg_id=133)
- [镇江电信高防](https://www.svyun.com/cart/goodsList.htm?fpg_id=91&spg_id=130)
- [十堰电信高防](https://www.svyun.com/cart/goodsList.htm?fpg_id=91&spg_id=95)
- [襄阳BGP高防](https://www.svyun.com/cart/goodsList.htm?fpg_id=91&spg_id=103)
- [温州BGP高防](https://www.svyun.com/cart/goodsList.htm?fpg_id=91&spg_id=104)
- [镇江BGP高防](https://www.svyun.com/cart/goodsList.htm?fpg_id=91&spg_id=98)
- [美国](https://www.svyun.com/cart/goodsList.htm?fpg_id=91&spg_id=137)
- [香港](https://www.svyun.com/cart/goodsList.htm?fpg_id=91&spg_id=136)
- [站群](https://www.svyun.com/cart/goodsList.htm?fpg_id=91&spg_id=138)

</details>
