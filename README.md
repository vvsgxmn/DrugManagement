# 基于SpringBoot+Vue的智能药品进销存管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向零售药店与互联网安全用药服务场景的智能药品进销存管理系统，针对患者购药渠道分散、配伍禁忌难识别、处方核验滞后及临期批次监管难等痛点，将药品大厅、配伍互查、处方审方、冷链出库、服药打卡、药师问诊与批次效期预警整合于一体，构建“选药查禁忌—上传处方—审方出库—服药提醒—效期监管”的闭环服务。

系统采用 Spring Boot + Vue 3 前后端分离架构，结合 JWT 实现患者、执业药师与管理员三端权限隔离；内置处方药强校验、多药配伍风险碰撞与批次效期预警规则，并配备 ECharts 监控大屏，适合作为毕业设计、课程设计与医药零售信息化实践参考。

## 主要功能模块

- **三角色认证与权限管理**：支持普通患者、执业药师与管理员统一登录，基于 JWT 无状态鉴权及路由守卫严格隔离患者商城与后台监管权限
- **药品大厅与说明书详情**：患者可按科室分类与处方属性筛选药品，按销量与价格排序浏览，查看国药准字及详细用法用量说明书
- **多药配伍禁忌互查**：内置配伍禁忌知识库碰撞检测机制，支持患者选择多种药品一键互查冲突风险等级与药师专业用药建议
- **处方上传与审方闭环**：购买处方药需上传处方凭证，执业药师在线审阅处方大图并签署通过或驳回意见，严控处方药合规出库
- **在线购药与订单履约**：支持患者维护收货地址并结算订单，药师与管理员协同处理待发货冷链配送出库及患者退款申请审核
- **服药提醒与打卡服务**：患者可自主创建每日服药提醒计划并按时完成服药打卡记录，助力慢病及周期性用药患者规范遵医嘱用药
- **药师问诊与智能答疑**：提供执业药师在线问诊提交与回复功能，同时集成 AI 药师助手抽屉与安全用药百科文章浏览，及时解答用药疑惑
- **药品档案与批次效期预警**：管理员可维护药品分类与基础档案，登记药品批次入库信息并实时监测临期与过期批次触发预警提示
- **配伍知识与全站用户管理**：支持后台持续维护配伍禁忌规则库与用药百科文章，管理员可对平台患者、药师账号进行启停与余额账户管理
- **药店运营监控可视化大屏**：基于 ECharts 实时统计在售药品规模、订单交易流水、待审处方数量及临期批次预警，支撑精细化监管

## 技术架构

- **后端**：Spring Boot 2.7.18 + MyBatis-Plus + JWT + Hutool + Lombok
- **前端**：Vue 3.4 + Vue Router + Pinia + Element Plus + Vite 5 + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/drugmanagement/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/drugmanagement/%E7%94%A8%E6%88%B7%E9%A6%96%E9%A1%B5.png" alt="用户首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/drugmanagement/%E8%8D%AF%E5%93%81%E5%A4%A7%E5%8E%85.png" alt="药品大厅" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/drugmanagement/%E8%8D%AF%E5%93%81%E8%AF%A6%E6%83%85.png" alt="药品详情" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/drugmanagement/%E9%85%8D%E4%BC%8D%E7%A6%81%E5%BF%8C%E4%BA%92%E6%9F%A5.png" alt="配伍禁忌互查" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/drugmanagement/%E8%8D%AF%E5%B8%88%E9%97%AE%E8%AF%8A%E7%AD%94%E7%96%91.png" alt="药师问诊答疑" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/drugmanagement/%E8%8D%AF%E5%93%81%E6%A1%A3%E6%A1%88%E7%AE%A1%E7%90%86.png" alt="药品档案管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/drugmanagement/%E8%BF%90%E8%90%A5%E7%9B%91%E6%8E%A7%E5%A4%A7%E5%B1%8F.png" alt="运营监控大屏" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/drugmanagement/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/drugmanagement/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/drugmanagement/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
