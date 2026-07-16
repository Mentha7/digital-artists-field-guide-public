# Digital Artist’s Field Guide / 数字艺术家的观察手册

**中文** · [English](README.en.md)

一本从艺术家的问题出发，重新认识数字图像、创作工具和它们背后想法的开放手册。🌱

> 一个只能处理有限数字的机器，怎样画出曲线、光、透明，以及我们眼中近乎无限的世界？

[开始阅读](#开始阅读-) · [概念补充](#概念补充-) · [这本手册怎样写](#这本手册怎样写-) · [完整路线图](#路线图-) · [参与创作](#参与创作-) · [许可](#许可-)

## 这是什么？ 🔍

做数字艺术时，我们每天都在使用 Pixel、Vector、Alpha、Layer、Blend Mode 和各种图片格式。它们早已藏进软件的按钮和菜单里，用起来似乎理所当然，但只要多问一句，许多有趣的问题就会冒出来：

> 为什么有的图片放大后会露出一个个方格？  
> 一条曲线怎样才能放大多少倍都不模糊？  
> 透明是一种颜色，还是颜色之外的另一条信息？  
> 为什么画布上需要图层，保存时又需要那么多图片格式？

这本手册不打算挨个介绍软件功能。我们更想回到工具出现以前，看看人们当时遇到了什么麻烦，旧办法为什么不够用，后来又怎样一步步想出新的方法。

弄清这段来龙去脉以后，我们记住的就不只是“这个按钮在哪里”。即使换了软件，界面和操作方式都变了，我们仍然知道自己在处理什么，又该怎样作出选择。

## 开始阅读 📖

| 章节 | 从这个问题开始 | 中文 | English |
| --- | --- | --- | --- |
| 第一章 · 用有限模拟无限 · Pixel | 一个有限的机器，怎样容纳看起来连续的世界？ | [阅读](chapters/01-why-pixel.md) | [Read](chapters/01-why-pixel.en.md) |
| 第二章 · 保存规则，而不是结果 · Bézier / Vector | 一条曲线，能不能不靠无数个点存在？ | [阅读](chapters/02-why-bezier.md) | [Read](chapters/02-why-bezier.en.md) |

## 概念补充 🌱

主篇负责把故事向前推进，Supplement A 则沿途打开一些值得多停留一会儿的岔路：采样为什么会制造假象，控制点怎样牵引曲线，Alpha 如何参与合成，数字颜色又为什么需要在线性空间与 Gamma 空间之间来回转换。

[阅读中文版 Supplement A](supplements/A-new-concepts-chapter-01-07.md) · [Read Supplement A in English](supplements/A-new-concepts-chapter-01-07.en.md)

| 对应章节 | 收录的补充概念 |
| --- | --- |
| 第一章 · Pixel | Sampling、Aliasing |
| 第二章 · Bézier / Vector | Anchor Point、Control Point、De Casteljau Algorithm |
| 第三章 · Alpha | Channel、Premultiplied Alpha |
| 第四章 · Layer | Composite、GPU |
| 第五章 · Blend Mode | Linear Color、Gamma Space、Porter–Duff Operators |
| 第六章 · Rasterize | Interpolation |
| 第七章 · Selection | Feather、Quick Mask、Morphology、Color Range |

## 这本手册怎样写？ 🌿

每一章都从一个真正的问题开始。我们先看看旧办法，保留那些笨拙、绕远却很重要的尝试，再慢慢走到今天熟悉的概念。

有些问题适合用故事讲，有些需要公式，有些画成 ASCII 图反而一眼就懂。我们也会设计可以亲手完成的小实验和艺术项目，让知识不只停在解释里，而是重新回到画面、材料和工作室中。🎨

这里允许比喻，也允许好奇心拐一点弯，但不会让比喻代替事实。我们希望文字自然、具体，把复杂的事说清楚，又不假装所有问题都有一个轻易确定的答案。

## 路线图 🗺️

`[x]` 表示中文和英文版本都已基本完成
`[ ]` 表示仍在等待写作和修改

### 🖥️ Volume I · The Digital Canvas / 数字画布

- [x] 01 用有限模拟无限 · Pixel
- [x] 02 保存规则，而不是结果 · Bézier / Vector
- [ ] 03 Alpha 与透明
- [ ] 04 Layer 与可编辑结构
- [ ] 05 Blend Mode 与颜色关系
- [ ] 06 Rasterize：规则如何落成 Pixel
- [ ] 07 Selection：局部如何被指定
- [ ] 08 Clipping Mask、Layer Mask 与 Alpha Lock
- [ ] 09 Brush Engine：数字画笔为什么像连续的一笔？
- [ ] 10 GPU：一笔落下时谁在计算？

### 🌈 Volume II · Light & Color / 光与颜色

- [ ] RGB：眼睛为什么决定了屏幕？
- [ ] CMYK：纸为什么需要减色？
- [ ] Spot Color 与 Riso
- [ ] HSL / HSV / Lab
- [ ] Gamut 与超出色域
- [ ] ICC Profile 与颜色管理
- [ ] HDR 与显示亮度

### 💾 Volume III · Image & Memory / 图像与存储

- [ ] PNG
- [ ] JPEG
- [ ] TIFF
- [ ] GIF
- [ ] SVG
- [ ] PSD / Procreate 工程文件
- [ ] PDF：为什么它更像容器？
- [ ] 压缩、位深与元数据

### ✏️ Volume IV · From Pencil to Print / 从笔尖到印刷

- [ ] Apple Pencil 输入
- [ ] PPI、DPI 与观看距离
- [ ] Bleed、Trim 与 Safe Area
- [ ] CMYK 转换与软打样
- [ ] RIP、网点与印刷机
- [ ] 数码印刷、胶印、丝网与 Riso
- [ ] 明信片、艺术微喷与出版交付


## 参与创作 🤝

这本手册欢迎不同大小的贡献。你不必一次写完一整章，也可以只做其中一件事：

- 补充一段真正做过、也真正踩过坑的创作经验；
- 纠正技术、历史、公式或术语中的错误；
- 把一张难懂的图重新画清楚；
- 创作任何与章节有关的 ASCII 艺术；
- 设计一个读完就想动手试试的小实验或艺术项目；
- 修改不自然的中文或英文表达；
- 提出一个我们还没有想到的问题。

准备开始时，可以先读[中文贡献指南](CONTRIBUTING.md)。想写新内容，也可以复制[章节创作模板](CHAPTER_TEMPLATE.md)。不熟悉 Git 没有关系，通过 Issue 留下文字、草图、资料或想法，同样可以参与。📬

中文和英文不必逐句对应。两个版本需要说清同样的事实，但可以有不同的标题、节奏和 ASCII 排版。自然地写，比留下翻译腔更重要。

## 许可 📜

除非文件另有说明，本项目的文字、原创 ASCII 图、教学练习、Markdown 模板及其他非软件内容采用 [Creative Commons Attribution-ShareAlike 4.0 International](LICENSE) 授权。

你可以分享、翻译和改编这些内容，也可以用于商业目的，但需要注明来源、说明所作修改，并以相同或兼容的许可发布改编版本。第三方资料、商标、软件名称以及另有许可说明的内容不包含在这一授权中。

---

如果一个工具曾让你停下来想：**它是如何工作的？它究竟在做什么？**——这本手册也许正适合你。
