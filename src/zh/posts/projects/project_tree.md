(盘点后端开发那些值得学习的优秀开源项目)[https://github.com/0voice/cpp_backend_awsome_blog/blob/main/%E3%80%90NO.505%E3%80%91%E7%9B%98%E7%82%B9%E5%90%8E%E7%AB%AF%E5%BC%80%E5%8F%91%E9%82%A3%E4%BA%9B%E5%80%BC%E5%BE%97%E5%AD%A6%E4%B9%A0%E7%9A%84%E4%BC%98%E7%A7%80%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE.md]
Libev
Redis
Nginx
SQLite
Linux
% C++
TinyWebServer
OpenSSL
% Go
Docker
Kubernetes
Etcd
% Java
Netty
Spring

## C端业务场景

### 身份认证与权限控制 Auth
- 身份凭据

### 商城系统
- 基于品类、关键词搜索
- 购物车
- 下单
- 查看订单

### 聊天室 WhatsApp
- 新建群聊
- 接发消息/媒体
- 离线接受信息
- 音频视频对话

### 电商平台
- 浏览与查看商品
- 购物车
- 订单系统
- 秒杀系统

### 票务系统
- 限流（Rate Limiter）

### 视频分享平台 Youtube
- 视频上传、播放、搜索
- 支持5亿日活，支持大数据量观看、下载
- 流处理、近似技术、count-min sketch、时间序列数据库

### 用户社交系统 Twitter、Facebook
- 发送推文
- 关注用户
- 看到他人的推文 feed流
- 推文搜索

### 短视频平台 TikTok
- 上传视频
- 流式/观看视频
- 基于历史给用户生成个性化feed

### 在线刷题平台OJ Leetcode
- 浏览题目
- 查看问题
- 提交代码解答
- 评判系统

### 约会软件 Tinder
- 个人资料管理
- 发现心动嘉宾
- 滑动决定喜欢
- 匹配系统

### 音乐软件平台 Spotify
- 搜索
- 播放某个音轨
- 创建播放单

### 股票交易平台 Robinhood
- 查看市场股票实时数据
- 查看持仓
- 买入卖出订单
- 查看订单

### 直播平台
- 实时直播
- 直播实时评论

### 广告点击聚合器

### 云端硬盘

## B端业务场景

### BI 
DataEase


## 中台与基架

### RPC框架

### 网络爬虫



## 个人工具

视频解析

空间备份整理

A1 基模一强化，harness跟着失效，唯一有效在于评测

A2 做简单无ai的经典游戏作为实验对象，做出来评测没有太多实用性。但是可以使用不同api在同一组实验环境/bench下测试，展示好看。

A4、A5 看不明白是什么东西

A7 修理仓库，对与coder非常有价值的课题，但是写的代码少，没有那么感兴趣。

A9 有用，但是要想一个好的场景，比如写好的文章、博客，可以据此研究好的skill是什么样的，skill的迭代
- video generation （特定主题，可以适用于科普up、娱乐游戏up）

A10 写综述属科研相关，我没有那么喜欢科研。

A11 可以自己做来玩的项目，主要问题在于我不太熟悉kaggle这个主题

与AI深度讨论后：Harness不容易被替代的价值是：
- 可回放的任务环境
- 独立 checker
- 留出任务集
- 状态约束系统
- 错误分类体系
- 模型无关的记忆接口
- 质量—延迟—成本曲线
- 多模型回归测试
- 能检测奖励作弊或状态泄漏的评测协议
因此A类选题harness的意义是把模糊产品目标转化为可执行、可复现、可回归的评测系统。

B1 GPU类任务不好合作，数据下载和预处理比想象中耗时；小模型可能看不出明显质量差异；质量过滤会同时改变主题分布；0.5B 容易消耗掉所有时间；四次训练任意一次崩溃都会影响完整性。OLMO

B2 需要完成：
tokenizer；causal Transformer decoder；attention 和 causal mask；MLP、normalization、residual；AdamW；learning-rate schedule；gradient accumulation；checkpoint；validation；profiling。
固定模型，只改变一个 throughput setting。对相同的小型 Transformer，PyTorch SDPA attention 相比手写 eager attention，在不同 sequence length 下能否提高训练吞吐量并降低显存，同时保持相同的验证损失？
痛点：直接复制 nanoGPT，无法说明哪些部分是自己实现的。个人认为对于个人技术理解提升大，但是依然需要寻找对口实习去转化，与职业规划不符合。

B4 大模型协助直接更改LLM权重

B6 which tokens learn? 

B7 


B类很多和知名公开课一样CS336，能很底层的去学习到相关知识，但是需要往这方面从业才有机会，当然往算法去转未必不是坏事，可以了解一些基础，但是我想


C1 题材看着很不错，但是实验设置非常鸡肋，GTA作为超级开放式游戏，如果引入agentic npc，对游戏的稳定性、运行延迟等有很大的考验，而且传统npc已经能带来很不错的体验，agentic npc没有明显优势，除非和朋友是队友，npc带来的情感体验无法衡量，玩法上gta已经比较成熟了。

C2 不太熟three.js，但是玩家偏好变化多，游戏前提还是要有世界观和背景，这个选题的目的也是拆分出游戏开发的一个环节——游戏资产建设工程，使用图像生成 3D 的模型去帮助开发，也需要稍微熟悉一些相关内容。

C5 3D场景适合用在居家设计，好奇这部分如何设计？论文EditRoom: LLM-parameterized Graph Diffusion for Composable 3D Room Layout Editing是怎么写的？

C6 具身相关，包括硬件的我暂时做不了。

C8 流式 ASR、LLM、流式 TTS，重交互的场景，比较喜欢有趣。

C10 不太了解难度——冻结的 LLM 规划器（文本观察，每步一次调用）· 带模型预测控制的小型学习世界模型 · 二者结合（LLM 设定子目标，潜空间规划器执行），每回合墙钟时间匹配。

C系列的难点在于老师点出的坑：场景很漂亮但没有留出测试。一次长时间游玩就被报告为"它能用"。执行动作的模型同时给答案打分。报告延迟却不说硬件。把 LLM NPC 与脚本 NPC 放在脚本根本没写过的任务上比较。保持环境小、测试集固定、检查器独立。
这可能意味着任何工作我都要熟悉其测试环境和场景，所以我需要更加了解每个选题的相关工作。

C11 短剧流水线，非常有意思，需要思考门槛护城河

C12

C14

C18

openrouter任意使用ai api

D1 

D3 检查中转站后的LLM是哪个，混合比例？思考strategy

D8