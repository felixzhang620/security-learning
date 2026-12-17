# Security Learning

我的网络安全学习记录。

## 正在学

- Cisco Networking Academy《网络安全简介》（Introduction to Cybersecurity）

## 免费学习资源

不用买书，先用免费的：

- **中文免费课程：《网络安全-应用技术与工程实践》**（北京理工大学，学堂在线）
  - 系统梳理网络空间安全技术体系：加密认证、防火墙与入侵检测、云计算、物联网和区块链安全，强调工程实践。
  - 入口：https://www.classcentral.com/course/xuetangx-375160
- **免费开放教材（英文 PDF）：*Cybersecurity: Theory, Practice, and Ethics***
  - Devharsh Trivedi 著，2026 年版，CC BY 4.0 开放授权，可免费下载、打印自学。
  - 内容：基础、密码学、网络、攻防、数字取证、应急响应、隐私与法律等。
  - 在线版：https://book.com.puter.tips/intro.html
  - PDF 下载：https://zenodo.org/records/20576491/files/Cybersecurity_Theory_Practice_Ethics.pdf?download=1
  - 英文看不懂的段落，复制给 AI 翻译 + 用生活例子解释，再把自己的理解记进 `notes/`。
- 付费参考（可选，去图书馆借，不用买）：《网络安全原理与实践》，陈兵等，清华大学出版社，2025 年 9 月，ISBN 9787302696124。

### 免费练习平台（按顺序来，别同时开一堆）

1. **OverTheWire Bandit** — 先练 Linux 命令行，SSH 登录一关一关找密码，完全免费，不用注册。入口命令：`ssh bandit0@bandit.labs.overthewire.org -p 2220`，初始密码 `bandit0`。
2. **攻防世界（XCTF）** — 中文，有新手/进阶/高手分区，免费。https://adworld.xctf.org.cn/home/index
3. **NSSCTF** — 中文，免费，有提示系统和题单，适合专项补弱。https://www.nssctf.cn/index
4. **PortSwigger Web Security Academy** — Web 安全最强的免费课，每个漏洞都有讲解 + 在线实验（SQL 注入、XSS、CSRF、SSRF 等），英文。https://portswigger.net/web-security
5. **picoCTF** — 卡内基梅隆大学做的，免费，题目对新手友好，有浏览器终端不用装环境。https://picoctf.org
6. **TryHackMe 免费房间** — 引导式学习对新手最友好，但免费版每天浏览器机器时间有限，很多完整路径要付费，只刷标 free 的房间。https://tryhackme.com
7. **BUUCTF** — 中文，免费，历年大赛真题复现，题库全，难度跨度大，适合后面刷。https://buuoj.cn/

### 中文知识库（查概念用）

- **CTF Wiki** — 中文 CTF 知识库，覆盖各方向基础到进阶。https://ctf-wiki.org
- **Hello CTF** — 中文 CTF 入门教程和平台指南。https://hello-ctf.com/hc-start/

> 规矩：只在这些练习平台和自己拥有的设备/虚拟机上测试，不碰真实网站和别人的系统。

## 怎么用 AI 帮我学

AI 当助教，不当替身。每学一节，按这个顺序用：

1. **先自己看，再让 AI 讲**：先读课程/书上那一节，看不懂的地方再问 AI「用一个生活例子解释这个概念，并指出它和上一节的关系」。
2. **让 AI 出题考我**：学完一节，让 AI 出 5 道题（选择 + 简答），我先答，AI 再批改并指出错在哪。答不出的记进 `questions.md`。
3. **实验只在自己的环境做**：让 AI 帮我设计能在自己虚拟机/局域网里做的练习，先说清每条命令是干什么的、会改什么，我确认后再运行。只对自己拥有或明确授权的设备做测试。
4. **报错原样发给 AI 复盘**：命令、报错、我以为的原因一起发，让 AI 帮我定位，并把结论记进 `labs/`，方便以后查。
5. **总结自己写，AI 只检查**：每节的笔记我先写三件事（学了什么、动手做了什么、还有什么没搞懂），再让 AI 检查有没有概念错误。
6. **不喂敏感信息**：不把密码、token、账号信息发给 AI，也不写进这个仓库。AI 给的命令和结论，要能和书/官方文档对上才算数。

## 记录方式

- 每学完一节，记三件事：学了什么、动手做了什么、还有什么没搞懂
- 实验命令和报错原样留下来，方便以后复盘
- 不放密码、token 和任何账号信息

## 目录计划

- `notes/` — 课程笔记
- `labs/` — 实验记录
- `questions.md` — 没搞懂的问题清单
