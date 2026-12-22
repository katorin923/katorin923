# 你好，我是 KatoRin

我在学计算机科学与技术，主要用 Java 写后端，也用 Python 做检索和工具调用。平时还会用 Blender 练习建模和动画。

[个人博客](https://katorinfun.com/)　[项目展示](https://katorinfun.com/projects)　[技术文章](https://katorinfun.com/articles)

## 四个项目，四个我想弄明白的问题

### [存档商店](https://github.com/katorin923/archive-mall) · 2026

**下单成功了，手机没收到响应，再点一次会怎样？**

商品已经从购物袋里移走了。如果照原流程从头校验，重试会提示数量不足。我的做法是先核对请求号和订单内容，再决定是返回原订单，还是继续结算。

用 Spring Boot、MySQL 和 RabbitMQ 处理订单，用 uni-app 开发商城。Python 服务把商品检索接给 DeepSeek。公开版含示例商品和测试收银台，支付宝沙箱接入中。

[看结算代码](https://github.com/katorin923/archive-mall/blob/main/backend/src/main/java/com/lwyatt/backend/order/Checkout.java) · [读订单和支付复盘](https://katorinfun.com/articles/4)

### [折页](https://github.com/katorin923/zheye-agent) · 2026

**助手答对了，是检索到了原文，还是记得上一次回答？**

我用 FastAPI 和 SQLite 做了一个本地知识库助手。回答下方可以展开 BM25 命中的片段，也可以核对 Bangumi 查询返回的条目。仓库里有一个不需要模型密钥的短追问测试。

[看检索实现](https://github.com/katorin923/zheye-agent/blob/main/server.py) · [读检索实验](https://katorinfun.com/articles/3)

### [VoiceStudio](https://github.com/katorin923/voice-studio) · 2026

**能不能让角色保留自己的声音，又跟着我示范的节奏说话？**

我把配音分成两部分。示范录音提供语速和停顿，角色音色由本机的 Qwen3-TTS 合成。工作台可以盲听多个候选，逐句确认后导出 WAV、字幕和时间轴。仓库包含无需模型即可运行的测试。

[看配音计划生成逻辑](https://github.com/katorin923/voice-studio/blob/main/engine.py) · [读配音工作台开发笔记](https://katorinfun.com/articles/5)

### [个人博客](https://github.com/katorin923/katorin-blog-springboot) · 2025 年初版

**一篇 Markdown 怎么变成你在浏览器里看到的文章？**

从后台编辑、MyBatis 存储到 Thymeleaf 渲染，我把整条流程做了一遍。后来调整文章地址时，也给读者收藏的旧链接留了入口。

[看文章控制器](https://github.com/katorin923/katorin-blog-springboot/blob/main/src/main/java/com/lwyatt/controller/blog/ArticleController.java) · [读建站记录](https://katorinfun.com/articles/2)
