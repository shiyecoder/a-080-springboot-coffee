# 基于SpringBoot+Vue的咖啡店管理系统的设计与实现

**项目编号** `A-080`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-080，基于SpringBoot+Vue的咖啡店管理系统的设计与实现」。具体材料以回复为准。

## 项目简介

1. 支持管理员与员工登录，根据角色展示菜单并校验操作权限。

支持员工代点、网页门户和微信小程序自助点单。微信小程序仅支持会员余额支付，网页门户仅支持支付宝沙箱支付，完成堂食/外带、支付及整单退款演示。

顾客移动端为微信小程序，采用WXML/WXSS/JavaScript与微信原生导航、胶囊和底部安全区，不再建设支付宝小程序。

小程序支付仅会员余额，不接入支付宝收银台、微信真实支付或所谓微信官方沙箱。其他未开放渠道标注“暂不支持 · 开发中”。

#### 适用角色

- **顾客（customer）**　使用门户和微信小程序浏览活动、领券、点单及查询本人业务。门户完成支付宝沙箱支付/充值，小程序完成会员余额支付。
- 系统预置以上三种角色。管理员可维护内部管理角色和权限，顾客权限固定为本人业务范围，不允许顾客进入后台或通过菜单配置获得管理能力。无需设计复杂的组织架构或部门数据权限。
- 本版本明确保留管理员的菜单管理入口，替代原文档含义不清的“隐藏菜单管理中的菜单管理选项”。

#### 核心功能

服务对象为一家咖啡店，采用“管理后台 + 用户门户网站 + 微信小程序 + 统一后端”。管理员、员工使用后台，顾客可在门户或微信小程序点单。

平台明确退款失败时，不回补库存、不退券、不冲减会员消费，并恢复订单原先可操作状态。结果未知时继续冻结订单制作及完成操作。

**支付宝沙箱模拟支付（P1，最终必须实现）**

通知和查单共用同一套幂等入账逻辑，在本地事务中将冻结原料转为销售扣减、优惠券转为已使用，并更新订单、收款记录和会员消费。如平台仍待支付，调用关闭接口并确认关闭成功后，释放原料、解冻优惠券，才可取消订单或换渠道重试。重新发起支付使用新流水号。不要求定时自动关单和自动对账。员工或管理员通过待支付订单的查询/关闭入口完成演示及异常恢复，状态必须在刷新或重启后保留。

**会员余额、充值与流水（P1，最终必须实现）**

每次充值创建独立充值单，与消费订单区分。后端生成支付流水并核实沙箱结果后，在同一本地事务中更新充值单、增加余额并写入流水。充值金额不计营业额、商品销量或会员累计有效消费。余额用于购买商品且支付成功后，才按实付计入消费和营业统计，避免重复统计。

首页默认展示以下内容，常用桌面分辨率下优先一屏展示核心数据，必要时允许向下滚动，不以压缩文字或隐藏内容强行实现一屏。

表格列宽按内容安排，关键编号、金额、状态和操作列可设置合理宽度，长文本使用省略与提示，不要求所有列完全等宽或完全不设宽度。

#### 业务流程与规则

订单业务状态与支付/退款状态分开记录，支付处理中不新增复杂订单状态。退款处理中暂时禁止制作、完成和重复退款，待结果明确后继续操作。

**典型流程**

微信/统一账号登录 → 浏览营销和领券 → 选堂食/外带与商品规格 → 结算 → 会员余额支付 → 查看取餐号及制作进度。余额不足 → 查看充值指引 → 在门户登录同一账号并使用沙箱充值 → 小程序刷新 → 余额支付原待支付订单。

管理员发布会员日及首页内容 → 顾客在门户或微信小程序查看并登录领券 → 两端可查看同一张券 → 点单后按当前端支付规则使用 → 后台查看领取/核销记录。同一券不能跨端重复领取或使用。

## 界面截图

[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/01.jpg)
[![商品分类管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/02.jpg)

[![商品列表管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/03.jpg)
[![点单页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/04.jpg)

[![订单列表页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/05.jpg)
[![会员列表页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/06.jpg)

[![原料管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/07.jpg)
[![首页仪表盘页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/08.jpg)

[![用户管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/09.jpg)
[![系统管理模块](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-080/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-080」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
