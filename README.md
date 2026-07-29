# Evoxt工单提交完整指南：怎么联系客服？工单怎么写才更快被回复？退款/IP更换/套餐降级工单模板全收录（附全套餐价格表与购买入口）

第一次在 Evoxt 买了台 VPS，机器跑得挺欢，结果某天起床一刷，IP 居然不通了——封了？还是机房抽风？这种事在小型云服务商那儿隔三差五就会遇上。很多人第一反应是去论坛发帖骂街，其实更省事的做法是直接开一张 Evoxt 工单，让客服后台给你查。

不过 Evoxt 的工单系统对新人不太友好，三个部门摆那儿没人告诉你怎么选，字段写得不讲究，回复速度也可能从 30 分钟到 8 小时浮动。这篇就把整套流程拆开讲，顺带把退款、换 IP、降套餐这几类常见工单的写法都给你打包好，省得你跟我一样瞎摸索。

## 一、什么情况下你需要给 Evoxt 提工单

先说清楚：Evoxt 没有在线客服，没有电话支持，没有微信公众号，所有官方沟通走的就是**工单系统**这一条路。下面这些场景，几乎是绕不开工单的：

- **退款申请**：新购 7 天内、且未触发滥用条款的，可申请退款，必须通过工单走流程。
- **IP 被封或换 IP**：机房 IP 偶尔会被某些地区屏蔽，或者你想换到更干净的 IP 段，需要工单联系 Support 部门。
- **套餐降级**：升级可以在控制台自助完成，但降级是反向操作，要工单人工处理。
- **超流量后恢复**：流量跑超后服务器会被暂停，买了额外流量包后若未自动激活，需要工单催一下。
- **滥用投诉响应（Abuse）**：Evoxt 收到第三方滥用投诉后会主动给你开一张工单，你必须在 24 小时内回复并整改，否则可能被暂停甚至终止服务。
- **网站或控制台 Bug 反馈**：比如部署卡住、计费异常、登录报错这类系统层问题。
- **预购咨询**：下单前想问能不能走特定支付方式、能不能开发票、能不能指定机房，走 Sales 部门。

简单一句话：**所有没法在控制台自助搞定的事，都得开工单。**

## 二、Evoxt 工单系统全解析：三个部门到底选哪个

进入 👉 [Evoxt 工单提交入口](https://console.evoxt.com/submitticket.php?aff=1168) 后，第一屏让你选部门。系统给了三个：Sales、Support、Bug Report。选错部门最直接的后果就是工单被转手，平白多等几个小时。

### Sales（销售咨询）

负责所有"还没下单之前"的问题。比如：

- 想确认某个套餐在某个机房还有没有货
- 询问批量购买有没有更深的折扣
- 企业发票、合同、对公付款相关
- Affiliate（分销返佣）规则咨询

**特点**：响应通常比较快，毕竟关系到成单。

### Support（技术支持）

这是**用得最多的部门**，几乎所有部署之后的问题都归它管：

- 服务器连不上、IP 不通
- 流量超了没自动恢复
- 想换 IP、换机房、降套餐
- 退款申请
- 系统重装失败、VNC 进不去
- 收到 Abuse 投诉需要沟通

**特点**：工单量大，回复时间相对浮动，下面会专门讲。

### Bug Report（系统 Bug 反馈）

专门收网站、控制台、API 这些 Evoxt 自家系统的故障反馈。比如：

- 控制台部署按钮点了没反应
- 计费页面金额显示异常
- API 接口返回错误码

**特点**：纯产品反馈通道，不处理你 VPS 本身的问题。如果你把"我机器连不上"投到 Bug Report，大概率被转回 Support。

> 简单判断法：**没下单前问 Sales，下单后出事找 Support，网站本身坏了才投 Bug Report。**

## 三、Evoxt 工单提交完整步骤（图文流程）

选好部门进入下一步后，会看到一张表单。字段不算复杂，但有几个地方填得讲究与否，会直接影响回复速度。

**第 1 步：登录后台**

直接走 👉 [Evoxt 控制台](https://bit.ly/EvoXt) 登录你的账户。匿名也能提交工单，但**强烈建议登录后再开**——一来客服能看到你的服务器信息直接排查，二来工单会绑定到你的账户里方便后续追踪。

**第 2 步：进入工单页面**

左侧菜单「客服」→「开服务工单」，或者直接访问工单提交入口。

**第 3 步：选择部门**

按上一节的判断法选 Sales / Support / Bug Report。

**第 4 步：填写表单核心字段**

| 字段 | 填写建议 |
| --- | --- |
| Name | 真实姓名或账户注册名 |
| Email Address | 务必填**注册账户时用的邮箱**，否则工单无法关联到你的服务 |
| Subject | 一句话点明问题，**别只写"求助"**，写"VM-1 洛杉矶机房 IP 不通，请求更换" |
| Department | 与第 3 步保持一致 |
| Priority | 真的紧急才选 High，日常选 Medium，咨询类选 Low |

**第 5 步：写正文（Message）**

这是决定回复速度的关键。下面单独给模板。

**第 6 步：提交并跟踪**

提交后会拿到一个 Ticket ID，可在「客服」→「服务工单」里查看进度。客服回复后你会收到邮件通知，记得**及时回邮件或回工单**，否则长时间不响应可能被自动关闭。

## 四、工单正文怎么写才不被拖

Evoxt 工单不算特别慢，但也不会秒回。同一个时段排在你前面的工单可能有几十张，客服优先处理的是**信息完整、能直接动手**的那种。

写正文时，按这个结构来基本不会出错：


【服务器信息】
- 服务 ID：VM-xxxxx（在控制台虚拟机列表里能看到）
- IP：xxx.xxx.xxx.xxx
- 机房：Los Angeles / Tokyo / Hong Kong 等
- 套餐：VM-1（Standard）

【问题描述】
什么时候开始、什么操作之后、具体什么现象。

【已排查】
做过 ping、traceroute、重启、重装等哪些动作。

【诉求】
换 IP / 退款 / 降级 / 解封 / 等等。


> 一个小心机：**正文里直接附上 ping.pe 或 itdog 的测速链接**，客服点开就能看到全球节点到你 IP 的延迟和丢包情况，能省掉他们一轮"请提供测试数据"的来回。

## 五、常见工单场景模板（直接抄）

### 模板 1：申请退款


部门：Support
主题：Refund Request - Service ID VM-xxxxx

【服务器信息】
- Service ID: VM-xxxxx
- 套餐：VM-1 Standard
- 部署日期：YYYY-MM-DD
- 当前状态：使用 X 天，仍在 7 天退款期内

【退款原因】
性能与预期不符 / 网络到国内延迟过高 / 项目取消，具体说明……

【诉求】
请按 7 天退款保证处理，款项退回原支付账户（PayPal / 信用卡 / 等）。


注意：**因 GFW 屏蔽 IP 导致无法使用，Evoxt 通常不认定为服务故障，可能不在退款范围**。这种情况建议先在工单里申请免费换 IP，而不是直接退。

### 模板 2：申请免费换 IP


部门：Support
主题：Request IP Change - Service ID VM-xxxxx

【服务器信息】
- Service ID: VM-xxxxx
- 当前 IP：xxx.xxx.xxx.xxx
- 机房：Hong Kong

【问题】
该 IP 在中国大陆方向无法访问，ping.pe 测试结果：https://ping.pe/xxx.xxx.xxx.xxx
国内多节点 100% 丢包，疑似 IP 段被屏蔽。

【诉求】
申请免费更换至该机房其他 IP 段。


### 模板 3：套餐降级


部门：Support
主题：Plan Downgrade Request - Service ID VM-xxxxx

【服务器信息】
- Service ID: VM-xxxxx
- 当前套餐：VM-2（$11.99/月）
- 目标套餐：VM-1（$5.99/月）

【诉求】
业务负载下降，希望降级至 VM-1。
请按比例计算差价转入账户余额或退还。


降级必须走工单，不能在控制台自助操作。**升级则相反，控制台 Upgrade 标签直接搞定**。

### 模板 4：超流量后未自动恢复


部门：Support
主题：VM Suspended After Bandwidth Purchase - VM-xxxxx

【情况】
- 服务 ID：VM-xxxxx
- 流量超限被暂停时间：YYYY-MM-DD HH:MM
- 已购买额外流量：1 TB（订单号 #xxxxx）
- 距今已过去 48 小时，VM 仍处于暂停状态

【诉求】
请尽快激活已购买的流量包并恢复服务。


这种情况在 Trustpilot 上有用户吐槽过——买了流量但没自动激活。**遇到时直接开工单催，比干等强**。

## 六、Evoxt 工单响应时间：到底要等多久

这是大家最关心的，也是 Evoxt 评价里分歧最大的一块。综合官方承诺、社区反馈和实际用户评价，大致情况是这样：

- **官方承诺**：24/7 技术客服在线。
- **实际常态**：**4～8 小时**收到首次回复，复杂问题（如换机房、退款审核）可能 1～3 个工作日。
- **高峰时段**：偶有用户反映 12 小时以上才回。
- **紧急 Abuse 投诉**：因为有 24 小时硬性 deadline，处理相对及时。

> Trustpilot 上的真实评价比较两极：有新加坡用户称赞"退款处理又快又顺畅"，也有用户吐槽超流量后两天没激活、客服"答非所问"。**工单系统本身不算慢，但偶有抽风，急事建议双管齐下。**

## 七、工单之外的求助渠道：Discord / Telegram

如果你等不及工单的 4～8 小时，Evoxt 还维护着社区频道，**响应通常比工单快**：

- **Discord 官方服务器**：日常技术问题、机房状态、临时故障都能问，社区里也常驻工作人员。
- **Telegram 频道**：偏向公告和促销推送，但也能联系到人。

不过要明确：**这些渠道不能替代工单走正式流程**。退款、Abuse 响应、套餐变更这种需要留痕的，最终还是得以工单为准。Discord/Telegram 更像"先问一句看看是不是普遍问题"的前哨站。

## 八、Evoxt 全套餐价格表（Standard / Premium / Premium Plus 三档全覆盖）

写到这里顺便把 Evoxt 当前在售的全部套餐整理出来。Evoxt 把套餐按**网络质量**分了三档：Standard（标准线路）、Premium Network（优质线路，目前只有香港和大阪）、Premium Plus Network（马来西亚 Premium 节点）。同档内套餐规格一致，区别在流量配额——线路越好，给的流量越少。

### Standard Network（标准线路）

覆盖机房：美国、英国、加拿大、德国、波兰、阿姆斯特丹、东京、马来西亚、澳大利亚

| 套餐 | CPU | RAM | 存储 | 月流量 | 备份 | 月价 | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VM-0.5 | 1 核 (最高 6.0 GHz) | 512 MB | 5 GB | 500 GB | 每周异地 | $2.99 | [部署 VM-0.5](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-0.75 | 1 核 (最高 6.0 GHz) | 1 GB | 10 GB | 750 GB | 每周异地 | $4.99 | [部署 VM-0.75](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-1 | 1 核 (最高 6.0 GHz) | 2 GB | 20 GB | 1000 GB | 每周异地 | $5.99 | [部署 VM-1](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-1.5 | 2 核 (最高 6.0 GHz) | 2 GB | 20 GB | 1500 GB | 每周异地 | $6.95 | [部署 VM-1.5](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-2 | 2 核 (最高 6.0 GHz) | 4 GB | 30 GB | 2000 GB | 每周异地 | $11.99 | [部署 VM-2](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-3 | 4 核 (最高 6.0 GHz) | 4 GB | 30 GB | 3000 GB | 每周异地 | $14.99 | [部署 VM-3](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-4 | 4 核 (最高 6.0 GHz) | 8 GB | 60 GB | 4000 GB | 每周异地 | $23.99 | [部署 VM-4](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-6 | 8 核 (最高 6.0 GHz) | 8 GB | 60 GB | 5000 GB | 每周异地 | $29.99 | [部署 VM-6](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-8 | 8 核 (最高 6.0 GHz) | 16 GB | 80 GB | 6000 GB | 每周异地 | $47.99 | [部署 VM-8](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-12 | 16 核 (最高 6.0 GHz) | 16 GB | 80 GB | 8000 GB | 每周异地 | $60.95 | [部署 VM-12](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-16 | 16 核 (最高 6.0 GHz) | 32 GB | 100 GB | 10 TB | 每周异地 | $95.99 | [部署 VM-16](https://console.evoxt.com/deploy.php?aff=1168) |

### Premium Network（优质线路）

覆盖机房：香港、大阪

| 套餐 | CPU | RAM | 存储 | 月流量 | 备份 | 月价 | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VM-0.5 | 1 核 (最高 6.0 GHz) | 512 MB | 5 GB | 250 GB | 每周异地 | $2.99 | [部署 VM-0.5](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-0.75 | 1 核 (最高 6.0 GHz) | 1 GB | 10 GB | 250 GB | 每周异地 | $4.99 | [部署 VM-0.75](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-1 | 1 核 (最高 6.0 GHz) | 2 GB | 20 GB | 500 GB | 每周异地 | $5.99 | [部署 VM-1](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-1.5 | 2 核 (最高 6.0 GHz) | 2 GB | 20 GB | 500 GB | 每周异地 | $6.95 | [部署 VM-1.5](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-2 | 2 核 (最高 6.0 GHz) | 4 GB | 30 GB | 1000 GB | 每周异地 | $11.99 | [部署 VM-2](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-3 | 4 核 (最高 6.0 GHz) | 4 GB | 30 GB | 1000 GB | 每周异地 | $14.99 | [部署 VM-3](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-4 | 4 核 (最高 6.0 GHz) | 8 GB | 60 GB | 2000 GB | 每周异地 | $23.99 | [部署 VM-4](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-6 | 8 核 (最高 6.0 GHz) | 8 GB | 60 GB | 2000 GB | 每周异地 | $29.99 | [部署 VM-6](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-8 | 8 核 (最高 6.0 GHz) | 16 GB | 80 GB | 3000 GB | 每周异地 | $47.99 | [部署 VM-8](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-12 | 16 核 (最高 6.0 GHz) | 16 GB | 80 GB | 3000 GB | 每周异地 | $60.95 | [部署 VM-12](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-16 | 16 核 (最高 6.0 GHz) | 32 GB | 100 GB | 5000 GB | 每周异地 | $95.99 | [部署 VM-16](https://console.evoxt.com/deploy.php?aff=1168) |

### Premium Plus Network（马来西亚 Premium 节点）

| 套餐 | CPU | RAM | 存储 | 月流量 | 备份 | 月价 | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VM-0.5 | 1 核 (最高 6.0 GHz) | 512 MB | 5 GB | 150 GB | 每周异地 | $3.49 | [部署 VM-0.5](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-0.75 | 1 核 (最高 6.0 GHz) | 1 GB | 10 GB | 250 GB | 每周异地 | $4.99 | [部署 VM-0.75](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-1 | 1 核 (最高 6.0 GHz) | 2 GB | 20 GB | 300 GB | 每周异地 | $5.99 | [部署 VM-1](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-1.5 | 2 核 (最高 6.0 GHz) | 2 GB | 20 GB | 300 GB | 每周异地 | $6.95 | [部署 VM-1.5](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-2 | 2 核 (最高 6.0 GHz) | 4 GB | 30 GB | 600 GB | 每周异地 | $11.99 | [部署 VM-2](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-3 | 4 核 (最高 6.0 GHz) | 4 GB | 30 GB | 700 GB | 每周异地 | $14.99 | [部署 VM-3](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-4 | 4 核 (最高 6.0 GHz) | 8 GB | 60 GB | 1000 GB | 每周异地 | $23.99 | [部署 VM-4](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-6 | 8 核 (最高 6.0 GHz) | 8 GB | 60 GB | 1250 GB | 每周异地 | $29.99 | [部署 VM-6](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-8 | 8 核 (最高 6.0 GHz) | 16 GB | 80 GB | 2000 GB | 每周异地 | $47.99 | [部署 VM-8](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-12 | 16 核 (最高 6.0 GHz) | 16 GB | 80 GB | 2500 GB | 每周异地 | $60.95 | [部署 VM-12](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-16 | 16 核 (最高 6.0 GHz) | 32 GB | 100 GB | 4000 GB | 每周异地 | $95.99 | [部署 VM-16](https://console.evoxt.com/deploy.php?aff=1168) |

**几个省钱要点**：

- **预付折扣**：选 6 个月账期自动 5% off，12 个月账期自动 10% off，最长支持 3 年预付。
- **Affiliate Code**：结账时输入推荐码可叠加 5% 折扣，与预付折扣可叠加。
- **支付方式**：信用卡 / 借记卡、PayPal、Bitcoin、USDT Tron、Alipay（支付宝，对中国用户更友好、手续费更低）。

> 三档线路怎么选？**国内用户优先 Premium（香港/大阪）或 Premium Plus（马来西亚 Premium）**，CN2 / 优质路由到大陆延迟低、丢包少；预算紧或服务器在国外用的，Standard 完全够。

## 九、Evoxt 工单常见问题 FAQ

**Q1：工单支持中文吗？**

官方工单系统是英文界面，但 Evoxt 维护了完整的中文使用指南（guides-ch），客服也能用中文回复，社区里有用户反馈"用中文提交工单，30 分钟内就收到回复"。**保险起见，关键信息（Service ID、IP、诉求）建议中英双语标注**。

**Q2：Abuse 工单不回会怎样？**

按 Evoxt 服务条款：收到 Abuse 投诉后**24 小时内必须响应并整改，72 小时未解决服务器会被终止且不退款**。这类工单优先级最高，看到邮件立刻处理。

**Q3：账户余额能退吗？**

不能。Trustpilot 上有用户吐槽过："账户里还有余额，被告知不可退。"**充值时一次别充太多**，按需购入。

**Q4：工单提交后能撤销或编辑吗？**

不能直接编辑，但可以在工单里追加回复补充信息。如果开错了部门，开一张新工单并引用旧 Ticket ID 让客服合并即可。

**Q5：退款多久到账？**

Evoxt 官方说法是 3 个工作日内审核，审核通过后退回原支付通道。信用卡 / PayPal 通常 3～7 天到账，加密货币退款视链上确认时间而定。

## 十、写在最后

Evoxt 这家商家的产品力其实是不错的——6.0 GHz Turbo 的 AMD EPYC Genoa、NVMe SSD、每周自动异地备份、16 个全球节点，价格还压在 $2.99 起，性价比在整个 VPS 圈子里都属于第一梯队。但它的**服务流程偏"自服务"**，工单是几乎唯一的官方沟通渠道，且响应时间不算顶快，这一点必须事先心里有数。

把工单写好、把部门选对、把 Service ID 和测试数据备齐——这套组合拳打顺了，Evoxt 的工单体验其实不输很多大厂。真有急事就同时戳一下 Discord，效率会高一截。

如果你还没入手，可以从 👉 [VM-1 Standard](https://console.evoxt.com/deploy.php?aff=1168) 起步（1 核 2 GB / $5.99 月），这是公认性价比最高的入门档，跑轻量站点、Discord Bot、个人 VPN 都够用；要中国大陆方向延迟低，就直接选 👉 [香港 Premium 节点](https://console.evoxt.com/deploy.php?aff=1168)。机器有问题，按上面几套模板开张工单，多半能解决。
