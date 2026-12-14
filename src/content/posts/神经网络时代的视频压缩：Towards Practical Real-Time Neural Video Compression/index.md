---
title: 神经视频压缩，熵编码的生态位究竟在何方
published: 2026-12-03
updated: 2026-12-10
description: 从传统视频编码到神经视频压缩，梳理 NVC 的范式、关键模块、评估协议与开放问题。
image: ""
tags: ["视频压缩", "神经视频压缩", "论文笔记"]
category: 视频压缩
sourceLink: https://doi.org/10.20944/preprints202604.0035.v1
draft: false
---

> 原文：Ge Gao et al., *Advances in Neural Video Compression: A Review and Benchmarking*, Preprints.org, 2026. DOI: [10.20944/preprints202604.0035.v1](https://doi.org/10.20944/preprints202604.0035.v1)

## 1. 视频压缩基础

### 1.1 从图像压缩到视频编码

如何把大容量的视频（YUV/RGB）压缩为小容量的呢？我们首先需要明确一点，压缩的核心目的在于消除数据冗余。而数据冗余一般是通过三种方式来进行的：

1. **变换编码**：将像素数据转换到频域（如传统的离散余弦变换 DCT，小波变换等），以集中能量、去除**空间冗余**（即相邻像素之间的相似性）。

2. **量化**：舍弃人眼不敏感的高频细节信息，这是产生“有损压缩”的关键步骤。

3. **熵编码**：对量化后的数据进行无损压缩（如 Huffman 编码、算术编码），进一步去除统计冗余。

以JPEG方法为例，JPEG首先会将整幅图像均匀分割成不重复的 **8×8 像素的小图像块**，然后对每个 8×8 的图像块进行离散余弦变换（DCT，Discrete Cosine Transform），使用量化表对 DCT 变换后的系数进行除法运算并取整。由于人眼对高频细节（如细微的纹理变化）不敏感，量化过程会大幅度削减甚至直接舍去高频系数，而保留低频主流分量。经过量化后，数据中会出现大量的连续零值（尤其是高频部分）。JPEG 会采用**不定长编码**（如霍夫曼 Huffman 编码或算术编码）等统计压缩方法，对这些量化后的数据进行无损压缩，进一步减小文件体积，最终生成 JPEG 文件。

压缩损失很自然地，就应该出现在量化与反量化步骤上，这就是块效应，振铃效应等伪影会出现的原因。

![JPEG 压缩流程](./images/01-jpeg-compression.png)

图 1：JPEG 压缩原理图

视频本质上是数张连续的图像，而只处理单张图片内部的空间冗余显然是不够的，除了空间冗余，必须重点处理**时间冗余**（即相邻视频帧之间高度相似的部分）。那么对于这一部分，我们一般考虑运动估计与运动补偿的方法。即通过基本帧去看下面几帧的残差，通过单帧画面与残差来计算多帧画面。

### 1.2 视频编码结构

为了适应广泛的应用场景，现代视频编码标准定义了多种常用的编码结构（编码模式），每种结构都与不同的编码延迟、帧独立性和编码效率特性相关联。

MPEG、VVC 和 VTM 定义了三种主要的编码模式：全帧内（All Intra）、低延迟（Low Delay）和随机访问（Random Access）。

- 在**全帧内**编码模式下，每一帧都作为帧内帧独立编码，完全消除了时间预测。这种模式实际上等同于图像压缩，因此与其他两种模式相比，其编码效率要低得多。然而，由于缺乏帧间预测，它不会引入任何错误传播或编码延迟。
- 相比之下，**低延迟**模式采用 IPPP 编码结构，在一个帧内周期内包含一个帧内（I）帧，其余为 P 帧（见注 1），通过进一步利用时间冗余进行编码。由于编码的帧顺序与时间顺序保持一致，这种配置提供了最小的编码延迟，使其适用于视频会议和实时直播等实时通信应用。由于利用了帧内/帧间的空间和时间冗余，其编码效率相比全帧内模型也得到了显著提升。
- 另一种模式，**随机访问**（Random-Access），被定义为采用分层 B（双向预测）帧编码结构，以有限的编码延迟为代价换取更好的编码性能。这使其适用于点播流媒体等不需要实时编码的应用。

**注 1**：P 帧和 B 帧的定义与 VVC 编码配置中的定义并不完全相同。在本文中，P 帧指的是在帧间预测中仅使用时间上先前的帧的帧，而 B 帧指的是允许双向运动预测的帧。


### 1.3 传统视频编解码器

下面介绍目前常用的几种视频编码方法：

**H.264（AVC/MPEG-4 Part10）：** 混合视频编码框架，主要分为四步做处理：
1. 预测编码：帧内预测（对关键帧消除空间冗余）；帧间预测（通过运动估计在P帧或B帧中寻找与当前块最相似的区域，计算运动矢量，然后计算残差来进行压缩。值得注意的是，H.264的创新就在于，其支持可变块大小（从16×16到4×4）和**亚像素精度**的运动补偿，极大提高了预测的准确度）；
以下图为例，对于每帧图像来说，都是经过frame -> slice ->block (-> subblock) 这几个阶段的，在编码中可以理解为该帧的处理是所有宏块的并行处理。那么对于ME，MC与帧内预测模块，都是在参考帧中为每个block（或subblock）寻找最相似的区域，计算运动矢量。

![H.264 编码器](./images/02-h264-encoder.png)
![H.264 解码器](./images/03-h264-decoder.png)
图 2：H.264 的编码器与解码器

2. 变换与量化：Integer DCT，量化
3. 熵编码：两种方式，CAVLC(基于上下文的自适应可变长度编码），CABAC（基于上下文的自适应二进制算术编码）。实际上H.264使用的是固定的16×16宏块。
	简单来说，CAVLC首先使用可变长度编码的方法，将出现概率低的符号用长码字表示，概率高的符号用短码字，这是因为在视频编码中，量化后的残差系数通常包含大量的“0”，就可以用极短的码字表示连续的“0”。然后，在编码当前图像块时，不会使用固定的码表，而是**观察其左侧和上方相邻块的状态**进行动态查表（例如相邻块中非零系数的个数）：
	- 如果相邻块的非零系数很多，说明当前区域纹理复杂，当前块出现非零系数的概率也较高，系统会自动切换到针对“高复杂度”设计的 VLC 码表。
	- 如果相邻块几乎全是“0”，说明当前是平滑区域，系统会切换到针对“低复杂度”设计的 VLC 码表。
	CABAC的编码方式压缩效率相比CAVLC能额外节省10%~15%，但计算复杂度显著增加。区别在于：
	- **二值化**：将非二进制的语法元素（如量化后的残差系数、运动矢量差值等）转换为由“0”和“1”组成的二进制串（bins）。
	- **上下文建模**：为二进制串中的**每一个 bit** 动态计算并更新其出现“0”或“1”的精确概率。例如，如果前几个 bit 都是“0”，模型会预测下一个 bit 是“0”的概率极高。
	- **算术编码**：区别于离散的码字替换，算术编码将整个二进制串映射到数学上的 `[0, 1)` 区间内。根据每一步计算出的概率，不断缩小区间范围。最终，只需输出该极小区间内的任意一个二进制小数，解码端就能根据相同的概率模型，唯一地反向还原出整个二进制串。以下图为例，假设信源的先验概率为P(“0”) = 0.7，P(“1”) = 0.3，且概率值不变，则比特串”0110“的编码输出为0.637。注意，每个步骤中，橙色块的左边界值表示Low，橙色块和蓝色块的宽度范围表示Range。
![算术编码示意](./images/04-arithmetic-coding.png)
图 3：0110 与 0.637 算术编码的归一化与逆归一化方法

类似地，逆归一化的方法就是，首先初始化low为0，high为1。然后，先0.637-low，由于0.637在[0,0.7)之间，则解码的第一个比特为”0“，Low仍为0，Range更新为0.7；然后(0.637-0)/0.7 = 0.91, 由于0.91在[0.7, 1)之间，则解码的第二个比特为”1“，Low更新为0+0.7×0.7=0.49，Range更新为0.7×0.3=0.21；(0.637-0.7×0.7)/0.21 = 0.7，由于0.7在[0.7, 1)之间，则解码的第三个比特为”1“，Low更新为0.49+0.21×0.7=0.637，Range更新为0.21×0.3=0.063；最后，(0.637-0.637)/0.063 = 0, 由于0在[0, 0.7)之间，则解码的第四个比特为”0“。我们就得到了0110这个编码。

4. **环路滤波**：由预测编码部分我们知道H.264是基于块进行预测量化的，因此在重建图像时，块与块的边界处由于高频细节被丢弃而出现明显的不连续。环路滤波器会检测块边界两侧像素的梯度差值，如果差值超过特定阈值且符合块效应特征，就会使用相邻像素进行插值平滑，使边界过渡自然。同时，从时间层面来看，滤波后的图像**会被存入“参考帧缓冲区”**，作为后续帧（P帧或B帧）进行运动估计和预测的参考。参考帧越干净、越接近真实画面，后续帧预测出的“残差”就越小，从而进一步降低了整体码率。

**H.265（HEVC）**：进一步降低了50%码率，以更好地支持4K及更高分辨率的视频。
![H.265 编码器结构](./images/05-hevc-encoder.png)
图 4：H.265 的编码器结构图

1.**编码树单元**：相较于固定的16×16编码块，H.265使用了一种可变的编码树形式，可引入最大可达64×64的CTU块，这个块采用四叉树 (Quadtree) 结构，将其递归划分为更小的编码单元 (CU)、预测单元 (PU) 和变换单元 (TU)。这样对于大面积平滑区域（如天空、墙壁），可以通过使用大尺寸 CTU 可大幅减少划分开销。同时，也支持更小的PU划分（4×4）。
2.**帧内预测模式**：增加到35种（包含了DC和Planar模式）
![H.265 帧内预测方向](./images/06-hevc-intra-prediction.png)
图 5：帧内预测的方向示例
3.**帧间预测**：引入了高级运动矢量预测（AMVP）和Merge模式，通过复用相邻块的时空运动信息，大幅减少运动矢量的传输开销。
4.**双级环路滤波机制**：核心设计了**去块效应滤波器(Deblocking Filter)** 和 **样本自适应偏移 (SAO, Sample Adaptive Offset)**。前者继承了H.264消除块边界的不连续的性质，后者是 H.265 新增的第二道环路滤波。它通过对重建像素进行分类（如边缘偏移或带状偏移），并加上一个预计算的偏移量，来有效减少量化引起的**振铃效应**和边缘失真。
5.**并行处理架构**：引入了 Tiles（图像分片）和 WPP（波前并行处理）技术，打破了帧内数据的强依赖，使得多核 CPU/GPU 能够真正并行处理视频编码，满足高分辨率视频的实时性要求。

**H.266（VVC）**：主要面向 4K/8K、360° 全景视频、高动态范围（HDR）等极致场景。其目标是在同等画质下，比 H.265 再降低约 **50%** 的码率。其技术复杂度呈指数级上升。
1. **更极致的块划分结构 (QTMTT)**：在 H.265 四叉树的基础上，引入了**多类型树 (Multi-Type Tree)**，支持二叉树 (Binary Tree) 和三叉树 (Ternary Tree) 划分。这打破了 H.265 只能划分出正方形块的限制，支持如 16×4 或 4×16 的矩形块。这使得编码块能完美贴合不规则物体的边缘，大幅减少跨边界的预测误差。
2. **更复杂的帧内/帧间预测**：**帧内**预测方向增加到 **67 种**，并引入了矩阵加权帧内预测 (MIP)，利用矩阵乘法更好地预测复杂纹理。 **帧间**引入了**仿射运动补偿 (Affine Motion Compensation)** 和基于光流的帧间预测 (PROF)。传统的运动补偿只能处理平移，而仿射变换可以精准处理物体的**旋转、缩放和形变**，极大提升了复杂运动场景的预测精度。
3. **更先进的变换与量化**：引入了多变换选择 (MTS) 和不可分二次变换 (NSST/LFNST)。除了传统的 DCT，还引入了 DST（离散正弦变换），网络可以根据残差信号的局部特征，自适应选择最匹配的变换核，使能量更集中。
4. **三级环路滤波体系**：在 H.265 的去块滤波和 SAO 基础上，H.266 进一步引入了**自适应环路滤波器 (ALF, Adaptive Loop Filter)**。ALF 使用自适应的 Wiener 滤波器，根据局部图像特征动态计算滤波系数，对重建图像进行最终的平滑和锐化，显著消除压缩伪影，提升主观画质。

**AOM AV1 与 ECM**：AV1 是开放媒体联盟推动的免版税视频编解码器，强调开放生态和工程可用性；ECM 则是面向 VVC 之后压缩效率探索的增强压缩模型参考软件，集成了更多传统与学习型编码工具。


我们知道，图像修复算法的本质目标是建立退化图像与原始图像之间的映射，在图像压缩任务中，实际上也是在建立量化与反量化之间的映射。如何让算法学会优先保留重要信息来尽可能地降低损失，这一目标不难想到用神经网络来解决。

神经网络技术一开始的想法仍然聚焦于直接优化传统编解码器中各个独立的编码工具，即帧内预测 [1,2]、运动估计 [3,4]、变换 [5]、量化 [6]、熵编码 [7]、环路滤波 [8–12] 以及超分辨率（见注 2）[13–15]。在后续的文献中，基于学习的超分辨率工具已从空间分辨率进一步扩展到时间分辨率和比特深度 [16,17]。

此外，最近的研究探讨了以传统编解码器的“神经包装器（neural wrappers）”形式对预处理器和后处理器进行联合优化[18–22]。据报道，这些方法实现了显著的编码增益，特别是在使用受感知启发的质量指标进行评估时。尽管这些新方法在提供优于传统编解码器的性能方面展现出了前景，但它们也伴随着高得多的计算复杂度，尤其是当基于学习的工具被集成在解码器端时。因此，性能与复杂度之间的权衡仍然是这类方法面临的一个具有挑战性的问题。

**注 2**：超分辨率是 AV1 [23] 中的一项成熟功能，但在 libaom 中它并非基于深度学习。


## 2. 神经视频压缩（NVC）范式

### 2.1 统一编解码框架

NVC与之前的工作最直接的区别在于，他将分析变换（analysis transform）、量化器、熵模型（在编码器和解码器端共存）、反量化器以及合成变换（synthesis transform）这些操作打包为了一个可学习建立的整体。

具体而言，给定一个包含 $T$ 帧的视频序列 $x_{1:T} \sim P_{data}$ 和一个预定义的编码结构$[π(1),π(2),...,π(t),...,π(T)]$（其中 $π(t)$ 表示在编码步骤$t$时要编码/解码的帧的索引），压缩流水线描述如下图：


![神经视频压缩框架](./images/07-nvc-framework.png)
图 6：神经视频压缩框架概述。神经视频编解码器（可选地）在离线状态下进行训练，以优化率-失真-（感知）性能（由基于参考的指标、无参考指标或两者的组合来定义）。对于特定的测试序列，比特流可能包含在线/迭代过拟合/微调的参数，这些参数编码了特定实例的表示，从而改善了整体的率-失真-感知权衡。

首先，我们需要把待编码帧映射到紧凑表示的潜空间域上。对于当前要编码的帧 $x_{\pi(t)}$，分析变换 $E(\cdot; \phi)$ 将 $x_{\pi(t)}$ 映射到潜在/变换系数域，并以之前重建帧的表示 $\hat{x}_{\pi(<t)}$ 为条件，即 $\tilde{x}_{\pi(t)} = f_{pred}(\hat{x}_{\pi(<t)})$，从而生成一个紧凑的潜在表示 $y_{\pi(t)}$：
$$y_{\pi(t)} = E_\phi(x_{\pi(t)} | f_{pred}(\hat{x}_{\pi(<t)})) \quad (1)$$
这里，$\phi$ 表示编码参数。$\tilde{x}_{\pi(t)}$ 代表基于先前重建帧对 $x_{\pi(t)}$ 的预测/估计，它可以以各种方式用于减少时空冗余（详见 2.2 节）。

随后，对潜在变量进行可学习的量化。潜在变量 $y_{\pi(t)}$ 被一个可学习的量化器 $Q(\cdot)$ 量化为 $\hat{y}_{\pi(t)}$：
$$\hat{y}_{\pi(t)} = Q(y_{\pi(t)}) \quad (2)$$
离散值的表示 $\hat{y}_{\pi(t)}$ 然后使用算术编码 [24] 等方法进行无损熵编码并传输。在解码端，首先从比特流中对 $\hat{y}_{\pi(t)}$ 进行熵解码并反量化：
$$\tilde{y}_{\pi(t)} = Q^{-1}(\hat{y}_{\pi(t)}) \quad (3)$$
接着，合成变换 $D(\cdot; \theta)$ 从 $\tilde{y}_{\pi(t)}$ 重建视频帧 $\hat{x}_{\pi(t)}$，同样以 $\tilde{x}_{\pi(<t)}$ 为条件：
$$\hat{x}_{\pi(t)} = D_\theta(\tilde{y}_{\pi(t)} | f_{pred}(\hat{x}_{\pi(<t)})) \quad (4)$$
其中 $\theta$ 代表可学习的合成变换参数。此类神经视频编解码器通常基于率-失真（Rate-Distortion, RD）目标 $R + \lambda D$ 进行优化，其中 $R$ 表示压缩表示的期望码长，$\lambda$ 是控制权衡的拉格朗日参数，$D = \mathbb{E}_{x \sim P_{data}}[d(x, \hat{x})]$ 通常是一个由保真度驱动或感知驱动的失真度量，用于量化重建结果与真实值（ground truth）的差异。历史上，这通常基于平方误差，即 $d(x, \hat{x}) \propto \|x - \hat{x}\|^2$，但在许多情况下也会使用感知指标如 SSIM 或 MS-SSIM。假设熵编码技术足够高效，率项 $R$ 可以表示为：
$$R = \mathbb{E}_{x \sim P_{data}, y \sim q_y}[-\log P_\psi(y)] \quad (5)$$
其中 $q_y$ 和 $P_\psi$ 分别代表量化潜在表示 $\hat{y}$ 的真实概率分布和由参数化熵模型估计的概率分布。总体而言，整个视频编码框架可以通过寻找最佳参数以最小化 RD 损失来进行优化：
$$\phi^*, \theta^*, \psi^* = \arg\min_{\phi, \theta, \psi} R + \lambda D \quad (6)$$

值得一提的是，NVC的目标存在两种，一种是针对人类观看，在特定带宽约束下重建高质量视频。另一种则聚焦于面向机器视觉的应用，**优化视频数据的表示，使其更适合计算机算法（AI模型）进行高效的分析和处理**。在这里我们只针对前者做学习与思考。

### 2.2 NVC 方法分类

现有的 NVC 框架可分为两大类：**场景无关（scene-agnostic）** 和**场景自适应（scene-adaptive）**。前者旨在构建一个通用的模型，通常通过扩展传统编解码器的运动补偿预测编码设计或利用强大的生成模型，使其能够泛化到多样的时空场景中。作为范式转变，后者采取了不同的路线：它们为每个独立的视频过拟合一个定制的、通常是轻量级的神经网络。这绕过了需要一个冗余的合成变换/解码器来泛化到不同场景的需求，同时仍能实现具有竞争力的压缩性能。值得注意的是，这两种方法并非互斥——NVC 的前沿已经开始向这两种策略的混合方向发展。表 1 总结了这些 NVC 方法的典型示例（包括模型名称、源代码和发表会议或期刊）。

**场景无关方法（Scene-Agnostic）**

| Methods      | Paper                                                                                                                                                         | Code                                                                       | Tags   | Venue      |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------ | ---------- |
| DVC [25]     | [Paper](https://arxiv.org/abs/1812.00101)                                                                                                                     | [Code](https://github.com/GuoLusjtu/DVC)                                   | R + LD | CVPR'19    |
| SSF [26]     | [Paper](https://research.google/pubs/scale-space-flow-for-end-to-end-optimized-video-compression/)                                                            | [Code](https://interdigitalinc.github.io/CompressAI/models.html)           | R + LD | CVPR'20    |
| HLVC [27]    | [Paper](https://arxiv.org/abs/2003.01966)                                                                                                                     | [Code](https://github.com/RenYang-home/HLVC)                               | R + RA | CVPR'20    |
| FVC [28]     | [Paper](https://arxiv.org/abs/2105.09600)                                                                                                                     | [Code](https://github.com/ZhihaoHu/PyTorchVideoCompression)                | R + LD | CVPR'21    |
| DCVC [29]    | [Paper](https://arxiv.org/abs/2109.15047)                                                                                                                     | [Code](https://github.com/microsoft/DCVC/tree/main/DCVC-family/DCVC)       | C + LD | NeurIPS'21 |
| VCT [30]     | [Paper](https://arxiv.org/abs/2206.07307)                                                                                                                     | [Code](https://github.com/google-research/google-research/tree/master/vct) | C + LD | NeurIPS'22 |
| CANF-VC [31] | [Paper](https://arxiv.org/abs/2207.05315)                                                                                                                     | [Code](https://github.com/NYCU-MAPL/CANF-VC)                               | R + LD | ECCV'22    |
| AlphaVC [32] | [Paper](https://arxiv.org/abs/2207.14678)                                                                                                                     | -                                                                          | H + LD | ECCV'22    |
| C2F [33]     | [Paper](https://openaccess.thecvf.com/content/CVPR2022/papers/Hu_Coarse-To-Fine_Deep_Video_Coding_With_Hyperprior-Guided_Mode_Prediction_CVPR_2022_paper.pdf) | -                                                                          | H + LD | CVPR'22    |
| MIMT [34]    | [Paper](https://openreview.net/pdf?id=j9m-mVnndbm)                                                                                                            | -                                                                          | C + LD | ICLR'23    |
| DCVC-DC [35] | [Paper](https://openaccess.thecvf.com/content/CVPR2023/papers/Li_Neural_Video_Compression_With_Diverse_Contexts_CVPR_2023_paper.pdf)                          | [Code](https://github.com/microsoft/DCVC/tree/main/DCVC-family/DCVC-DC)    | C + LD | CVPR'23    |
| DCVC-FM [36] | [Paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Li_Neural_Video_Compression_with_Feature_Modulation_CVPR_2024_paper.pdf)                        | [Code](https://github.com/microsoft/DCVC/tree/main/DCVC-family/DCVC-FM)    | C + LD | CVPR'24    |
| MaskCRT [37] | [Paper](https://arxiv.org/abs/2312.15829)                                                                                                                     | [Code](https://github.com/NYCU-MAPL/MaskCRT)                               | H + LD | T-CSVT'24  |
| DCVC-RT [38] | [Paper](https://arxiv.org/abs/2502.20762)                                                                                                                     | [Code](https://github.com/microsoft/DCVC/tree/main)                        | C + LD | CVPR'25    |
| ECVC [39]    | [Paper](https://arxiv.org/abs/2410.09706)                                                                                                                     | -                                                                          | C + LD | CVPR'25    |
| HyTIP [40]   | [Paper](https://arxiv.org/abs/2508.02072v1)                                                                                                                   | [Code](https://github.com/NYCU-MAPL/HyTIP)                                 | H + LD | ICCV'25    |

**场景自适应方法（Scene-Adaptive）**

| Methods | Paper | Code | Tags | Venue |
| --- | --- | --- | --- | --- |
| Lu et al. [41] | [Paper](https://arxiv.org/abs/2003.11282) | - | AE + LD | ECCV'20 |
| Overfit-FF [42] | [Paper](https://arxiv.org/abs/2003.11282) | - | AE + LD | ICLR'21 |
| NeRV [43] | [Paper](https://arxiv.org/abs/2110.13903) | [Code](https://github.com/haochen-rye/NeRV) | INR + RA + F | NeurIPS'21 |
| E-NeRV [44] | [Paper](https://arxiv.org/abs/2207.08132) | [Code](https://github.com/kyleleey/E-NeRV) | INR + RA + DC | ECCV'22 |
| FFNeRV [45] | [Paper](https://arxiv.org/abs/2212.12294) | [Code](https://github.com/maincold2/FFNeRV) | INR + RA + P | ACMMM'23 |
| Gomes et al. [46] | [Paper](https://openaccess.thecvf.com/content/CVPR2023/papers/Gomes_Video_Compression_With_Entropy-Constrained_Neural_Representations_CVPR_2023_paper.pdf) | - | INR + RA | CVPR'23 |
| HNeRV [47] | [Paper](https://arxiv.org/abs/2304.02633) | [Code](https://github.com/haochen-rye/HNeRV) | AE / INR + RA | CVPR'23 |
| HiNeRV [48] | [Paper](https://arxiv.org/abs/2306.09818) | [Code](https://github.com/hmkx/HiNeRV) | INR + RA + P | NeurIPS'23 |
| NIRVANA [49] | [Paper](https://arxiv.org/abs/2212.14593) | - | INR + RA + T | CVPR'23 |
| NVRC [50] | [Paper](https://arxiv.org/abs/2409.07414) | [Code](https://github.com/hmkx/NVRC) | INR + RA + P | NeurIPS'24 |
| NeRV-Boost [51] | [Paper](https://arxiv.org/abs/2402.18152v1) | [Code](https://github.com/Xinjie-Q/Boosting-NeRV) | INR + RA | CVPR'24 |
| PNVC [52] | [Paper](https://arxiv.org/abs/2409.00953) | [Code](https://github.com/ge1-gao/PNVC) | AE / INR + LD / RA + P | AAAI'25 |
| C3 [53] | [Paper](https://arxiv.org/abs/2312.02753) | [Code](https://c3-neural-compression.github.io/) | INR + RA + P | CVPR'25 |
| COOL-CHIC-V [54] | [Paper](https://arxiv.org/abs/2402.03179) | [Code](https://github.com/Orange-OpenSource/Cool-Chic) | INR + LD / RA + P | - |
| GSVC [55] | [Paper](https://openreview.net/forum?id=JbRM5QKRDd) | [Code](https://github.com/actcwlf/GSVC) | GS + LD / RA | ICLR'25 |
| GIViC [56] | [Paper](https://arxiv.org/abs/2503.19604) | [Code](https://github.com/ge1-gao/GIViC) | AE / INR + LD / RA + T | ICCV'25 |

*(表 1 说明：按时间顺序排列的关键/里程碑方法。我们根据场景无关方法将其分类为 R（残差编码）、C（条件编码）和 H（混合编码）；根据场景自适应方法将其分类为 AE（自编码器）、INR（隐式神经表示）和 GS（高斯溅射）；根据表示类型分类为 F（帧）、DC（解耦）、P（图像块）和 T（3D 图像块/管）。解码顺序可以是 LD（低延迟）或 RA（随机访问）。)*

### 2.3 场景无关方法（Scene-Agnostic Methods）
场景无关框架是 NVC 中的主导范式，旨在创建一个单一的、通用的模型，使其能够很好地泛化到任何视频内容。通过从先前解码的帧中预测当前帧并编码产生的表示残差，它们学习从多样化数据中利用时间冗余。该范式大致分为三个主要子类：
(i) **运动补偿残差编码**：模仿传统编解码器的显式预测步骤；
(ii) **条件编码**：在神经网络参数化的潜在空间中，学习帧间统计依赖关系的更广义、直接的模型；
(iii) **混合编码**：上述两者的结合。

#### 2.3.1 运动补偿残差编码（Motion-Compensated Residual Coding）
对场景无关 NVC 的早期探索通常采用组件替换策略，用可训练的神经网络替换传统视频编码流水线中的算法模块。开创性工作如 DVC [25] 和 [57] 诠释了这一方法，它们采用光流网络 [58] 进行运动估计，生成帧之间的密集运动矢量场，并根据该光流通过扭曲（warping）参考帧来执行像素域的运动补偿。随后，使用学习的自编码器（类似于 SOTA 学习图像压缩 [59–61] 中使用的）对生成的像素级残差帧进行压缩。

随后的进展沿着两个主要轨迹发展。一条研究路线专注于增强运动模型本身。这包括但不限于：(i) 在运动估计中引入不确定性感知 [26,62]——尺度空间流模型（Scale-Space Flow）[26] 通过额外的尺度场来解释不确定性和运动模糊，该模型进一步扩展为部署基于跨尺度加权预测的模型 [63]，而 [62] 采用了基于集成的解码框架；(ii) 通过利用分层 [64,65] 或多帧时间冗余 [27,66–68] 来多样化运动轮廓。另一条正交但同样重要的工作路线将该过程转移到学习的特征空间 [28,33,69,70]，生成特征级运动估计，通过形变执行特征级扭曲，并压缩特征级残差，这些残差更紧凑，因此更容易压缩。此外，HDCVC [71] 提出了一种异构可变形（HetDeform）网络来执行内容自适应的光流扭曲。最近（且更复杂的）机制通常将这些策略合并，采用从粗到细/从特征到像素的模型 [32]，将运动从特征空间细化到像素空间，并利用多样化的时空上下文以获得更高的效率 [35,39,72]。

#### 2.3.2 条件编码与生成编码（Conditional and Generative Coding）
条件编码范式与特征空间残差编码紧密耦合，因为两者都在潜在域中操作。然而，前者寻求一种更广义的公式化表达，利用可学习的神经网络自动捕获目标帧 $x_{\pi(t)}$ 与解码参考帧 $\tilde{x}_{\pi(<t)}$ 之间的条件依赖关系，而不是专注于残差编码方案中的显式相减操作。其基本假设是 $H(x_{\pi(t)} | \tilde{x}_{\pi(<t)}) \le H(x_{\pi(t)} - \tilde{x}_{\pi(<t)})$，其中 $H(\cdot)$ 表示熵度量。DCVC [29] 和 [73,74] 普及了条件编码的概念，特别是 DCVC 系列，经过多代演进进一步完善了上下文利用框架：DCVC-TCM [75], DCVC-HEM [72], DCVC-DC [35], DCVC-FM [36], DCVC-LCG [76] 和 DCVC-RT [38]。

条件编码已被进一步泛化为时空自回归变换 [77,78]，其中编码/分析变换公式 (1) 被解释为一个渐进白化过程，通过逐渐消除输入视觉信号的时空结构，将其转换为不相关的噪声；而解码/合成变换公式 (4) 则逆转此过程。该方法扩展自 [79,80]，其证明了优化 RD 目标公式 (6) 等价于优化 $\beta$-自编码器 [81] 的变分 NELBO（负证据下界目标）（相差一个常数）：
$$\mathcal{L} := \mathbb{E}_{x \sim P_{data}}[d_{KL}[q(y|x) \| p(y)]] + \lambda \mathbb{E}_{x \sim P_{data}, y \sim q(y|x)}[-\log p(x|y)] + \text{const} \quad (7)$$
其中 $d_{KL}$ 表示 Kullback-Leibler (KL) 散度，$p(x|y)$ 是似然/生成模型，$q(y|x)$ 代表变分后验，$p(y)$ 代表变分先验/熵模型。

基于上述贡献，SOTA 的依赖建模技术越来越多地被应用于 NVC。例如，分层自编码框架 [82,83] 已被应用于 [84,85]，以将多尺度潜在变量表示为一系列灵活的先验和后验，从而能够更准确地预测未来帧。相比之下，CANF-VC 编解码器 [86–88] 采用具有精确可逆变换的分层归一化流（normalizing flows）[89,90]。VCT [91]、MIMT [34] 和 [92] 采用了基于掩码建模的 Transformer [93]，这是基于循环神经网络（RNN）方法 [27,94] 的富有表现力的继任者，用于捕获长距离的时空冗余。随后的 ECVC [39] 和 GIViC [56] 将依赖建模从图像组（GoP）级别扩展到了整个序列级别，实现了时空冗余的大幅减少。

为了提升解码视频的感知真实感，特别是在超低码率下，先前的工作引入了生成先验，利用学习的生成模型（如 GAN [95] 或扩散模型 [96,97]）来引导重建，并合成超出单纯失真导向像素保真度的合理精细纹理。早期方法 [98] 在学习的视频编解码器中引入了对抗性和感知监督作为生成先验，证明了感知真实感可以超越仅靠失真优化通常能达到的水平。最近的方法如 GLC-video [99] 和 DiffVC [100] 代表了两个典型方向：在感知对齐的生成潜在空间（例如，具有时空分类超先验的 VQ-VAE 潜在变量）中执行变换编码；或者使用以解码表示和时间上下文为条件的基于扩散的细化，并结合面向效率的重用策略。基于这一趋势，GLVC [101] 进一步在预训练的潜在域中重新设计了编解码器，并引入了循环记忆以稳定时间质量；而 GNVC-VD [102] 利用原生视频扩散 Transformer 进行序列级潜在细化，以缓解极端码率约束下的闪烁问题。与此同时，GIViC [56] 为基于 INR 的视频压缩引入了像素空间从粗到细的扩散先验，在时空金字塔上进行去噪，首先恢复全局结构，然后利用恢复的粗粒度 token 和解码参考逐步细化细节。

![场景无关与场景自适应方法](./images/08-scene-adaptive-methods.png)
*(图 4 说明：场景无关与场景自适应方法的可视化。)*

#### 2.3.3 混合编码（Hybrid Coding）
已有研究指出，仅采用条件编码方案可能在某些情况下表现不如其基于残差编码的对应方法，特别是当从特征提取引起的信息丢失中恢复的代价，超过了直接像素空间相减的代价时——这通常发生在由缓慢运动连接的连续帧中 [37,103]。一种解决方案是根据时空内容，自适应地混合条件编码和残差编码，这可以通过学习掩码（learned masking）[37,74] 或显式的编码模式选择机制 [32,104,105] 来实现。

### 2.4 场景自适应方法（Scene-Adaptive Methods）
与其仅仅依赖固定的预训练模型，不如在线更新编码器和/或解码器参数以适应特定的视频内容，这已被证明有助于弥补“摊销差距（amortization gap）”[106,107]。早期工作涉及迭代更新编码器参数 [41]。GPU [108] 在编码器端模块中插入低秩适配器（low-rank adapters）以实现更高效的过拟合，并提议在基于图像块（patch-based）的 GoP 级别进行优化以减轻误差传播。相比之下，[42] 通过进一步传输量化的解码器更新来对整个模型进行过拟合，使用 spike-and-slab 先验 [109] 来模拟每个参数更新与不更新的二元决策。另一种方法 SRVC [110] 使用单独的模型流来指导超分辨率后处理器，从而提高重建质量。

然而，这些适应预训练（且在大多数情况下是庞大的）骨干网络的方法，仍然受到计算密集的编码和缓慢的解码速度的限制。最近，**隐式神经表示（Implicit Neural Representations, INRs）** 已成为一种有前景的替代方案。这些方法通常基于一个小型神经网络（例如多层感知机 MLP），其权重被优化为直接将输入坐标映射到其输出值，即在视频情况下为 $D_\theta: \mathbb{R}^3 \rightarrow \mathbb{R}^3, (x, y, t) \mapsto (R, G, B)$，从而避免了昂贵的逐像素数据表示。最初在 SIREN [111] 中探索用于信号表示后，INR 很快被调整为压缩静态图像 [112,113] 和 3D 内容 [114]。在此基础上，[115] 提出了一种模仿传统编解码器的混合框架，其中 INR 表示完整帧（I 帧）或预测残差（P 帧），并将其生成的网络权重编码到最终比特流中。

为了进一步提高视频信号表示的学习和计算效率，提出了 NeRV [43]，它基于卷积层将帧索引映射到多个尺度上的整个视频帧，这种设计有效地减少了计算量，相比于逐像素生成视频的基于 MLP 的方法更具优势。注意到无论是图像级还是帧级表示对于视频数据都不是理想的，因为它们未能捕获时空相关性，随后的研究探索了解耦的时空表示（E-NeRV [44]）、基于图像块的表示（PS-NeRV [116], FFNeRV [45], HiNeRV [48]）、基于块（chunk-wise）的表示（NIRVANA [49]）或混合表示 [47]。其他一些方法则通过以残差（D-NeRV [117], DS-NeRV [118]）、光流（FFNeRV [45], DNeRV [119]）或调制参数（HNeRV-Boost [51], HiNeRV [48]）的形式捕获帧间相关性来利用时空冗余。其中，HiNeRV 通过利用一种新颖的分层编码技术（促进跨多级时空粒度的参数共享），实现了最佳的表示效率（优于 HEVC/x265 veryslow）。

然而，许多这些 NeRV 方法是为通用视频表示任务优化的，而不是专门针对压缩。因此，它们通常采用训练后剪枝和量化技术，这导致其压缩效率低于端到端优化的基于自编码器的 NVC。为了解决这个问题，[46] 提出了一种端到端解决方案，通过熵感知惩罚来联合优化模型参数及其相关的量化参数，该方法已被后续工作 [51,120] 采用并扩展。NVRC [50] 进一步提议将量化和熵模型都纳入端到端训练机制中，使用创新的双轴条件高斯模型对量化的网络参数进行熵建模；据报道，这提供了优于 VVC VTM-20.0（随机访问）的压缩性能。

基于 INR 的视频压缩的另一个主要焦点是降低解码复杂度。[121] 提议使用分组卷积（group convolutions）来并行解码多个序列；COOL-CHIC-video [54] 扩展了 COOL-CHIC 模型 [122]，增加了一个帧间编码模块，仅使用每像素 900 次乘法就实现了与 AVC x264 medium [123] 相当的性能；据报道，C3 [53] 在 MACs/像素方面提供了与复杂度为其 1000 倍的 NVC 模型（例如 VCT [91]）相当的性能。这是通过改进量化感知优化过程和上下文建模实现的。此外，NVRC-Lite [124] 改进了解码器架构并采用了基于八叉树的熵模型，在实现 2.5 倍更快解码的同时超越了 C3。

最近，出现了将离线预训练与 INR 模型的在线过拟合相混合的趋势。PNVC [52] 首先提出利用这种策略来实现基于 INR 的视频编解码器的逐帧过拟合。这种方法允许单组可学习参数表示一组连续帧，从而大幅降低了编码延迟，同时在低延迟和随机访问模式下仍能与 VVC VTM-20.0 保持同等水平。GIViC [56] 进一步利用了线性化 Transformer 和基于扩散的骨干网络，在架构和优化层面实现了跨整个视频序列的依赖建模，从而实现了优于 NVRC 和 VVC VTM-20.0（在相同编码配置下）的编码性能。

与此同时，**高斯溅射（Gaussian Splatting, GS）** [125] 也被成功地应用于视频压缩。GS 最初是一种因其快速速度和实时渲染而受到重视的 3D 重建技术，它与 INR 的不同之处在于，它使用一组显式的 3D 高斯点来对场景进行建模。这种方法催生了新的应用，例如通过在形变场中移动和变形这些点来表示 4D 动态视频 [126]。GSVC [55] 提出了一种新颖的类似 Toast 的滑动窗口设计，利用了相当大的时间冗余，以及一个包含时空自适应调制和形变的端到端框架。它实现了与 NeRV [43] 相当的性能，但渲染速度提高了 30%。相比之下，其他研究 [127–129] 采用了基于 GaussianImage [130] 的 2D 高斯，这需要更少的参数，因此更容易压缩。最近，GFix [131] 针对基于 3DGS 的编解码器产生的感知伪影，提出了一种即插即用的单步扩散增强器和可压缩的调制 LoRA 适应，报告了比 GSVC 更大的感知 BD-rate 增益。然而，基于 GS 的 2D 自然视频压缩研究仍处于起步阶段，这些方法尚未达到 SOTA 自编码器和基于 INR 的编解码器的性能水平。

## 3. 神经视频压缩关键模块

支撑场景无关（scene-agnostic）和场景自适应（scene-adaptive）两种范式的，是一套共享的基础模块工具箱，它们构成了现代 NVC 的骨干网络。

### 3.1 熵编码（Entropy Coding）
熵编码通过根据离散随机变量（即消息）的信息内容或“意外程度”为其符号分配码字长度，从而实现无损压缩。根据香农信源编码定理 [132]，在最优前缀码（即没有任何码字是另一个码字的前缀）中，每个码字的长度大致与其概率的负对数成正比。

#### 3.1.1 哈夫曼编码（Huffman Coding）
哈夫曼编码 [133] 是最广泛使用的前缀码符号编码方法之一。该方法通过构建一棵二叉树来工作：从所有符号作为叶子节点开始，并根据其概率赋予权重。它曾被用于早期的图像和视频编码标准（如 H.262/MPEG-2 [134] 和 H.264/AVC [123]），但在更新的标准编解码器和神经视频编码方法中，已被更先进的熵编码方法（如算术编码）所取代。

#### 3.1.2 算术编码（Arithmetic Coding）
由于概率很少精确匹配 2 的幂次方，哈夫曼编码可能会效率低下，每个符号最多可能浪费一个额外的比特。算术编码 [135] 通过一次性对整个消息进行编码来解决这个问题。其核心思想是选择一个位于 $[0, 1)$ 区间内的单一实数，该区间的大小对应于该消息的概率。因此，概率越高的消息占据的区间越大，需要的定位比特数就越少。由于最终区间的长度等于条件概率的乘积，因此码长本质上为 $-\log_2 \prod P(x_n)$ 比特，最多有约 +1 比特的常数开销。在真实信源 $P$ 下的平均码长最多为 $H[P, Q] + 2$ 比特，即每个符号约 $2/n$ 比特。基于先进先出（FIFO）队列数据结构，算术编码对于长序列特别有效。由于其优势，算术编码（及其高级变体）是当前视频编码标准（如 H.266/VVC [136] 和 AOM/AV1 [137]）中占主导地位的熵编码方法；正如 3.2 节所讨论的，它也是自回归压缩器的自然选择。

#### 3.1.3 非对称数字系统（Asymmetric Numeral Systems, ANS）
非对称数字系统 (ANS) [138] 扩展了数字表示法，以高效地编码非均匀符号分布。ANS 维护一个在编码和解码过程中不断演化的单一整数“状态”。与算术编码中的 FIFO 处理不同，它以**后进先出 (LIFO)** 的方式运行，即最先恢复最近编码的符号。
该方法推广了位置数字系统：在基数为 $B$ 的表示中，编码是将状态乘以 $B$ 并加上符号索引，而解码则是应用取模和除法。对于均匀概率，二进制或十进制系统是最优的。ANS 通过将符号映射到单位区间的子区间并进行精细离散化，将其适应于任意概率；每个网格点被分配给一个符号的子区间，从而创建一个“有效”字母表，在不产生冗余表示的情况下保留目标分布。ANS 实现了与算术编码相当的压缩效率，每条消息最多只有两比特的开销，并且某些变体允许“比特回传 (bits-back)”解释 [139]，从而增强了概率建模的灵活性。

#### 3.1.4 相对熵编码（Relative Entropy Coding, REC）
与传统的熵编码方法不同，相对熵编码 (REC) 使用编码器和解码器共享的参考分布 $P$，对来自目标分布 $Q$ 的连续样本进行编码。这实现了等于 KL 散度 $D_{KL}[Q\|P]$ 的期望码长。该方法建立在共享随机性原理之上：双方生成一个来自 $P$ 的相同伪随机样本序列，编码器仅传输在规定的接受规则下将从 $Q$ 中抽取的第一个样本的索引。解码器使用相同的随机性，无需量化即可精确恢复该样本。关于 REC 的详细描述可参见文献 [140–142]。

### 3.2 熵模型（Entropy Models）
为了提高神经有损压缩的率失真性能，人们提出了许多熵模型。最早且最简单的方法是**因子化先验 (factorized prior)**，它假设潜在张量 $\hat{y}$ 中的所有元素在统计上都是独立的。因此，联合概率仅仅是每个元素边缘概率的乘积：$P(y) = \prod_i p(y_i)$。虽然计算速度快且完全可并行化，但该模型无法捕捉潜在空间中存在的显著空间相关性，导致压缩性能次优。

随后的研究致力于应用分层潜在变量建模和自回归建模，以及它们的混合，目的是增加先验密度的灵活性并实现更好的压缩比特率。**超先验 (Hyperpriors)** [143] 或分层先验是神经图像和视频压缩中最常见和基础的熵建模先验。其核心思想是引入额外的潜在变量层次（称为超潜在变量 $z$），以高效地对主潜在变量 $y$ 的分布进行建模。超先验密度 $p(z)$ 通常由因子化先验建模，基于此，$\hat{z}$ 首先被传输到解码器，并被超解码器用作**边信息 (side information)** [143]，以估计主潜在变量的条件概率分布（例如因子化高斯分布）的参数 $p(y|\hat{z})$。这已被扩展到多个层次 [84]。

受 PixelCNN [144] 等成功生成模型的启发，另一类熵模型出现了，它们使用自回归先验直接捕获局部依赖关系（空间或时间）。在这里，每个潜在元素 $\hat{y}_{i,t}$ 的概率被明确地以其先前解码的空间邻居 $\hat{y}_{t<i}$ 和（可选的）时间邻居 $\hat{y}_{<t}$ 为条件。这通常通过掩码卷积网络来实现。尽管完全自回归模型在捕获细粒度局部细节方面表现出色，但其顺序处理（一次编码一个位置）对于实时应用来说过于缓慢，单帧高清视频往往需要数百步。

为了克服这一瓶颈，提出了**半自回归 (semi-autoregressive)** 或**分组 (group-wise)** 先验，这将编码过程大幅减少到仅需几步，同时保持了强大的性能。这种策略的一个关键优势是它能够访问双向（时空）上下文，这与完全空间自回归的单向光栅扫描方法形成对比。所采用的技术包括空间划分 [145–147]、通道划分 [61,148]、两者的混合 [35,61] 以及内容自适应的掩码建模 [34,149]。

最近的设计转向了更通用的**联合自回归-分层先验 (joint autoregressive-hierarchical priors)** [150] 公式，该公式利用时空分层和自回归上下文信息进行熵估计。值得注意的是，像 NVRC [50]、PNVC [52] 和 GIViC [56] 这样的模型，利用多分辨率时空潜在网格，从先前的层次以及当前层次中已解码的区域提取上下文，从而实现最佳的“性能-复杂度”权衡。

除了优化解码模式外，用于熵建模的架构是另一个重要的研究课题。虽然基于掩码 CNN 的主干网络 [29,36] 仍占主导地位，但研究 [34,56,91,149] 也探索了 RNN 和 Transformer，以便更好地捕获长距离依赖关系。文献 [27] 率先采用 RNN 进行熵估计；VCT [91] 利用编码器-解码器 vanilla Transformer [151] 执行分组半自回归上下文建模；而 MIMT [34] 和 CGT [149] 则通过利用滑动窗口注意力机制 [152] 对其进行了扩展。GIViC [56] 则利用门控线性 Transformer 进行熵建模，其复杂度随上下文长度呈线性而非二次方增长。

### 3.3 量化（Quantization）
量化在大多数有损压缩方法中至关重要，因为它创建了一个信息瓶颈，限制了数据的精度并允许其更紧凑地存储。量化操作创建了从输入到离散集合的多对一映射，并且在几乎所有地方导数都为零；这意味着在不连续点处它是未定义的，因此梯度无法通过量化器反向传播到编码器变换。在这里，我们介绍几种类型的量化及其对应的可微替代方案。我们还涵盖了量化神经网络参数的方法。

#### 3.3.1 矢量量化（Vector Quantization, VQ）
矢量量化 (VQ) 是一种经典的信号处理技术。大小为 $N$ 的 VQ 被定义为从 $\mathbb{R}^c$（$c$ 是潜在变量的维度）到有限集合 $C=\{c_i \in \mathbb{R}^c | i=0, 1, ..., N-1\}$ 中最接近的码本向量的映射，即 $[y] := VQ(z, C) = c_j$，其中 $j := \arg\min_i \|y - c_i\|$。
VQ 是最优的，因为它将信号空间划分为任意形状的区域，这些区域适应底层概率分布，从而允许为更可能的信号值分配更高的精度（更小的区域），并实现向量空间更几何高效的打包。然而，它伴随着不可微性、码本崩溃 (codebook collapse) 和高计算成本等问题。我们介绍了旨在缓解这些问题的 VQ 变体的发展，并讨论了它们在图像/视频压缩背景下的相应设计权衡。

文献 [153] 通过基于到 $y$ 的距离线性组合码字，规避了与硬码字分配相关的不可微性问题，并提出了软量化设计：$SoftVQ(y, C) := \sum_i \phi_i c_i$，其中 $\phi = \phi(z, C) = \text{Softmax}(-\sigma[\|y-c_0\|^2, ..., \|y-c_{N-1}\|^2])$。这里 $\sigma > 0$ 表示温度超参数。通过在优化过程中逐渐将 $\sigma$ 增加到无穷大，软近似渐近地逼近最终模型中使用的硬量化。

通常期望较大的码本大小 $N$ 能提高表示精度并支持更高的比特率。然而，在实践中，单纯增加质心（码字）的数量在计算上是令人望而却步的，并且由此产生的大型码本 通常难以训练，因为每个质心被更新的概率非常低。文献 [146,154] 通过**乘积量化 (Product Quantization, PQ)** 解决了这个问题，它将 $y$ 划分为 $M$ 个子向量，每个子向量使用相同的小码本（大小为 $N_s$）进行量化，从而在保持每个子向量码本大小可控的同时，实现了 $N = N_s^M$ 种可能表示的组合泛化。文献 [155] 通过将 PQ 与**残差量化 (residual quantization)** [156] 进一步结合来解决可扩展性问题，其中仅对每层潜在残差进行切片和乘积量化。VQ-NeRV [157] 也采用了类似的策略。

几种方法解决了普通 VQ 的不稳定性和可扩展性问题。LVQAC [158] 没有执行完整的最近邻搜索，而是使用结构化晶格（如菱形晶格），将其拆分为两个简单的标量量化：一个在标准方形晶格上，另一个在平移了半个量化步长的晶格上。然后通过 $\arg\min$ 选择最接近的候选者。OLVQ [159] 提出了一种可学习的 VQ，它优化晶格基本身，结合 Babai 舍入 [160] 以实现高效、可微的编码，并结合正交正则化以实现准确的熵建模。

此外，**有限标量量化 (Finite Scalar Quantization, FSQ)** [161] 及其二进制变体 **无查找表量化 (Lookup-Free Quantization, LFQ)** [162] 提出了每维标量量化（等效于子向量维度为 1 的乘积量化），其中从 $x$ 到离散码字的映射是通过应用边界函数（例如 $\lfloor L/2 \rfloor \tanh(x)$）然后四舍五入到最近的整数来完成的，其中 $L=[L_1, ..., L_d]$ 表示每个通道的级别数。需要注意的是，其他一些技术 [163–165] 已被提出用于优化生成模型的视觉分词器 (visual tokenizers)，但这些超出了本文关注神经视频压缩的范围。

#### 3.3.2 标量量化（Scalar Quantization, SQ）
标量量化 (SQ)，有时称为均匀量化 [166,167]，将 $y$ 的每个元素四舍五入到最近的整数。虽然它是 VQ 方法的简化标量版本，但分析变换/编码器 $E_\phi$ 学习将源数据的复杂分布解缠并扭曲到一个潜在空间，在这个空间中，均匀量化网格就足够了 [166,168]。因此，可以在不牺牲性能的情况下实现 SQ 的优势，即较低的计算成本和优化稳定性。同样，SQ 也面临不可微性问题，文献 [167] 通过**直通估计器 (Straight-Through Estimator, STE)** 解决了这个问题。此外，文献 [166] 提出用加性均匀噪声来模拟舍入，即 $\lfloor y \rceil \approx y + u, u \sim U([-1/2, 1/2))$。在这里，原本仅针对整数定义的熵项与均匀噪声 $u$ 进行卷积，即 $\tilde{P} := P * U([-1/2, 1/2))$，这将其对应的单位宽度区间上的“尖峰”抹平，使得累积密度函数 (CDF) 的积分在所有整数点上与 $P$ 一致，并为离散熵提供了可微的替代方案。然而，也有报道指出，即使有级联的非线性变换，VQ [155] 仍然是有益的。

文献 [169] 提出用普遍可微的可微近似 $s_\alpha(y)$ 替换硬舍入算子 $\lfloor \cdot \rceil$，而不是用加性均匀噪声模拟量化的效果：
$$s_\alpha(y) = \lfloor y \rceil + \frac{1}{2} \frac{\tanh(\alpha \cdot (y - \lfloor y \rceil - 1/2))}{\tanh(\alpha/2)}$$
其中 $\alpha$ 控制近似的保真度，即 $\lim_{\alpha \to 0} s_\alpha(y) = y$ 且 $\lim_{\alpha \to \infty} s_\alpha(y) = \lfloor y \rceil$。当 $\alpha$ 很大时，$s_\alpha$ 的导数往往具有高方差，他们通过求期望的导数（而不是反过来）来解决这个问题。在训练过程中，通常建议逐渐“退火 (anneal)” $\alpha$ 或其他类似性质的温度参数，如 $\epsilon$-STE [170] 和基于 sigmoid 的梯度衰减 [171]，以鼓励在早期阶段进行探索，并在后期阶段减少训练-测试不匹配。文献 [106] 进一步提倡使用随机编码器，该编码器通过控制超参数 $\tau$ 逐渐退火为确定性编码器，其中后验编码变换定义如下：
$$q(y|x) := \prod_i q(y_i|x)$$
$$q(y_i|x) \propto \begin{cases} \exp\{-\psi(y_i - \lfloor y_i \rfloor)/\tau\}/C, & \text{if } \hat{y}_i = \lfloor y_i \rfloor \\ \exp\{-\psi(\lceil y_i \rceil - y_i)/\tau\}/C, & \text{if } \hat{y}_i = \lceil y_i \rceil \end{cases}$$
其中 $C$ 是归一化常数，$\psi = \tanh^{-1}$。C3 [53] 采用了类似的退火策略，但用 Kumaraswamy 分布 [172] 的样本替换了标准的均匀噪声。尽管在灵活性上类似于 Beta 分布（能够表示均匀、过度离散和欠离散分布），但 Kumaraswamy 方法提供了更高的采样效率。

#### 3.3.3 网络量化（Network Quantization）
网络量化技术 [173] 也被采用以：(i) 解决**跨平台复现性问题 (cross-platform reproducibility issue)**，即跨平台浮点运算的差异通常会导致熵模型中的概率分布不匹配，这可能导致解码器在读取来自编码器的压缩比特流时失败；(ii) 提高压缩率（在过拟合编解码器的情况下）和推理效率。文献 [174] 首先识别了跨平台复现性问题，并提议对基于神经网络的熵模型执行整数算术。文献 [175] 提出了一种使用定点权重和激活的端到端图像压缩方法。在探索了各种量化方案后，他们基于编码增益分析确定了通道级非线性方法为最优。一种完全不同的策略通过使用基于码本的矢量量化来避免这些算术挑战。该方法仅传输码本索引，从而避免了使用特别容易发生灾难性误差累积的自回归熵模型。文献 [176] 通过对权重应用后训练量化 (PTQ)（对称每通道量化）和对激活应用非对称每张量量化，使网络算术整数化。MobileCodec [177] 和 MobileNVC [178] 采用相同的方案将其编解码器量化为 8 位且无性能损失。较新的 DCVC-FM [36] 和 DCVC-RT [38] 则将其解码器量化为 16 位。

### 3.4 码率分配与自适应（Rate Allocation and Adaptation）
对于实际的视频通信使用，视频编解码器必须能够适应给定的目标比特率（带宽），同时实现最佳的重建性能。虽然大多数现有的 NVC 模型每个训练好的权重副本仅支持单一码率，但将整个视频应用平均比特率可能会导致质量不一致，即为复杂场景分配不足的比特，而在简单场景上浪费比特。此外，这种固定码率方法难以适应带宽变化，并且需要加载多个模型来进行补偿，从而增加了内存使用和延迟。这个问题可以通过如下讨论的码率控制算法来解决。

#### 3.4.1 码率分配（Rate Allocation）
码率分配是分配目标比特率预算的过程，形式化为在从帧块到像素的粒度范围内，可处理地搜索最优的 $\lambda$。在传统视频编解码器中，这通常使用率质量依赖性的经验模型 [179] 来解决。NVC 码率分配的先驱工作 [57,180] 建立在 $\lambda$ 域自适应框架 [179] 之上，并提出了一种基于帧间依赖性的质量依赖模型。沿着这个方向，开发了更复杂的率质量模型，这些模型明确考虑了内容复杂性，使用原生复杂性描述符（如感兴趣区域 (ROI) [181] 和运动方差）来实现更准确和更有意义的比特分配 [182]。这已被扩展到学习一个神经网络，该网络处理深度时空特征以进行码率分配和实现 [183]。码率分配可以被公式化为一个受约束的顺序决策问题，例如在文献 [184] 中，该问题使用具有自我竞争的 MuZero [185] 码率控制器来解决。文献 [186] 中最近的一次尝试利用基于强化学习 (RL) 的智能体在宏块级别确定 QP，以优化“比特预算-下游任务-性能”的权衡。或者，文献 [187] 证明了具有 GoP 级别似然的半摊销变分推断 (SAVI) 正好对应于 NVC 中的最优逐像素比特分配，并且这可以扩展到具有基于优化的比特分配实用近似的多级潜在框架。该公式与通过随机优化路线进行的序列级别或 GoP 级别比特率分配密切相关，如 2.3 节所述。

#### 3.4.2 码率控制（Rate Control）
实现码率控制（即在一个预训练模型中实现可变码率）的一个直接解决方案是**潜特征调制 (latent feature modulation)** [72]，它基于学习一组固定的时空量化（和反量化）步长，并在离散步长之间平滑插值，以启用更宽的比特率点。DCVC-DC [36] 通过将量化步长公式化为随量化参数 (QP) 的线性增加而呈指数增加来改进这一点，而文献 [183] 提议通过可学习的率实现网络来学习这种非线性映射。码率分配/自适应设计进一步扩展到联合的“率-失真-复杂度”权衡。例如，AlphaVC [32] 提议掩码掉高置信度的潜在元素，不对其进行熵编码。另一系列工作 [188–190] 利用了**可瘦身神经网络 (slimmable neural networks)** [191,192]，这些网络动态地（且结构化地）剪枝潜在通道，以联合降低比特率和解码器推理复杂度。

### 3.5 复杂度降低（Complexity Reduction）
除了码率自适应和跨平台复现性的挑战之外，现有 NVC 模型的另一个关键实际限制是其解码速度慢。虽然前面的章节已经讨论了诸如基于过拟合的加速（2.4 节）、半/非自回归熵模型（3.2 节）和可瘦身解码器（3.4 节）等策略，但在这里我们进一步介绍一些补充的轻量级技术，这些技术可被采用以进一步降低解码器端的复杂度并提高运行时效率。

**结构化剪枝 (Structured pruning)** [193] 剪枝权重的规则区域，如神经元、通道或注意力头，是一种常用的、与模型无关的神经网络推理加速技术。它通过多阶段知识蒸馏策略 [171] 减少了预训练 NVC 的宽度，同时保持了压缩性能。这种蒸馏方案也被 PNVC [52] 采用，以逐步将具有二次复杂度的自注意力层蒸馏到归一化层中。

一些由效率驱动的神经视频编解码器 [38,52,56,85] 也提议使用**块化 (patchification)** 并省略显式的基于扭曲的运动补偿，从而降低 NVC 模型的操作成本。在这些方法中，DCVC-RT [38] 对典型 NVC 模型的计算-操作复杂度进行了详细分析，在此基础上，它显著提高了算法效率，并在单个商用 GPU 上提供了实时解码处理能力。


---

## 4. 小结

本文我们简单介绍了神经视频编解码的底层框架与原理，这里我们再总结一下一些必要的知识点：

1.传统的视频编解码优化聚焦于对每个模块组件进行单独的算法层面的优化，例如帧内/帧间预测的方法，可变编码块，变换与量化或环路滤波器的改进。

2.神经视频压缩的方法聚焦于如何把视频信号压缩为隐式神经表示，

---

## 5. 参考文献

1. I. Schiopu, H. Huang, and A. Munteanu, “Cnn-based intra-prediction for lossless hevc,” IEEE Transactions on Circuits and Systems for Video Technology, vol. 30, no. 7, pp. 1816–1828, 2019.
2. P. Merkle, M. Winken, J. Pfaff, H. Schwarz, D. Marpe, and T. Wiegand, “Intra-inter prediction for versatile video coding using a residual convolutional neural network,” in 2022 IEEE International Conference on Image Processing (ICIP). IEEE, 2022, pp. 1711–1715.
3. J. Liu, S. Xia, W. Yang, M. Li, and D. Liu, “One-for-all: Grouped variation network-based fractional interpolation in video coding,” IEEE Transactions on Image Processing, vol. 28, no. 5, pp. 2140–2151, 2018.
4. L. Zhao, S. Wang, X. Zhang, S. Wang, S. Ma, and W. Gao, “Enhanced motion-compensated video coding with deep virtual reference frame generation,” IEEE Transactions on Image Processing, vol. 28, no. 10, pp. 4832–4844, 2019.
5. D. Liu, H. Ma, Z. Xiong, and F. Wu, “Cnn-based dct-like transform for image compression,” in International Conference on Multimedia Modeling. Springer, 2018, pp. 61–72.
6. M. M. Alam, T. D. Nguyen, M. T. Hagan, and D. M. Chandler, “A perceptual quantization strategy for hevc based on a convolutional neural network trained on natural images,” in Applications of Digital Image Processing XXXVIII, vol. 9599. International Society for Optics and Photonics, 2015, p. 959918.
7. R. Song, D. Liu, H. Li, and F. Wu, “Neural network-based arithmetic coding of intra prediction modes in hevc,” in 2017 IEEE Visual Communications and Image Processing (VCIP). IEEE, 2017, pp. 1–4.
8. F. Zhang, C. Feng, and D. R. Bull, “Enhancing vvc through cnn-based post-processing,” in 2020 IEEE International Conference on Multimedia and Expo (ICME). IEEE, 2020, pp. 1–6.
9. Y. Xue and J. Su, “Attention based image compression post-processing convlutional neural network.” in CVPR Workshops, 2019, p. 0.
10. Y. Zhao, K. Lin, S. Wang, and S. Ma, “Joint luma and chroma multi-scale cnn in-loop filter for versatile video coding,” in 2022 IEEE International Symposium on Circuits and Systems (ISCAS). IEEE, 2022, pp. 3205–3209.
11. K. Lin, C. Jia, X. Zhang, S. Wang, S. Ma, and W. Gao, “Nr-cnn: Nested-residual guided cnn in-loop filtering for video coding,” ACM Transactions on Multimedia Computing, Communications, and Applications (TOMM), vol. 18, no. 4, pp. 1–22, 2022.
12. Y. Li, L. Zhang, and K. Zhang, “idam: Iteratively trained deep in-loop filter with adaptive model selection,” ACM Transactions on Multimedia Computing, Communications and Applications, vol. 19, no. 1s, pp. 1–22, 2023.
13. M. Afonso, F. Zhang, and D. R. Bull, “Video compression based on spatio-temporal resolution adaptation,” IEEE Transactions on Circuits and Systems for Video Technology, vol. 29, no. 1, pp. 275–280, 2018.
14. Y. Jiang, J. Nawała, C. Feng, F. Zhang, X. Zhu, J. Sole, and D. Bull, “Rtsr: A real-time super-resolution model for av1 compressed content,” arXiv preprint arXiv:2411.13362, 2024.
15. Y. Jiang, S. Teng, Q. Zhu, C. Feng, C. Zeng, F. Zhang, S. Zhu, B. Zeng, and D. Bull, “Compressed video super-resolution based on hierarchical encoding,” arXiv preprint arXiv:2506.14381, 2025.
16. F. Zhang, M. Afonso, and D. R. Bull, “ViSTRA2: Video coding using spatial resolution and effective bit depth adaptation,” Signal Processing: Image Communication, vol. 97, p. 116355, 2021.
17. C. Feng, Z. Qi, D. Danier, F. Zhang, X. Xu, S. Liu, and D. Bull, “Enhancing hdr video compression through cnn-based effective bit depth adaptation,” in IEEE International Symposium on Circuits and Systems (ISCAS), 2025.
18. A. Chadha and Y. Andreopoulos, “Deep perceptual preprocessing for video coding,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2021, pp. 14852–14861.
19. O. G. Guleryuz, P. A. Chou, H. Hoppe, D. Tang, R. Du, P. Davidson, and S. Fanello, “Sandwiched image compression: wrapping neural networks around a standard codec,” in 2021 IEEE International Conference on Image Processing (ICIP). IEEE, 2021, pp. 3757–3761.
20. ——, “Sandwiched image compression: Increasing the resolution and dynamic range of standard codecs,” in 2022 Picture Coding Symposium (PCS). IEEE, 2022, pp. 175–179.
21. Y. Hu, C. Zhang, O. G. Guleryuz, D. Mukherjee, and Y. Wang, “Standard compliant video coding using low complexity, switchable neural wrappers,” in 2024 IEEE International Conference on Image Processing (ICIP). IEEE, 2024, pp. 1922–1928.
22. M. U. K. Khan, A. Chadha, M. A. Anam, and Y. Andreopoulos, “Perceptual video compression with neural wrapping,” in Proceedings of the Computer Vision and Pattern Recognition Conference, 2025, pp. 17743–17754.
23. J. Han, B. Li, D. Mukherjee, C.-H. Chiang, A. Grange, C. Chen, H. Su, S. Parker, S. Deng, U. Joshi et al., “A technical overview of AV1,” Proceedings of the IEEE, vol. 109, no. 9, pp. 1435–1462, 2021.
24. A. Said, “Introduction to arithmetic coding–theory and practice,” arXiv preprint arXiv:2302.00819, 2023.
25. G. Lu, W. Ouyang, D. Xu, X. Zhang, C. Cai, and Z. Gao, “DVC: An end-to-end deep video compression framework,” in Proceedings of the IEEE/CVF conference on computer vision and pattern recognition, 2019, pp. 11006–11015.
26. E. Agustsson, D. Minnen, N. Johnston, J. Balle, S. J. Hwang, and G. Toderici, “Scale-space flow for end-to-end optimized video compression,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2020, pp. 8503–8512.
27. R. Yang, F. Mentzer, L. V. Gool, and R. Timofte, “Learning for video compression with hierarchical quality and recurrent enhancement,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2020, pp. 6628–6637.
28. Z. Hu, G. Lu, and D. Xu, “Fvc: A new framework towards deep video compression in feature space,” in Proceedings of the IEEE/CVF conference on computer vision and pattern recognition, 2021, pp. 1502–1511.
29. J. Li, B. Li, and Y. Lu, “Deep contextual video compression,” Advances in Neural Information Processing Systems, vol. 34, 2021.
30. F. Mentzer, G. D. Toderici, D. Minnen, S. Caelles, S. J. Hwang, M. Lucic, and E. Agustsson, “Vct: A video compression transformer,” in Advances in Neural Information Processing Systems, S. Koyejo, S. Mohamed, A. Agarwal, D. Belgrave, K. Cho, and A. Oh, Eds., vol. 35. Curran Associates, Inc., 2022, pp. 13091–13103.
31. Y.-H. Ho, C.-P. Chang, P.-Y. Chen, A. Gnutti, and W.-H. Peng, “Canf-vc: Conditional augmented normalizing flows for video compression,” European Conference on Computer Vision, 2022.
32. Y. Shi, Y. Ge, J. Wang, and J. Mao, “Alphavc: High-performance and efficient learned video compression,” in European Conference on Computer Vision. Springer, 2022, pp. 616–631.
33. Z. Hu, G. Lu, J. Guo, S. Liu, W. Jiang, and D. Xu, “Coarse-to-fine deep video coding with hyperprior-guided mode prediction,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022, pp. 5921–5930.
34. J. Xiang, K. Tian, and J. Zhang, “MIMT: Masked image modeling transformer for video compression,” in The Eleventh International Conference on Learning Representations, 2023.
35. ——, “Neural video compression with diverse contexts,” in IEEE/CVF Conference on Computer Vision and Pattern Recognition, CVPR 2023, Vancouver, Canada, June 18-22, 2023, 2023.
36. J. Li, B. Li, and Y. Lu, “Neural video compression with feature modulation,” in IEEE/CVF Conference on Computer Vision and Pattern Recognition, CVPR 2024, Seattle, WA, USA, June 17-21, 2024, 2024.
37. Y.-H. Chen, H.-S. Xie, C.-W. Chen, Z.-L. Gao, M. Benjak, W.-H. Peng, and J. Ostermann, “MaskCRT: Masked conditional residual transformer for learned video compression,” IEEE Transactions on Circuits and Systems for Video Technology, 2024.
38. Z. Jia, B. Li, J. Li, W. Xie, L. Qi, H. Li, and Y. Lu, “Towards practical real-time neural video compression,” in IEEE/CVF Conference on Computer Vision and Pattern Recognition, CVPR 2025, Nashville, TN, USA, June 11-25, 2024, 2025.
39. W. Jiang, J. Li, K. Zhang, and L. Zhang, “Ecvc: Exploiting non-local correlations in multiple frames for contextual video compression,” in Proceedings of the Computer Vision and Pattern Recognition Conference, 2025, pp. 7331–7341.
40. Y.-H. Chen, Y.-C. Yao, K.-W. Ho, C.-H. Wu, H.-T. Phung, M. Benjak, J. Ostermann, and W.-H. Peng, “HyTIP: Hybrid temporal information propagation for masked conditional residual video coding,” arXiv preprint arXiv:2508.02072, 2025.
41. G. Lu, C. Cai, X. Zhang, L. Chen, W. Ouyang, D. Xu, and Z. Gao, “Content adaptive and error propagation aware deep video compression,” in Computer Vision–ECCV 2020: 16th European Conference, Glasgow, UK, August 23–28, 2020, Proceedings, Part II 16. Springer, 2020, pp. 456–472.
42. T. van Rozendaal, I. A. Huijben, and T. Cohen, “Overfitting for Fun and Profit: Instance-Adaptive Data Compression,” in International Conference on Learning Representations, 2021.
43. H. Chen, B. He, H. Wang, Y. Ren, S. N. Lim, and A. Shrivastava, “Nerv: Neural representations for videos,” Advances in Neural Information Processing Systems, vol. 34, pp. 21557–21568, 2021.
44. Z. Li, M. Wang, H. Pi, K. Xu, J. Mei, and Y. Liu, “E-NeRV: Expedite neural video representation with disentangled spatial-temporal context,” in European Conference on Computer Vision. Springer, 2022, pp. 267–284.
45. J. C. Lee, D. Rho, J. H. Ko, and E. Park, “FFNeRV: Flow-guided frame-wise neural representations for videos,” in Proceedings of the 31st ACM International Conference on Multimedia, 2023, pp. 7859–7870.
46. C. Gomes, R. Azevedo, and C. Schroers, “Video compression with entropy-constrained neural representations,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023, pp. 18497–18506.
47. H. Chen, M. Gwilliam, S.-N. Lim, and A. Shrivastava, “Hnerv: A hybrid neural representation for videos,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023, pp. 10270–10279.
48. H. M. Kwan, G. Gao, F. Zhang, A. Gower, and D. Bull, “Hinerv: Video compression with hierarchical encoding-based neural representation,” Advances in Neural Information Processing Systems, vol. 36, 2023.
49. S. R. Maiya, S. Girish, M. Ehrlich, H. Wang, K. S. Lee, P. Poirson, P. Wu, C. Wang, and A. Shrivastava, “NIRVANA: Neural implicit representations of videos with adaptive networks and autoregressive patch-wise modeling,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023, pp. 14378–14387.
50. H. M. Kwan, G. Gao, F. Zhang, A. Gower, and D. Bull, “NVRC: Neural video representation compression,” in Advances in Neural Information Processing Systems (NeurIPS), vol. 37. Curran Associates, Inc., 2024, pp. 132440–132462.
51. X. Zhang, R. Yang, D. He, X. Ge, T. Xu, Y. Wang, H. Qin, and J. Zhang, “Boosting neural representations for videos with a conditional decoder,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2024, pp. 2556–2566.
52. G. Gao, H. M. Kwan, F. Zhang, and D. Bull, “Pnvc: Towards practical inr-based video compression,” arXiv preprint arXiv:2409.00953, 2024.
53. H. Kim, M. Bauer, L. Theis, J. R. Schwarz, and E. Dupont, “C3: High-performance and low-complexity neural compression from a single image or video,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2024, pp. 9347–9358.
54. T. Leguay, T. Ladune, P. Philippe, and O. Déforges, “COOL-CHIC Video: Learned video coding with 800 parameters,” in 2024 Data Compression Conference (DCC). IEEE, 2024, pp. 23–32.
55. X. Liu, B. Chen, Z. Liu, Y. Wang, and S.-T. Xia, “An Exploration with Entropy Constrained 3D Gaussians for 2D Video Compression,” in The Thirteenth International Conference on Learning Representations, 2025.
56. G. Gao, S. Teng, T. Peng, F. Zhang, and D. Bull, “Givic: Generative implicit video compression,” arXiv preprint arXiv:2503.19604, 2025.
57. O. Rippel, S. Nair, C. Lew, S. Branson, A. G. Anderson, and L. Bourdev, “Learned video compression,” in Proceedings of the IEEE/CVF International Conference on Computer Vision, 2019, pp. 3454–3463.
58. Z. Teed and J. Deng, “Raft: Recurrent all-pairs field transforms for optical flow,” in Computer Vision–ECCV 2020: 16th European Conference, Glasgow, UK, August 23–28, 2020, Proceedings, Part II 16. Springer, 2020, pp. 402–419.
59. Z. Cheng, H. Sun, M. Takeuchi, and J. Katto, “Learned image compression with discretized gaussian mixture likelihoods and attention modules,” in Proceedings of the IEEE/CVF conference on computer vision and pattern recognition, 2020, pp. 7939–7948.
60. G. Gao, P. You, R. Pan, S. Han, Y. Zhang, Y. Dai, and H. Lee, “Neural image compression via attentional multi-scale back projection and frequency decomposition,” in Proceedings of the IEEE/CVF International Conference on Computer Vision, 2021, pp. 14677–14686.
61. D. He, Z. Yang, W. Peng, R. Ma, H. Qin, and Y. Wang, “ELIC: Efficient learned image compression with unevenly grouped space-channel contextual adaptive coding,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022, pp. 5718–5727.
62. W. Ma, J. Li, B. Li, and Y. Lu, “Uncertainty-aware deep video compression with ensembles,” IEEE Transactions on Multimedia, 2024.
63. Z. Guo, R. Feng, Z. Zhang, X. Jin, and Z. Chen, “Learning cross-scale weighted prediction for efficient neural video compression,” IEEE Transactions on Image Processing, vol. 32, pp. 3567–3579, 2023.
64. H. Liu, H. Shen, L. Huang, M. Lu, T. Chen, and Z. Ma, “Learned video compression via joint spatial-temporal correlation exploration,” in Proceedings of the AAAI Conference on Artificial Intelligence, vol. 34, no. 07, 2020, pp. 11580–11587.
65. R. Pourreza, H. Le, A. Said, G. Sautiere, and A. Wiggers, “Boosting neural video codecs by exploiting hierarchical redundancy,” in Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision, 2023, pp. 5355–5364.
66. M. A. Yılmaz and A. M. Tekalp, “End-to-end rate-distortion optimized learned hierarchical bi-directional video compression,” IEEE Transactions on Image Processing, vol. 31, pp. 974–983, 2021.
67. J. Lin, D. Liu, H. Li, and F. Wu, “M-lvc: Multiple frames prediction for learned video compression,” in Proceedings of the IEEE/CVF conference on computer vision and pattern recognition, 2020, pp. 3546–3554.
68. L. Qi, J. Li, B. Li, H. Li, and Y. Lu, “Motion information propagation for neural video compression,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023, pp. 6111–6120.
69. R. Feng, Y. Wu, Z. Guo, Z. Zhang, and Z. Chen, “Learned video compression with feature-level residuals,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops, 2020, pp. 120–121.
70. B. Liu, Y. Chen, S. Liu, and H.-S. Kim, “Deep learning in latent space for video prediction and compression,” in Proceedings of the IEEE/CVF conference on computer vision and pattern recognition, 2021, pp. 701–710.
71. H. Wang, Z. Chen, and C. W. Chen, “Learned video compression via heterogeneous deformable compensation network,” IEEE Transactions on Multimedia, 2023.
72. J. Li, B. Li, and Y. Lu, “Hybrid spatial-temporal entropy modelling for neural video compression,” in Proceedings of the 30th ACM International Conference on Multimedia, 2022, pp. 1503–1511.
73. T. Ladune, P. Philippe, W. Hamidouche, L. Zhang, and O. Déforges, “Optical flow and mode selection for learning-based video coding,” in 2020 IEEE 22nd International Workshop on Multimedia Signal Processing (MMSP). IEEE, 2020, pp. 1–6.
74. ——, “Conditional coding for flexible learned video compression,” in Neural Compression: From Information Theory to Applications – Workshop @ ICLR 2021, 2021.
75. X. Sheng, J. Li, B. Li, L. Li, D. Liu, and Y. Lu, “Temporal context mining for learned video compression,” IEEE Transactions on Multimedia, vol. 25, pp. 7311–7322, 2022.
76. L. Qi, Z. Jia, J. Li, B. Li, H. Li, and Y. Lu, “Long-term temporal context gathering for neural video compression,” in European Conference on Computer Vision. Springer, 2024, pp. 305–322.
77. R. Yang, Y. Yang, J. Marino, Y. Yang, and S. Mandt, “Deep generative video compression with temporal autoregressive transforms,” in Proc. ICML Workshop Invertible Neural Netw. Normalizing Flows, Explicit Likelihood Models, 2020.
78. R. Yang, Y. Yang, J. Marino, and S. Mandt, “Insights from generative modeling for neural video compression,” IEEE Transactions on Pattern Analysis and Machine Intelligence, vol. 45, no. 8, pp. 9908–9921, 2023.
79. A. Habibian, T. v. Rozendaal, J. M. Tomczak, and T. S. Cohen, “Video compression with rate-distortion autoencoders,” in Proceedings of the IEEE/CVF international conference on computer vision, 2019, pp. 7033–7042.
80. J. Han, S. Lombardo, C. Schroers, and S. Mandt, “Deep generative video compression,” in Proceedings of the 33rd International Conference on Neural Information Processing Systems, 2019, pp. 9287–9298.
81. I. Higgins, L. Matthey, A. Pal, C. Burgess, X. Glorot, M. Botvinick, S. Mohamed, and A. Lerchner, “beta-vae: Learning basic visual concepts with a constrained variational framework,” in International conference on learning representations, 2017.
82. R. Child, “Very deep vaes generalize autoregressive models and can outperform them on images,” arXiv preprint arXiv:2011.10650, 2020.
83. A. Vahdat and J. Kautz, “Nvae: A deep hierarchical variational autoencoder,” Advances in neural information processing systems, vol. 33, pp. 19667–19679, 2020.
84. M. Lu, Z. Duan, F. Zhu, and Z. Ma, “Deep hierarchical video compression,” in Proceedings of the AAAI Conference on Artificial Intelligence, vol. 38, no. 8, 2024, pp. 8859–8867.
85. M. Lu, Z. Duan, W. Cong, D. Ding, F. Zhu, and Z. Ma, “High-efficiency neural video compression via hierarchical predictive learning,” arXiv preprint arXiv:2410.02598, 2024.
86. Y.-H. Ho, C.-P. Chang, P.-Y. Chen, A. Gnutti, and W.-H. Peng, “CANF-VC: Conditional augmented normalizing flows for video compression,” in European Conference on Computer Vision. Springer, 2022, pp. 207–223.
87. P.-Y. Chen and W.-H. Peng, “CANF-VC++: Enhancing conditional augmented normalizing flows for video compression with advanced techniques,” arXiv preprint arXiv:2309.05382, 2023.
88. M.-J. Chen, Y.-H. Chen, and W.-H. Peng, “B-CANF: Adaptive b-frame coding with conditional augmented normalizing flows,” IEEE Transactions on Circuits and Systems for Video Technology, vol. 34, no. 4, pp. 2908–2921, 2023.
89. G. Papamakarios, E. Nalisnick, D. J. Rezende, S. Mohamed, and B. Lakshminarayanan, “Normalizing flows for probabilistic modeling and inference,” Journal of Machine Learning Research, vol. 22, no. 57, pp. 1–64, 2021.
90. I. Kobyzev, S. J. Prince, and M. A. Brubaker, “Normalizing flows: An introduction and review of current methods,” IEEE transactions on pattern analysis and machine intelligence, vol. 43, no. 11, pp. 3964–3979, 2020.
91. F. Mentzer, G. Toderici, D. Minnen, S.-J. Hwang, S. Caelles, M. Lucic, and E. Agustsson, “Vct: A video compression transformer,” arXiv preprint arXiv:2206.07307, 2022.
92. Z. Chen, L. Relic, R. Azevedo, Y. Zhang, M. Gross, D. Xu, L. Zhou, and C. Schroers, “Neural video compression with spatio-temporal cross-covariance transformers,” in Proceedings of the 31st ACM International Conference on Multimedia, 2023, pp. 8543–8551.
93. H. Chang, H. Zhang, L. Jiang, C. Liu, and W. T. Freeman, “Maskgit: Masked generative image transformer,” in Proceedings of the IEEE/CVF conference on computer vision and pattern recognition, 2022, pp. 11315–11325.
94. R. Yang, F. Mentzer, L. Van Gool, and R. Timofte, “Learning for video compression with recurrent autoencoder and recurrent probability model,” IEEE Journal of Selected Topics in Signal Processing, vol. 15, no. 2, pp. 388–401, 2021.
95. I. J. Goodfellow, J. Pouget-Abadie, M. Mirza, B. Xu, D. Warde-Farley, S. Ozair, A. Courville, and Y. Bengio, “Generative adversarial nets,” Advances in Neural Information Processing Systems, vol. 27, 2014.
96. J. Song, C. Meng, and S. Ermon, “Denoising diffusion implicit models,” arXiv:2010.02502, October 2020. [Online]. Available: <https://arxiv.org/abs/2010.02502>
97. J. Ho, A. Jain, and P. Abbeel, “Denoising diffusion probabilistic models,” Advances in neural information processing systems, vol. 33, pp. 6840–6851, 2020.
98. F. Mentzer, E. Agustsson, J. Ballé, D. Minnen, N. Johnston, and G. Toderici, “Neural video compression using gans for detail synthesis and propagation,” in European Conference on Computer Vision. Springer, 2022, pp. 562–578.
99. L. Qi, Z. Jia, J. Li, B. Li, H. Li, and Y. Lu, “Generative latent coding for ultra-low bitrate image and video compression,” IEEE Transactions on Circuits and Systems for Video Technology, 2025.
100. W. Ma and Z. Chen, “Diffusion-based perceptual neural video compression with temporal diffusion information reuse,” ACM Transactions on Multimedia Computing, Communications and Applications, vol. 21, no. 12, pp. 1–22, 2025.
101. Z. Guo, Z. Jia, J. Li, X. Zhang, B. Li, and Y. Lu, “Generative latent video compression,” arXiv preprint arXiv:2510.09987, 2025.
102. Q. Mao, H. Cheng, T. Yang, L. Jin, and S. Ma, “Generative neural video compression via video diffusion prior,” arXiv preprint arXiv:2512.05016, 2025.
103. F. Brand, J. Seiler, and A. Kaup, “Conditional residual coding: A remedy for bottleneck problems in conditional inter frame coding,” IEEE Transactions on Circuits and Systems for Video Technology, vol. 34, no. 7, pp. 6445–6459, 2024.
104. Z. Hu, Z. Chen, D. Xu, G. Lu, W. Ouyang, and S. Gu, “Improving deep video compression by resolutionadaptive flow coding,” in European Conference on Computer Vision. Springer, 2020, pp. 193–209.
105. B. Liu, Y. Chen, R. C. Machineni, S. Liu, and H.-S. Kim, “MMVC: Learned multi-mode video compression with block-based prediction mode selection and density-adaptive entropy coding,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023, pp. 18487–18496.
106. Y. Yang, R. Bamler, and S. Mandt, “Improving inference for neural image compression,” Advances in Neural Information Processing Systems, vol. 33, pp. 573–584, 2020.
107. J. Djelouah and C. Schroers, “Content adaptive optimization for neural image compression,” in Proc. IEEE Comput. Soc. Conf. Comput. Vis. Pattern Recognit, vol. 2, 2019, pp. 1–5.
108. Z. Chen, L. Zhou, Z. Hu, and D. Xu, “Group-aware parameter-efficient updating for content-adaptive neural video compression,” in Proceedings of the 32nd ACM International Conference on Multimedia, 2024, pp. 11022–11031.
109. V. Rocˇková and E. I. George, “The spike-and-slab lasso,” Journal of the American Statistical Association, vol. 113, no. 521, pp. 431–444, 2018.
110. M. Khani, V. Sivaraman, and M. Alizadeh, “Efficient video compression via content-adaptive superresolution,” in Proceedings of the IEEE/CVF International Conference on Computer Vision, 2021, pp. 4521–4530.
111. V. Sitzmann, J. Martel, A. Bergman, D. Lindell, and G. Wetzstein, “Implicit neural representations with periodic activation functions,” Advances in neural information processing systems, vol. 33, pp. 7462–7473, 2020.
112. E. Dupont, A. Golinski, M. Alizadeh, Y. W. Teh, and A. Doucet, “COIN: COmpression with implicit neural representations,” in Neural Compression: From Information Theory to Applications – Workshop @ ICLR 2021, 2021.
113. E. Dupont, H. Loya, M. Alizadeh, A. Golinski, Y. W. Teh, and A. Doucet, “COIN++: Neural compression across modalities,” Transactions on Machine Learning Research, 2022.
114. B. Mildenhall, P. P. Srinivasan, M. Tancik, J. T. Barron, R. Ramamoorthi, and R. Ng, “NeRF: Representing scenes as neural radiance fields for view synthesis,” Communications of the ACM, vol. 65, no. 1, pp. 99–106, 2021.
115. Y. Zhang, T. Van Rozendaal, J. Brehmer, M. Nagel, and T. Cohen, “Implicit neural video compression,” arXiv preprint arXiv:2112.11312, 2021.
116. Y. Bai, C. Dong, C. Wang, and C. Yuan, “PS-NeRV: Patch-wise stylized neural representations for videos,” in 2023 IEEE International Conference on Image Processing (ICIP). IEEE, 2023, pp. 41–45.
117. Q. Zhao, M. S. Asif, and Z. Ma, “DNeRV: Modeling inherent dynamics via difference neural representation for videos,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023, pp. 2031–2040.
118. H. Yan, Z. Ke, X. Zhou, T. Qiu, X. Shi, and D. Jiang, “DS-NeRV: Implicit neural video representation with decomposed static and dynamic codes,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2024, pp. 23019–23029.
119. B. He, X. Yang, H. Wang, Z. Wu, H. Chen, S. Huang, Y. Ren, S.-N. Lim, and A. Shrivastava, “Towards scalable neural representation for diverse videos,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023, pp. 6132–6142.
120. H. M. Kwan, F. Zhang, A. Gower, and D. Bull, “Immersive video compression using implicit neural representations,” in 2024 Picture Coding Symposium (PCS), 2024, pp. 1–5.
121. H. Chen, S. Xie, S.-N. Lim, and A. Shrivastava, “Fast encoding and decoding for implicit video representation,” in European Conference on Computer Vision. Springer, 2024, pp. 402–418.
122. T. Ladune, P. Philippe, F. Henry, G. Clare, and T. Leguay, “COOL-CHIC: Coordinate-based low complexity hierarchical image codec,” in Proceedings of the IEEE/CVF International Conference on Computer Vision, 2023, pp. 13515–13522.
123. T. Wiegand, G. J. Sullivan, G. Bjontegaard, and A. Luthra, “Overview of the H.264/AVC video coding standard,” IEEE Transactions on circuits and systems for video technology, vol. 13, no. 7, pp. 560–576, 2003.
124. H. M. Kwan, T. Peng, G. Gao, F. Zhang, M. Nilsson, A. Gower, and D. Bull, “Ultra-lightweight neural video representation compression,” arXiv preprint arXiv:2512.04019, 2025.
125. B. Kerbl, G. Kopanas, T. Leimkühler, and G. Drettakis, “3D Gaussian splatting for real-time radiance field rendering.” ACM Trans. Graph., vol. 42, no. 4, pp. 139–1, 2023.
126. G. Wu, T. Yi, J. Fang, L. Xie, X. Zhang, W. Wei, W. Liu, Q. Tian, and X. Wang, “4D Gaussian Splatting for Real-Time Dynamic Scene Rendering,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2024, pp. 20310–20320.
127. L. Wang, Y. Shi, and W. T. Ooi, “GSVC: Efficient Video Representation and Compression Through 2D Gaussian Splatting,” in Proceedings of the 35th Workshop on Network and Operating System Support for Digital Audio and Video, 2025, pp. 15–21.
128. M. Liu, Q. Yang, M. Zhao, H. Huang, L. Yang, Z. Li, and Y. Xu, “D2GV: Deformable 2d gaussian splatting for video representation in 400fps,” arXiv preprint arXiv:2503.05600, 2025.
129. L. Gupta and I. N. Junejo, “Neural Video Compression using 2D Gaussian Splatting,” arXiv preprint arXiv:2505.09324, 2025.
130. X. Zhang, X. Ge, T. Xu, D. He, Y. Wang, H. Qin, G. Lu, J. Geng, and J. Zhang, “GaussianImage: 1000 fps image representation and compression by 2d gaussian splatting,” in European Conference on Computer Vision. Springer, 2024, pp. 327–345.
131. S. Teng, G. Gao, D. Danier, Y. Jiang, F. Zhang, T. Davis, Z. Liu, and D. Bull, “Gfix: Perceptually enhanced gaussian splatting video compression,” arXiv preprint arXiv:2511.06953, 2025.
132. C. E. Shannon, “A mathematical theory of communication,” The Bell system technical journal, vol. 27, no. 3, pp. 379–423, 1948.
133. D. A. Huffman, “A method for the construction of minimum-redundancy codes,” Proceedings of the IRE, vol. 40, no. 9, pp. 1098–1101, 2007.
134. ITU-T Rec. H.262, Information technology - Generic coding of moving pictures and associated audio information: Video, ITU-T Std., 2012.
135. J. Rissanen and G. G. Langdon, “Arithmetic coding,” IBM Journal of research and development, vol. 23, no. 2, pp. 149–162, 1979.
136. Y.-K. Wang, R. Skupin, M. M. Hannuksela, S. Deshpande, V. Drugeon, R. Sjöberg, B. Choi, V. Seregin, Y. Sanchez, J. M. Boyce et al., “The high-level syntax of the versatile video coding (VVC) standard,” IEEE Transactions on Circuits and Systems for Video Technology, vol. 31, no. 10, pp. 3779–3800, 2021.
137. Y. Chen, D. Mukherjee, J. Han, A. Grange, Y. Xu, S. Parker, C. Chen, H. Su, U. Joshi, C.-H. Chiang et al., “An overview of coding tools in AV1: the first video codec from the alliance for open media,” APSIPA Transactions on Signal and Information Processing, vol. 9, p. e6, 2020.
138. J. Duda, “Asymmetric numeral systems,” arXiv preprint arXiv:0902.0271, 2009.
139. R. Bamler, “Understanding entropy coding with asymmetric numeral systems (ans): a statistician’s perspective,” arXiv preprint arXiv:2201.01741, 2022.
140. G. Flamich, M. Havasi, and J. M. Hernández-Lobato, “Compressing images by encoding their latent representations with relative entropy coding,” Advances in Neural Information Processing Systems, vol. 33, pp. 16131–16141, 2020.
141. G. Flamich, S. Markou, and J. M. Hernández-Lobato, “Fast relative entropy coding with a\* coding,” in International Conference on Machine Learning. PMLR, 2022, pp. 6548–6577.
142. Z. Guo, G. Flamich, J. He, Z. Chen, and J. M. Hernández-Lobato, “Compression with bayesian implicit neural representations,” Advances in Neural Information Processing Systems, vol. 36, pp. 1938–1956, 2023.
143. J. Ballé, D. Minnen, S. Singh, S. J. Hwang, and N. Johnston, “Variational image compression with a scale hyperprior,” in International Conference on Learning Representations, 2018.
144. A. Van den Oord, N. Kalchbrenner, L. Espeholt, O. Vinyals, A. Graves et al., “Conditional image generation with PixelCNN decoders,” Advances in Neural Information Processing Systems, vol. 29, 2016.
145. D. He, Y. Zheng, B. Sun, Y. Wang, and H. Qin, “Checkerboard context model for efficient learned image compression,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2021, pp. 14771–14780.
146. A. El-Nouby, M. J. Muckley, K. Ullrich, I. Laptev, J. Verbeek, and H. Jegou, “Image Compression with Product Quantized Masked Image Modeling,” Transactions on Machine Learning Research, 2023.
147. F. Lin, H. Sun, J. Liu, and J. Katto, “Multistage spatial context models for learned image compression,” in ICASSP 2023-2023 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP). IEEE, 2023, pp. 1–5.
148. D. Minnen and S. Singh, “Channel-wise autoregressive entropy models for learned image compression,” in 2020 IEEE International Conference on Image Processing (ICIP). IEEE, 2020, pp. 3339–3343.
149. J. Tong, W. Zhang, Y. Jin, and X. Shen, “Context guided transformer entropy modeling for video compression,” arXiv preprint arXiv:2508.01852, 2025.
150. D. Minnen, J. Ballé, and G. D. Toderici, “Joint autoregressive and hierarchical priors for learned image compression,” Advances in Neural Information Processing Systems, vol. 31, 2018.
151. A. Vaswani, N. Shazeer, N. Parmar, J. Uszkoreit, L. Jones, A. N. Gomez, Ł. Kaiser, and I. Polosukhin, “Attention is all you need,” Advances in Neural Information Processing Systems, vol. 30, 2017.
152. Z. Liu, Y. Lin, Y. Cao, H. Hu, Y. Wei, Z. Zhang, S. Lin, and B. Guo, “Swin Transformer: Hierarchical vision transformer using shifted windows,” in Proceedings of the IEEE/CVF International Conference on Computer Vision, 2021, pp. 10012–10022.
153. E. Agustsson, F. Mentzer, M. Tschannen, L. Cavigelli, R. Timofte, L. Benini, and L. V. Gool, “Soft-to-hard vector quantization for end-to-end learning compressible representations,” Advances in Neural Information Processing Systems, vol. 30, 2017.
154. X. Zhu, J. Song, L. Gao, F. Zheng, and H. T. Shen, “Unified multivariate gaussian mixture for efficient neural image compression,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022, pp. 17612–17621.
155. R. Feng, Z. Guo, W. Li, and Z. Chen, “NVTC: Nonlinear vector transform coding,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023, pp. 6101–6110.
156. D. Lee, C. Kim, S. Kim, M. Cho, and W.-S. Han, “Autoregressive image generation using residual quantization,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022, pp. 11523–11532.
157. G. Zhang, L. Tang, and X. Zhang, “VQ-NeRV: Vector quantization neural representation for video compression,” in 2024 IEEE International Symposium on Circuits and Systems (ISCAS). IEEE, 2024, pp. 1–5.
158. X. Zhang and X. Wu, “LVQAC: Lattice vector quantization coupled with spatially adaptive companding for efficient learned image compression,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023, pp. 10239–10248.
159. ——, “Learning optimal lattice vector quantizers for end-to-end neural image compression,” Advances in Neural Information Processing Systems, vol. 37, pp. 106497–106518, 2024.
160. L. Babai, “On Lovász’lattice reduction and the nearest lattice point problem,” Combinatorica, vol. 6, no. 1, pp. 1–13, 1986.
161. F. Mentzer, D. Minnen, E. Agustsson, and M. Tschannen, “Finite Scalar Quantization: VQ-VAE Made Simple,” in The Twelfth International Conference on Learning Representations, 2024.
162. L. Yu, J. Lezama, N. B. Gundavarapu, L. Versari, K. Sohn, D. Minnen, Y. Cheng, A. Gupta, X. Gu, A. G. Hauptmann, B. Gong, M.-H. Yang, I. Essa, D. A. Ross, and L. Jiang, “Language model beats diffusion tokenizer is key to visual generation,” in The Twelfth International Conference on Learning Representations, 2024.
163. Y. Zhu, B. Li, Y. Xin, Z. Xia, and L. Xu, “Addressing representation collapse in vector quantized models with one linear layer,” arXiv preprint arXiv:2411.02038, 2024.
164. C. Fifty, R. G. Junkins, D. Duan, A. Iyengar, J. W. Liu, E. Amid, S. Thrun, and C. Re, “Restructuring Vector Quantization with the Rotation Trick,” in The Thirteenth International Conference on Learning Representations, 2025.
165. Y. Zhao, Y. Xiong, and P. Kraehenbuehl, “Image and Video Tokenization with Binary Spherical Quantization,” in The Thirteenth International Conference on Learning Representations, 2025.
166. J. Ballé, V. Laparra, and E. P. Simoncelli, “End-to-end optimization of nonlinear transform codes for perceptual quality,” in 2016 Picture Coding Symposium (PCS). IEEE, 2016, pp. 1–5.
167. L. Theis, W. Shi, A. Cunningham, and F. Huszár, “Lossy image compression with compressive autoencoders,” in International Conference on Learning Representations, 2017.
168. J. Ballé, P. A. Chou, D. Minnen, S. Singh, N. Johnston, E. Agustsson, S. J. Hwang, and G. Toderici, “Nonlinear transform coding,” IEEE Journal of Selected Topics in Signal Processing, vol. 15, no. 2, pp. 339–353, 2020.
169. E. Agustsson and L. Theis, “Universally quantized neural compression,” Advances in neural information processing systems, vol. 33, pp. 12367–12376, 2020.
170. T. Leguay, T. Ladune, P. Philippe, G. Clare, F. Henry, and O. Déforges, “Low-complexity overfitted neural image codec,” in 2023 IEEE 25th International Workshop on Multimedia Signal Processing (MMSP). IEEE, 2023, pp. 1–6.
171. T. Peng, G. Gao, H. Sun, F. Zhang, and D. Bull, “Accelerating learnt video codecs with gradient decay and layer-wise distillation,” in 2024 Picture Coding Symposium (PCS). IEEE, 2024, pp. 1–5.
172. P. Kumaraswamy, “A generalized probability density function for double-bounded random processes,” Journal of Hydrology, vol. 46, no. 1-2, pp. 79–88, 1980.
173. M. Nagel, M. Fournarakis, R. A. Amjad, Y. Bondarenko, M. Van Baalen, and T. Blankevoort, “A white paper on neural network quantization,” arXiv preprint arXiv:2106.08295, 2021.
174. J. Ballé, N. Johnston, and D. Minnen, “Integer Networks for Data Compression with Latent-Variable Models,” in International Conference on Learning Representations, 2019.
175. H. Sun, L. Yu, and J. Katto, “End-to-end learned image compression with quantized weights and activations,” arXiv preprint arXiv:2111.09348, 2021.
176. D. He, Z. Yang, Y. Chen, Q. Zhang, H. Qin, and Y. Wang, “Post-training quantization for cross-platform learned image compression,” arXiv preprint arXiv:2202.07513, 2022.
177. H. Le, L. Zhang, A. Said, G. Sautiere, Y. Yang, P. Shrestha, F. Yin, R. Pourreza, and A. Wiggers, “Mobilecodec: neural inter-frame video compression on mobile devices,” in Proceedings of the 13th ACM Multimedia Systems Conference, 2022, pp. 324–330.
178. T. van Rozendaal, T. Singhal, H. Le, G. Sautiere, A. Said, K. Buska, A. Raha, D. Kalatzis, H. Mehta, F. Mayer et al., “Mobilenvc: Real-time 1080p neural video compression on a mobile device,” in Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision, 2024, pp. 4323–4333.
179. B. Li, H. Li, L. Li, and J. Zhang, “λ domain rate control algorithm for high efficiency video coding,” IEEE transactions on Image Processing, vol. 23, no. 9, pp. 3841–3854, 2014.
180. Y. Li, X. Chen, J. Li, J. Wen, Y. Han, S. Liu, and X. Xu, “Rate control for learned video compression,” in ICASSP 2022-2022 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP). IEEE, 2022, pp. 2829–2833.
181. N. Fathima, J. Petersen, G. Sautière, A. Wiggers, and R. Pourreza, “A neural video codec with spatial rate-distortion control,” in Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision, 2023, pp. 5365–5374.
182. S. Liao, C. Jia, H. Fan, J. Yan, and S. Ma, “Rate-quality based rate control model for neural video compression,” in ICASSP 2024-2024 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP). IEEE, 2024, pp. 4215–4219.
183. Y. Zhang, G. Lu, Y. Chen, S. Wang, Y. Shi, J. Wang, and L. Song, “Neural rate control for learned video compression,” in The Twelfth International Conference on Learning Representations, 2023.
184. A. Mandhane, A. Zhernov, M. Rauh, C. Gu, M. Wang, F. Xue, W. Shang, D. Pang, R. Claus, C.-H. Chiang et al., “Muzero with self-competition for rate control in vp9 video compression,” arXiv preprint arXiv:2202.06626, 2022.
185. J. Schrittwieser, I. Antonoglou, T. Hubert, K. Simonyan, L. Sifre, S. Schmitt, A. Guez, E. Lockhart, D. Hassabis, T. Graepel et al., “Mastering atari, go, chess and shogi by planning with a learned model,” Nature, vol. 588, no. 7839, pp. 604–609, 2020.
186. U. Gadot, A. Shocher, S. Mannor, G. Chechik, and A. Hallak, “Rl-rc-dot: A block-level rl agent for task-aware video compression,” arXiv preprint arXiv:2501.12216, 2025.
187. T. Xu, H. Gao, C. Gao, Y. Wang, D. He, J. Pi, J. Luo, Z. Zhu, M. Ye, H. Qin et al., “Bit allocation using optimization,” in International Conference on Machine Learning. PMLR, 2023, pp. 38377–38399.
188. Z. Liu, L. Herranz, F. Yang, S. Zhang, S. Wan, M. Mrak, and M. G. Blanch, “Slimmable video codec,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2022, pp. 1743–1747.
189. Z. Hu and D. Xu, “Complexity-guided slimmable decoder for efficient deep video compression,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2023, pp. 14358–14367.
190. C. Zhang and W. Gao, “Learned rate control for frame-level adaptive neural video compression via dynamic neural network,” in European conference on computer vision. Springer, 2024, pp. 239–255.
191. J. Yu, L. Yang, N. Xu, J. Yang, and T. Huang, “Slimmable neural networks,” arXiv preprint arXiv:1812.08928, 2018.
192. F. Yang, L. Herranz, Y. Cheng, and M. G. Mozerov, “Slimmable compressive autoencoders for practical neural image compression,” in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2021, pp. 4998–5007.
193. Y. He and L. Xiao, “Structured pruning for deep convolutional neural networks: A survey,” IEEE transactions on pattern analysis and machine intelligence, vol. 46, no. 5, pp. 2900–2919, 2023.
194. E. Agustsson and R. Timofte, “NTIRE 2017 challenge on single image super-resolution: Dataset and study,” in The IEEE Conference on Computer Vision and Pattern Recognition (CVPR) Workshops, July 2017.
195. S. Nah, S. Baik, S. Hong, G. Moon, S. Son, R. Timofte, and K. Mu Lee, “NTIRE 2019 challenge on video deblurring and super-resolution: Dataset and study,” in Proceedings of the IEEE/CVF conference on computer vision and pattern recognition workshops, 2019, pp. 0–0.
196. T. Xue, B. Chen, J. Wu, D. Wei, and W. T. Freeman, “Video enhancement with task-oriented flow,” International Journal of Computer Vision, vol. 127, pp. 1106–1125, 2019.
197. T. Li, M. Xu, C. Zhu, R. Yang, Z. Wang, and Z. Guan, “A deep learning approach for multi-frame in-loop filter of hevc,” IEEE Transactions on Image Processing, vol. 28, no. 11, pp. 5663–5678, 2019.
198. D. Ma, F. Zhang, and D. R. Bull, “Bvi-dvc: A training database for deep video compression,” IEEE Transactions on Multimedia, vol. 24, pp. 3847–3858, 2021.
199. J. Nawała, Y. Jiang, F. Zhang, X. Zhu, J. Sole, and D. Bull, “Bvi-aom: A new training dataset for deep video compression optimization,” in IEEE Visual Communications and Image Processing, 2024.
200. X. Xu, S. Liu, and Z. Li, “Tencent video dataset (tvd): A video dataset for learning-based visual data compression and analysis,” arXiv preprint arXiv:2105.05961, 2021.
201. F. Bossen, “Common test conditions and software reference configurations,” in 3rd. JCT-VC Meeting, Guangzhou, CN, October 2010, 2010.
202. X. Zhao, Z. Lei, A. Norkin, T. Daede, and A. Tourapis, “Aom common test conditions v2. 0,” Alliance for Open Media, Codec Working Group Output Document, 2021.
203. A. Mercat, M. Viitanen, and J. Vanne, “UVG Dataset: 50/120fps 4K Sequences for Video Codec Analysis and Development,” in MMSys. ACM, 2020, pp. 297–302.
204. H. Wang, W. Gan, S. Hu, J. Y. Lin, L. Jin, L. Song, P. Wang, I. Katsavounidis, A. Aaron, and C. J. Kuo, “MCL-JCV: A JND-based H.264/AVC video quality assessment dataset,” in ICIP. IEEE, 2016, pp. 1509–1513.
