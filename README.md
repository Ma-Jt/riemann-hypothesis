# 黎曼猜想 · 素数的节奏

**[在线观看 ↗](https://ma-jt.github.io/riemann-hypothesis/)**　·　**[下载 1080p 原片 ↓](https://github.com/Ma-Jt/riemann-hypothesis/releases/latest/download/Riemann-Hypothesis.mp4)**　·　[中文字幕](https://github.com/Ma-Jt/riemann-hypothesis/releases/latest/download/Riemann-Hypothesis.srt)　·　[查看 Releases](https://github.com/Ma-Jt/riemann-hypothesis/releases/latest)

> 今天用一分多钟，带大家学习一下黎曼猜想。先打开声音，听听素数的节奏。

**Riemann-Hypothesis.mp4**（71.3 MiB）　1 分 47 秒 · 中文旁白与画内字幕 · 1920 × 1080 · 30 帧/秒

[![黎曼猜想 · 素数的节奏，点击观看](docs/cover.jpg)](https://ma-jt.github.io/riemann-hypothesis/)

## 为什么有时连响两声，有时要等好一会儿？

从 1 开始匀速往前数，遇到素数就敲一下。11 和 13 只差 2，23 到 29 却要走 6 步。每响一声，就把笔抬高一格。数到 30，恰好画出 10 级台阶。

![数到 30，一共遇到 10 个素数](showcase/count.jpg)

## 那条直线是什么？

黎曼 ζ 函数可以把正整数的无穷和与素数的无穷乘积联系起来。把函数延拓到复平面上，能让函数值等于零的输入叫作零点。

去掉 −2、−4、−6、……这些负偶数，黎曼猜想说，**其余零点的实部全都等于 ½**。在图上，它们就排在同一条竖线上。

![临界带里实部等于二分之一的直线](showcase/line.jpg)

## 再听一次，能认出刚才的阶梯吗？

跳到 **01:10**，看金色曲线怎么变化。在黎曼显式公式中，逐步加入 1 对、10 对、100 对、500 对零点，曲线会在 11、13、17、19、23、29 附近陡然升高。每次升高，都对应开头的一个音符。

![500 对零点给出的近似与实际素数计数阶梯](showcase/steps.jpg)

金线保留了有限项近似产生的波纹。这个演示解释零点与素数分布的关系，有限次计算本身不能证明关于全部零点的命题。

## 制作与延伸阅读

画面用 Python 和 Skia 逐帧绘制，配乐由代码合成，中文旁白使用微软 Edge 云希语音。没有使用视频生成模型。

- [克雷数学研究所 · 黎曼猜想](https://www.claymath.org/millennium/riemann-hypothesis/)
- [NIST · ζ 函数的零点](https://dlmf.nist.gov/25.10) 与 [片尾算例使用的误差界](https://dlmf.nist.gov/27.12.E7)
- [加州大学河滨分校 · 逐对加入零点的黎曼显式公式](https://math.ucr.edu/home/baez/mathematical/riemann_explicit_formula/riemann_explicit_formula.html)

[返回作品目录 ↗](https://ma-jt.github.io/project-catalog/)
