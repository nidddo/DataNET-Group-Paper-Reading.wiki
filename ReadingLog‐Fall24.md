## 2024-10-21

### Wei Jiang, Xinyi Gao, Guandong Xu, Tong Chen, and Hongzhi Yin. 2024. Challenging Low Homophily in Social Recommendation. (WWW '24)

汇报人：黄妮朵

#### 主要内容

这篇文章的四个主要点可以概括为：

1. **问题识别**：
   - 文章指出社交推荐系统在处理用户-项目交互数据的稀疏性问题时，依赖于社交同质性假设，即认为用户倾向于与兴趣相似的人建立联系。
   - 然而，作者通过实证研究，发现现实中的社交图往往展现出低偏好意识同质性，这限制了社交推荐模型的效果。

2. **SHaRe框架提出**：
   - 为了克服低同质性问题，文章提出了Social Heterophily-alleviating Rewiring (SHaRe)框架。
   - SHaRe通过图重连技术，增加高度同质的社交关系，并减少低同质性（或异质性）的关系，以提取社交图中潜在的偏好意识同质性信息。

3. **对比学习集成**：
   - 为了进一步提升从可靠社交关系中提炼用户表示的能力，文章在SHaRe框架中整合了对比学习方法。
   - 对比学习旨在通过最大化用户表示与其相似用户的一致性，来校准用户表示并提高图重连的结果。

4. **实验验证与性能提升**：
   - 文章通过在LastFM、Douban和Yelp三个真实世界数据集上的实验，验证了SHaRe框架的有效性。
   - 实验结果表明，SHaRe不仅在不同的同质性比例下展现出更好的性能，而且还能显著提高现有SOTA社交推荐模型的性能。

#### Takeaways

文章的贡献在于提出了一个新的视角来处理社交推荐中的低同质性问题，并通过实验验证了其有效性。

## 2024-12-30

### Learning Transferable Visual Models From Natural Language Supervision

汇报人：杜浩然

#### 问题识别
传统计算机视觉系统依赖于在固定类别集（如ImageNet）上进行监督预训练，这种方法限制了模型的通用性和灵活性，因为需要额外的标注数据来适应新的视觉概念。文章指出，基于自然语言的监督训练是一种有前景的替代方案，可以利用互联网上广泛的图像-文本对数据，提供更广泛的监督信号。然而，现有基于自然语言监督的方法在常见基准测试中的表现远低于传统监督方法，且大规模应用的潜力尚未被充分探索。
为了解决上述问题，文章提出了Contrastive Language-Image Pre-training（CLIP）框架。CLIP通过对比学习目标，联合训练图像编码器和文本编码器，预测400 million个互联网收集的图像-文本对的正确配对。训练后，CLIP利用自然语言描述来实现零样本迁移，使模型能够泛化到未见过的数据集和任务，而无需特定数据集的微调。

#### 实验验证
文章在超过30个计算机视觉数据集上对CLIP进行了基准测试，涵盖OCR、动作识别、地理定位和细粒度分类等任务。实验结果显示，CLIP在零样本设置下表现优异，例如在ImageNet上达到76.2%的准确率，匹配了原始ResNet-50的性能，而无需使用其128万训练样本。此外，CLIP在16个数据集上超越了全监督ResNet-50基线，并在21个数据集上达到SOTA，展现出对分布偏移的鲁棒性和广泛的任务适应性。文章还通过线性探针分析验证了CLIP表示的优越性。

#### Takeaways：
CLIP的贡献在于开创了一种高效、可扩展的自然语言监督方法，通过大规模图像-文本对预训练，显著提升了计算机视觉模型的零样本迁移能力。其创新的对比学习框架和灵活的零样本分类机制为视觉任务提供了新的范式，减少了对昂贵标注数据的依赖。实验结果不仅证明了CLIP在多样化任务中的竞争力，还揭示了自然语言监督在推动通用视觉模型发展中的巨大潜力，为未来的多模态学习研究奠定了基础。

## 2025-1-6

### Huang Z, Tang J, Karir M, et al. Analyzing Corporate Privacy Policies using AI Chatbots[C] // Proceedings of the ACM Internet Measurement Conference (IMC). 2024: 1–11.

汇报人：文雯

#### 主要内容  
本论文提出了一个结合大语言模型（LLM）聊天机器人和网页爬虫的自动化分析流水线，用于对大规模公司隐私政策进行结构化标注和统计分析。传统对隐私政策的分析多依赖人工标注，存在主观性强、耗时长等问题。本文的系统由三部分组成：
1. 网页爬虫模块  
基于 Crawlee + Playwright，定位并抓取 Russell 3000 指数公司的网站隐私政策内容。
2. 结构化注释模块  
使用 GPT-4 Turbo 结合手动构建的 taxonomy 提取：数据类型（Types）数据收集目的（Purposes）数据处理与保护（Handling）用户权利与控制（Rights）  
3. 质量控制与数据校验  
自动剔除幻觉条目；Prompt 多轮优化迭代，确保高质量输出；构建开放可扩展的注释体系。最终构建了 AIPAN-3k 数据集，包含 2529 家公司的隐私政策，生成了超过 130 万条结构化注释。

#### 实验验证  
手动验证标注准确性，和GPT-4 Turbo、LLaMA-3.1、GPT-3.5性能对比

#### Takeaways  
本文首次展示了使用LLM进行隐私政策结构化注释的完整流程，包括抓取、预处理、分段、标注和验证。高精度、可扩展的 pipeline 显著降低了人工成本，为未来政策分析自动化铺平道路。构建的数据集和方法具备可复用性，适用于政策趋势分析、行业对比和风险评估。提供了实践指南和 prompt 示例，便于后续研究者复现和迭代。

## 2025-1-13
### Griffioen H, Koursiounis G, Smaragdakis G, et al. Have you SYN me? characterizing ten years of Internet scanning[C]//Proceedings of the 2024 ACM on Internet Measurement Conference. 2024: 149-164.

汇报人：闵少杰

#### 主要内容

文章聚焦互联网端口扫描生态的演变，指出扫描是发现活跃主机和潜在可利用服务的标准方法，但其生态高度不稳定。现有研究多基于短期快照，缺乏长期视角，导致对扫描行为、工具使用和目标选择的理解存在偏差。例如，扫描流量、来源国家和目标端口随时间剧烈变化，单一时间点测量可能高估或低估某些趋势。
具体问题包括：扫描生态受单一事件（如漏洞披露、僵尸网络爆发）影响大，但缺乏对其长期影响的分析；学术和恶意扫描难以区分，可能掩盖恶意行为；高性能扫描工具（如ZMap、Masscan）和分布式扫描（botnets、云实例）改变了扫描速度和覆盖范围，但其演变模式未被充分量化。

#### 创新点
首次用10年连续数据量化扫描流量、工具、目标和来源的演变，揭示生态不稳定性和短期测量偏差。通过包头特征和组织归因，精确区分学术、商业和恶意扫描，量化机构扫描占比（2024年0.62%来源贡献50.86%流量）。揭示分布式和垂直扫描趋势，2020年2134次扫描覆盖超1万端口，2015年仅1次，凸显高性能工具影响。用KS检验证明漏洞披露引发的扫描激增数周内消退，挑战端口持续受关注的假设，揭示“机会主义”特性。

#### Takeaways

扫描生态每周50%网段活动翻倍或减半，需多年数据捕捉趋势，如流量增长与分散化并存。
机构扫描贡献近半流量，覆盖全端口，研究和防御需过滤“良性”扫描以聚焦恶意行为。
高性能工具降低扫描门槛，2024年自定义工具增加，组织可阻断常见工具扫描，但需警惕新工具。
住宅IP扫描少重复，分布式和垂直扫描增加，防御需转向行为检测和跨主机关联分析。
## 2025-1-20

### Li, Wen-Zhi, Chang-Dong Wang, Hui Xiong, and Jian-Huang Lai. 2023. “HomoGCL: Rethinking Homophily in Graph Contrastive Learning.” Pp. 1341–52 in Proceedings of the 29th ACM SIGKDD Conference on Knowledge Discovery and Data Mining. Long Beach CA USA: ACM.

汇报人：黄妮朵

#### 主要内容

HomoGCL 是一种新的图对比学习（Graph Contrastive Learning, GCL）方法，旨在重新思考同质性（Homophily）在图对比学习中的作用。对比学习已经成为图自监督学习中的主流方法，通常遵循“增强-对比”的学习模式。然而，与计算机视觉领域不同，图对比学习即使在没有数据增强的情况下也能表现良好。研究表明，同质性，即“相似吸引相似”的原则，在图对比学习的成功中起到了关键作用

#### 主要贡献

* 系统分析：研究表明，同质性在图对比学习中起到了关键作用，许多最近的图对比学习模型可以看作是隐式利用了图同质性。
* 新方法：提出了一种新的图对比学习方法 HomoGCL，通过估计邻居节点为正样本的概率，直接利用图同质性。
* 实验验证：在六个公共基准数据集上的广泛实验和深入分析表明，HomoGCL 在节点分类和节点聚类任务中优于现有的图对比学习模型

## 2025-1-27
### Maxenti, Stefano, Salvatore D’Oro, Leonardo Bonati, Michele Polese, Antonio Capone, and Tommaso Melodia. “ScalO-RAN: Energy-Aware Network Intelligence Scaling in Open RAN.” arXiv, January 15, 2024.

汇报人：焦骜

#### 主要内容
这篇论文聚焦于Open RAN（O-RAN）架构中的AI应用部署问题，特别是在云化无线接入网络中，如何在满足时延约束的前提下节能高效地调度xApps、rApps和dApps。随着网络功能虚拟化和微服务架构的广泛应用，O-RAN引入了可编程、模块化的控制器（RIC）来运行智能控制算法。然而，论文指出现有的容器编排系统（如Kubernetes）虽能进行资源调度，却无法保证AI控制程序的时延要求，尤其是在资源共享与计算拥堵的情况下。为了解决这一问题，作者提出了ScalO-RAN系统——一个基于优化的控制框架，能在满足应用时延约束的同时最小化能耗，并部署于Open RAN环境中作为rApp运行。

#### 实验验证
为了验证ScalO-RAN的可行性与优越性，作者不仅通过模拟实验对比了其与OpenShift原生负载均衡和无伸缩策略的性能差异，还在一个真实的Open RAN测试平台上部署了系统原型。实验表明，ScalO-RAN在仅略微牺牲请求接受率的情况下，大幅降低了总能耗和AI应用推理时间。在多个场景中，ScalO-RAN优于其他策略，能够确保时延敏感型任务（如实时控制）优先部署在负载较轻的节点上，而非一味平均分布。在测试中，当请求量较高时，传统负载均衡方案出现显著推理时延违约，而ScalO-RAN则成功将延迟控制在预设阈值内，尤其是在Near-RT RIC需求下表现稳定。

#### Takeaways
AI应用在O-RAN中的部署不仅是资源分配问题，更是严格的时延控制问题。传统依赖CPU和RAM使用率进行的伸缩策略已不足以满足时延敏感型网络控制需求，而将“推理时延”作为主要约束条件设计的优化框架，能更好服务于5G和未来6G网络中智能化、自主化控制的实际需求。ScalO-RAN作为一个原型系统展示了能耗、部署收益与控制响应时间三者之间的复杂权衡，为构建高效、可控、智能且绿色的下一代无线网络控制平台提供了切实可行的路径，也提示未来需要进一步开发更轻量级、高鲁棒性的实时调度机制，并与RAN slicing、服务质量保障等需求联动优化。

## 2025-2-3
### Yang X, Yan M, Pan S, et al. Simple and efficient heterogeneous graph neural network[C]//Proceedings of the AAAI conference on artificial intelligence. 2023, 37(9): 10816-10824.

汇报人：杜浩然

#### 主要内容
文章指出，现有异构图神经网络（HGNNs）在处理异构图的丰富结构和语义信息时，继承了同构图神经网络（GNNs）的复杂机制，如邻居注意力机制和多层网络结构。这些机制导致计算复杂度高，尤其是在大规模异构图上，邻居聚合过程（例如HAN和HGB模型中占总时间的85%以上）成为速度瓶颈。
通过实证研究，作者发现邻居注意力机制对异构图的性能贡献有限，而多层结构与短元路径（metapaths）相比，单层结构与长元路径可能更有效，这表明现有HGNNs的设计存在冗余和低效问题。

#### 实验验证
文章在HGB基准的四个数据集（DBLP、ACM、IMDB、Freebase）和OGB挑战的大型数据集（ogbn-mag）上进行了广泛实验。结果显示，SeHGNN在节点分类任务上显著优于现有SOTA方法，例如在DBLP数据集上达到95.42%的micro-F1分数，超越HAN和HGT等基线。
此外，SeHGNN通过预计算邻居聚合显著降低了训练时间（例如在DBLP数据集上比RGCN快6倍），验证了其在准确性和效率上的双重优势。

#### Takeaways：
SeHGNN的提出为异构图神经网络设计提供了新思路，通过去除冗余的邻居注意力机制、采用单层结构和长元路径，显著降低了计算复杂度，同时保持甚至提升了模型性能。这种简化和优化的设计理念对未来的图神经网络研究具有启发意义。

## 2025-2-10
### Xiang Deng, Vasilisa Bashlovkina, Feng Han, Simon Baumgartner, and Michael Bendersky. 2023. What do LLMs Know about Financial Markets? A Case Study on Reddit Market Sentiment Analysis. In Companion Proceedings of the ACM Web Conference 2023 (WWW '23 Companion).

汇报人：文雯

#### 主要内容  
本研究探讨了使用大语言模型（LLM）辅助金融市场情绪分析的可行性。作者关注Reddit平台上用户对公司股票的看法（bullish/bearish/neutral），由于该任务既需要金融知识又需理解网络语言，人工标注困难且一致性低。为减少人工依赖，作者提出先用GPT-3或PaLM等LLM基于少量示例进行in-context learning，通过Chain-of-Thought推理和多路径采样生成更稳定的弱标签，再将这些标签用于训练轻量级学生模型（如Charformer）。

#### 实验验证  
作者在Reddit和FiQA数据集上进行了广泛实验，结果表明：
- LLM生成的标签精度较高，通过多路径生成+多数投票可提升一致性；
- 将多个推理路径的预测聚合为软标签，并使用回归损失进行蒸馏，优于传统分类损失；
- 学生模型（CF-Distilled PaLM）在Reddit测试集上的表现优于FinBERT等监督学习模型；
- 尽管Reddit样本更长、噪声更大，但蒸馏模型仍能良好泛化到其他数据集。

#### Takeaways  
该工作展示了LLM在金融舆情分析领域替代人工标注的潜力。通过设计合理的提示词模板、引入COT推理、多路径采样与软标签蒸馏机制，可在几乎不依赖标注数据的前提下训练出准确且可部署的小模型。尽管其实际应用需考虑伦理风险，但为LLM在人类难以胜任的复杂任务中的应用提供了范式，未来可探索与人类协作或自动化提示调优结合的方向。

## 2025-2-17
### Kuchhal, Dhruv, Karthik Ramakrishnan, and Frank Li. "Whatcha Lookin'At: Investigating Third-Party Web Content in Popular Android Apps." Proceedings of the 2024 ACM on Internet Measurement Conference. 2024.

汇报人：闵少杰

#### 主要内容  
研究分析约146.5K款热门Android应用（下载量超10万）如何使用WebView和Custom Tabs显示第三方网页内容，聚焦安全与隐私问题。WebView允许应用控制网页（如执行JavaScript、拦截请求），但易受攻击；CT自2015年起提供更安全的替代方案，利用浏览器隔离上下文。
通过静态分析处理146.5K个APK，使用JADX解编译识别WebView扩展类，Androguard生成调用图，检测WebView和CT方法调用。发现55.7%应用使用WebView（主要用于广告，46个SDK，约39K应用），20%使用CT（多用于社交媒体，6个SDK，约24K应用），15%两者兼用。

#### 创新点

通过静态（调用图）和动态（Frida拦截、JS注入检测）结合分析，精确识别125个WebView SDK和45个CT SDK，分类其功能（广告、支付、社交等），并量化安全风险（如45%广告应用暴露JS桥接）。
发现10款top 1K应用用WebView IAB处理第三方链接，揭示独特行为（如Facebook的自动填充、LinkedIn的网络测量），首次系统分析IAB的隐私侵入性（如跟踪、广告注入）。
验证CT在安全（隔离上下文）、性能（加载速度快2倍）和用户体验（共享浏览器会话）上的优势，提出基于证据的迁移建议，特别针对支付和认证场景。

#### Takeaways

WebView广泛用于广告和支付，但易受攻击（如凭据窃取、恶意JS），开发者应优先将支付和认证SDK迁移至CT，以减少暴露敏感数据风险，如Plaid已成功切换。
10款热门社交应用用WebView IAB监控和修改第三方内容（支付、广告、网络测量），缺乏用户同意，建议IAB改为CT或设为可选功能以提升隐私保护。
广告SDK（46个，39K应用）应借鉴Google Ads（2024年起支持CT）加速向CT迁移，利用Safe Browsing等浏览器防御降低恶意广告风险。
网站可通过检测WebView请求头（如X-Requested-With）提示或限制会话，Android可考虑类似Apple的隐私标签，公开WebView使用情况，激励开发者采用更安全的CT。
## 2025-2-24

### Rong, Guoping, Yifan Zhang, Lanxin Yang, Fuli Zhang, Hongyu Kuang, and He Zhang. 2022. “Modeling Review History for Reviewer Recommendation: A Hypergraph Approach.” Pp. 1381–92 in Proceedings of the 44th International Conference on Software Engineering. Pittsburgh Pennsylvania: ACM.

汇报人：黄妮朵

#### 主要内容

本文开创性地使用超图（hypergraph）对评审历史进行建模，提出了一种基于超图的代码评审者推荐算法（HGRec）。

- 作为普通图的拓展，超图中的超边能够同时连接数个顶点，因此能够更自然地描述代码合入请求、代码作者和评审者之间的高阶关系。
- 在构图阶段，HGRec算法对代码评审者专业能力和社交活动等因素建模，并能够自然地描述了多位评审者协同评审的情况。
- 推荐阶段，HGRec算法使用超图顶点排序策略查询最合适的代码评审者。
- 实验结果表明，所提算法推荐准确率显著优于该领域其他算法；并且能够使得推荐的结果相对分散，缓解被推荐者的评审工作负荷。

## 2025-3-3

### Q. -V. Pham, M. Le, T. Huynh-The, Z. Han and W. -J. Hwang, "Energy-Efficient Federated Learning Over UAV-Enabled Wireless Powered Communications," in IEEE Transactions on Vehicular Technology, vol. 71, no. 5, pp. 4977-4990, May 2022
汇报人：焦骜

#### 主要内容
本文聚焦于联邦学习（Federated Learning）中的通信延迟问题。尽管带宽受限问题已通过压缩和量化技术取得进展，但通信延迟作为一种不可避免的物理瓶颈（例如无线连接和地理分布造成的长距离传输）仍显著影响联邦学习的效率。作者指出传统的FedAvg算法在高延迟条件下效率大幅下降，因此提出了一种名为Delayed Gradient Averaging (DGA) 的方法，通过将梯度平均操作延迟到未来的某一轮进行，从而使通信过程与本地计算可以并行。这种方式能有效“隐藏”通信开销，提升训练系统在高延迟环境下的可扩展性和效率。

#### 创新点
文章的核心创新在于将延迟同步机制正式建模，并通过引入梯度修正项确保全局一致性，从而在不牺牲模型收敛性的前提下显著提高运行速度。与以往的异步或同步方法不同，DGA打破了同步平均导致的停滞瓶颈，在通信过程中继续允许本地模型更新，并在合适的时机统一纠正偏差。理论上，DGA在合理延迟（D）的前提下可保持与FedAvg相同的收敛速度，甚至通过引入动量项进一步增强了稳定性。此外，作者对比了DGA与FedAvg、异步SGD和SVRG等方法的区别，强调DGA是专为延迟容忍设计的优化算法，不依赖于全局一致的快照或中心化调度。

#### 实验验证
为验证DGA的有效性，作者在CIFAR-10、ImageNet和Shakespeare等数据集上进行了大量实验，涵盖IID与non-IID分布。在模拟网络延迟（最高达5秒）以及真实环境中（16节点的Raspberry Pi集群），DGA均显示出显著的加速效果。在1秒延迟条件下，DGA相较FedAvg最高获得4倍加速，而在真实无线环境下（如不同楼层或建筑之间），FedAvg的训练速度急剧下降，而DGA保持稳定。特别是在non-IID任务中，FedAvg在增大本地轮数K来掩盖延迟时会牺牲模型精度，而DGA则通过延迟平均避免了频繁通信与性能下降之间的矛盾，兼顾了收敛速度与模型准确率。

#### Takeaways
在联邦学习中，高通信延迟是一个比带宽更难优化的问题，而DGA提供了一种可行的算法设计思路——即通过通信与计算的流水线并行掩盖通信开销。这一理念不仅提升了联邦学习在边缘环境中的实用性，也为构建高效、容错、可扩展的分布式学习系统提供了新方向。未来可探索DGA与压缩技术的结合、更高维延迟建模、更轻量级的实现方式，以适应资源受限设备的部署需求。此外，DGA也提示我们在设计联邦算法时，应更多考虑通信本身的物理性质与异步容忍机制，而非一味追求同步式的“精确一致性”。

## 2025-3-10

### Yang Y, Yang R, Peng H, et al. FedACK: Federated adversarial contrastive knowledge distillation for cross-lingual and cross-model social bot detection[C]//Proceedings of the ACM Web Conference 2023. 2023: 1314-1323.

汇报人：杜浩然

#### 主要内容
文章指出，社交机器人（social bots）在多平台、跨语言的社交网络环境中构成重大威胁，现有检测模型多为孤立（siloed）设计，难以应对跨平台数据异构性（包括语言、数据分布、模型架构差异）。具体问题包括：传统联邦学习（FL）要求同构模型架构，限制了各平台定制化模型的能力；全局与本地数据分布差异导致特征空间不一致，引发模型漂移（model drift）；跨语言内容检测依赖复杂特征工程或高计算成本，难以高效处理多语言场景。
通过分析，作者发现现有FL和知识蒸馏（KD）方法在社交机器人检测中未充分考虑非独立同分布（non-IID）数据和特征空间一致性，导致性能损失，尤其在高异构性场景下。

#### FEDACK框架
文章提出了FEDACK框架，结合联邦学习、对抗学习和知识蒸馏，旨在实现跨语言、跨模型的社交机器人检测。FEDACK设计了一个基于生成对抗网络（GAN）的联邦知识蒸馏机制，通过全局生成器（global generator）提取全局数据分布知识，并将其蒸馏到各客户端的本地模型中。
框架包括跨语言映射模块（基于Transformer的编码器-解码器）、本地对抗学习（使用本地生成器和双判别器D1、D2增强数据和特征学习），以及全局参数聚合，允许客户端使用异构模型架构，同时通过对抗和对比学习保持特征空间一致性。

#### 实验部分
文章在两个真实Twitter数据集（Vendor-19和TwiBot-20）上进行了实验，通过Dirichlet分布模拟不同程度的非IID数据分布（α从1到0.05）。结果显示，FEDACK在所有场景下均优于基线方法（如FedAvg、FedProx、FedGen），在高异构性场景（α=0.1、0.05）下准确率提升高达15.19%（例如在Vendor-19 α=0.1时达到76.04%）。
#### Takeaways：

FEDACK通过整合联邦学习、GAN-based知识蒸馏和对比学习，首次提出了一种跨语言、跨模型的社交机器人检测框架。其全局生成器和双判别器设计有效应对了数据异构性，而跨语言映射模块降低了多语言处理的复杂性，为分布式环境下的机器人检测提供了新范式。

## 2025-3-17
### Ma L, Yang Z, Miao Y, et al. NeuGraph: Parallel Deep Neural Network Computation on Large Graphs[C] // USENIX Annual Technical Conference (ATC). 2019: 443–457.

汇报人：文雯

#### 主要内容  
NeuGraph 是一个支持大规模图神经网络并行训练的新系统框架，它融合了数据流和图并行两种抽象。该系统基于 TensorFlow 实现，提出了新的 SAGA-NN 编程模型，可高效表达并执行 GNN 层的传播操作。与现有 DL 框架（如 TensorFlow、PyTorch）和图处理系统（如 DGL、PowerGraph）相比，NeuGraph 引入了图感知优化，如 2D 图划分、chunk-based streaming、pipeline scheduling 和多 GPU 拓扑感知调度等，以提升大规模 GNN 训练的效率与可扩展性。
#### 实验验证  
作者在多个经典 GNN 模型（如 GCN、CommNet、GG-NN）和大规模真实图数据集（如 reddit-full、enwiki、amazon）上对 NeuGraph 的性能进行了评估：
- 在单 GPU 上，NeuGraph 相较 TensorFlow 和 DGL 分别获得最高 5× 和 19× 的加速；
- 在多 GPU 情况下，NeuGraph 引入的链式传输调度策略可有效缓解 PCIe 带宽瓶颈，实现接近线性的加速；
- 对比 TF-SAGA 基线，NeuGraph 的 kernel 优化、selective scheduling 和 pipeline overlap 技术可分别带来 1.2× 至 2.8× 的提升；
- 在 Reddit 等高连通图上，NeuGraph 尤其表现出色，能处理 TF/DGL 无法直接在 GPU 上加载的超大图。
#### Takeaways  
NeuGraph 通过将 GNN 层划分为四阶段 SAGA-NN 模型，成功地在 DL 框架中融入图结构优化，打通了图计算与神经网络之间的系统障碍。该工作不仅在系统设计上实现创新（如 chunk-based dataflow 构建与拓扑感知的 GPU 调度），也在实际性能上超越了现有方法，展示了统一图计算与深度学习框架支持 GNN 的可行路径。未来可进一步拓展至多服务器场景，支撑更大规模图神经网络的训练与推理。

## 2025-3-24

### Liu, Enze, et al. "Give and take: An end-to-end investigation of giveaway scam conversion rates." Proceedings of the 2024 ACM on Internet Measurement Conference. 2024.

汇报人： 闵少杰

#### 主要内容
研究分析加密货币赠品诈骗（Giveaway Scams）在Twitter和YouTube上的传播、转化率及收入，结合区块链数据追踪资金流。诈骗通过冒充名人（如Elon Musk）诱导用户向指定地址转账，承诺翻倍回报，但实为不可逆转的资金窃取。
数据收集：Twitter（361个域名，33.8K账户，457K推文），YouTube（343个域名，1.6K频道，2K直播）。通过API、直播录制和QR码解析，识别诈骗链接和加密地址。
#### 创新点
首次量化赠品诈骗在Twitter和YouTube的转化率（0.12%推文、0.0039%观看），揭示收入模式依赖少数大额支付，区别于传统邮件诈骗的批量小额模型。
结合静态（API关键词搜索）和动态（直播录制、QR码解析）方法，识别704个诈骗域名，分析其推广策略（如冒充名人、利用高订阅频道）。
揭示诈骗者技术复杂性（如规避地址聚类、Cloudflare反爬）与受害者低技术认知的对比，填补了赠品诈骗实证研究的空白。
验证YouTube直播诈骗依赖持续显示的QR码（平均7200秒），优化两秒采样策略，确保高效检测。
#### Takeaways  
中心化交易所是支付主要来源（58%），应加强用户教育和交易监控，降低受害风险。
平台可通过关键词过滤（如“giveaway”“hurry”）和QR码检测，快速识别并下架诈骗内容，Twitter和YouTube应优先处理高订阅频道的异常行为。
区块链分析需改进以追踪混币和未标记地址，提升追责能力，减少诈骗者匿名性。

## 2025-3-31
### Wu, Le, Junwei Li, Peijie Sun, Richang Hong, Yong Ge, and Meng Wang. 2022. “DiffNet++: A Neural Influence and Interest Diffusion Network for Social Recommendation.” IEEE Transactions on Knowledge and Data Engineering 34(10):4753–66. doi: 10.1109/TKDE.2020.3048414.

汇报人：黄妮朵

#### 主要内容

为了解决这个问题，作者们在之前的研究中提出了一个名为DiffNet的神经网络模型，用于社交推荐。DiffNet通过为每个用户建模递归的社交扩散过程，捕捉了高阶社交网络中隐藏的影响扩散过程，从而提升了推荐性能。然而，作者们认为仅仅建模社交网络中的影响扩散过程会忽视用户-物品兴趣网络中隐藏的潜在协同兴趣。因此，在本文中，他们提出了DiffNet++，它是DiffNet的改进算法，可以在一个统一的框架中建模神经影响扩散和兴趣扩散。

#### 创新机制
DiffNet++通过将社交网络和兴趣网络作为输入，将社交推荐问题重新定义为一个异构图的问题。它从三个方面迭代地聚合每个用户的嵌入，包括用户的先前嵌入、社交网络中社交邻居的影响聚合以及用户-物品兴趣网络中物品邻居的兴趣聚合。此外，作者们设计了一个多层注意力网络，学习如何从这三个方面有针对性地聚合用户嵌入。通过在四个真实世界数据集上进行广泛的实验，作者们验证了所提出模型的有效性。


#### Takeaways
该论文提出了一个新颖的神经网络模型，通过建模用户的兴趣和影响扩散过程，在社交推荐任务中取得了较好的性能。该模型在利用社交关系和用户兴趣进行推荐时具有潜在的应用前景。

## 2025-4-7
### Hwijoon Lim, Juncheol Ye, Sangeetha Abdu Jyothi, and Dongsu Han. 2024. Accelerating Model Training in Multi-cluster Environments with Consumer-grade GPUs. In Proceedings of the ACM SIGCOMM 2024 Conference (ACM SIGCOMM '24). Association for Computing Machinery, New York, NY, USA, 707–720.

汇报人：焦骜

#### 主要内容
这篇文章主要内容是如何在消费者级GPU构成的多集群（multi-cluster）环境中高效训练深度学习模型，尤其是在跨集群通过WAN连接、网络带宽波动且受限的场景下。现有方法如PyTorch DDP和BytePS等主要面向数据中心环境，无法适应消费级GPU与窄带宽WAN构成的异构系统，导致严重的GPU空闲、训练延迟以及资源浪费。为此，作者提出了StellaTrain，一个端到端的分布式训练框架，旨在通过多种系统优化与智能调度策略，最小化time-to-accuracy (TTA)，即达到目标精度所需的训练时间。

#### 创新点
StellaTrain最显著的创新在于将压缩率、批量大小和训练层延迟（partial staleness）进行联合优化，并设计了一个基于CPU的稀疏优化器和缓存感知压缩器，显著减少了通信和计算时间。尤其是优先级调度机制：考虑到深度模型前层的梯度虽然最后计算但在下一轮最先使用，StellaTrain基于EDF算法优先收集这些层的梯度，最大化forward启动效率；与此同时，系统容忍部分层使用前一轮的参数（即允许bounded staleness），从而构建了一个流水线并行的训练结构。在训练配置上，StellaTrain结合贝叶斯优化与Nelder-Mead算法，动态调整每台设备的批量大小和压缩率，充分适应实时带宽变化，整体调度由一个中央控制器执行。

#### Takeaways
在资源受限的异构环境下训练大模型，不应盲目追求GPU使用率或压缩比，而应在“收敛速度×迭代速度”这个乘积空间内做整体优化。StellaTrain展示了一种高度系统化的范式：结合硬件异构性、网络限制、模型特性和系统调度进行端到端协同设计，不仅实现了成本-效率-性能三者平衡，也为联邦学习、边缘训练等低资源场景提供了通用参考。未来可进一步探索其在实际分布式平台（如FL、边缘云）中的落地部署，并将其优化器策略集成到主流训练框架中，真正服务于非企业级的开源训练需求。

## 2025-4-14
### Gu, Jie, et al. "Exploiting behavioral consistence for universal user representation." Proceedings of the AAAI Conference on Artificial Intelligence. Vol. 35. No. 5. 2021.

汇报人：杜浩然

#### 主要内容
本文提出了一种名为 SUMN（Self-supervised User Modeling Network）的自监督用户建模框架用于学习用户表示。该模型的主要创新点是利用用户行为在时间维度上的一致性，通过无监督方式从大规模用户行为日志中抽取长期兴趣与潜在特征，生成可直接应用于多种下游任务（如用户画像、偏好预测）的表示，无需为每个任务单独训练模型，极大减少了计算与工程成本。

#### 创新点
1.行为一致性损失（Behavioral Consistency Loss）：这篇文章最主要的创新点是将Behavioral Consistency作为损失建模。文章设计了一种新颖的自监督目标函数，通过预测未来行为词频分布，迫使模型捕捉用户行为中稳定的、潜在的因素（如性别、兴趣），增强表示的通用性与信息量。

2.多跳聚合机制（Multi-hop Aggregation Layer）：引入记忆型多跳注意力机制，替代传统的平均池化或最大池化，使模型能更好整合用户的多样化行为，有效提升表示质量与泛化能力。

#### Takeaways
这篇文章展示了用户在行为上的长期一致性可以作为强有力的自监督信号，用于构建高质量并且可迁移的用户表示模型。通过行为一致性损失和多跳聚合机制，SUMN有效捕捉了用户的核心特征与长期兴趣，使得生成的表示不仅在多个下游任务中表现优异，而且具备跨任务应用的能力，减少了特定任务对监督信号和模型重新训练的依赖。这一框架不仅提高了用户建模的效率与准确性，也为大规模系统中的个性化服务提供了更为可行的潜在解决方案。

## 2025-4-21
### Graph Bottlenecked Social Recommendation (KDD 2024)

汇报人：文雯

#### 主要内容

本文提出了一种新颖的图瓶颈社交推荐框架（Graph Bottlenecked Social Recommendation，GBSR），旨在解决现实社交网络中存在的冗余关系对推荐性能的影响。该框架从信息瓶颈的角度出发，学习去噪的社交结构，以提升推荐系统的准确性和鲁棒性。 ￼GBSR的核心思想是最大化去噪社交图与用户-项目交互之间的互信息，同时最小化去噪社交图与原始社交图之间的互信息。这一策略确保了去噪后的社交图既能保留足够的有用信息，又能有效过滤冗余关系。 ￼

该框架主要包括两个模块：
1.偏好引导的社交图细化：利用用户的偏好信息指导社交图的去噪过程，确保保留对推荐有益的社交关系。 ￼
2.基于Hilbert-Schmidt Independence Criterion（HSIC）的瓶颈学习：通过HSIC替代互信息的最小化，解决了互信息计算困难的问题，实现了对冗余信息的有效压缩。 ￼

#### 实验验证

作者在三个真实世界的数据集（Douban-Book、Yelp和Epinions）上进行了广泛的实验，验证了GBSR的有效性和泛化能力。 ￼
与现有的图神经网络推荐模型（如LightGCN、SocialLGCN和DiffNet++）相比，GBSR在Top-20推荐任务中取得了显著的性能提升： ￼

#### Takeaways
从信息瓶颈的角度出发，结合用户偏好信息和HSIC方法，可以有效地学习到既简洁又有用的社交结构。 ￼
GBSR框架具有模型无关性，可与多种图神经网络推荐模型结合，提升其性能。 ￼

## 2025-4-28
### David M. J. Lazer et al. ,The science of fake news.Science359,1094-1096(2018).DOI:[10.1126/science.aao2998](https://doi.org/10.1126/science.aao2998)

汇报人：闵少杰

#### 主要内容

本文探讨了人们为何在社交媒体上分享虚假或误导性信息，以及如何减少这种分享行为。通过一系列调查和基于Twitter上的实验，作者发现虽然人们普遍认为分享准确信息很重要，但在实际操作中，他们往往因注意力未聚焦于信息准确性而分享虚假内容。研究表明，通过简单地引导用户关注信息准确性，可以显著提高他们分享内容的质量。这一发现挑战了以往认为“人们更重视政治立场而非真实性”的观点，提出了可扩展的注意力干预方法，为社交平台减少虚假信息传播提供了新思路。

#### 创新点
1.注意力分散假说（Inattention Hypothesis）验证：
本文首次系统验证了“注意力分散而非动机偏见”是导致虚假信息传播的主要原因，提出了“有限注意力效用模型”（limited-attention utility model）来量化这一现象，并通过实验直接对比了混淆、偏好与注意力三种机制的解释力。

2.准确性提示干预（Accuracy Salience Intervention）：
设计了一种干预方法：在用户进行分享决策前，轻微地提醒他们关注信息准确性（如让用户简单判断一个中立新闻标题是否准确）。结果发现这种干预能显著提升用户的分享甄别力，即分享真实新闻而非虚假新闻的倾向。

3.从线上到真实环境的推广验证：
作者在Twitter上对5379名活跃转发虚假信息的真实用户进行干预实验，验证了注意力提示不仅在实验室环境下有效，在自然社交环境中同样能够显著提高新闻分享质量，且干预效果具有网络放大效应（cascade amplification）。

#### Takeaways

本文通过严密的实验设计和真实社交平台实证，明确指出人们在社交媒体上分享虚假信息，并非因为他们不在乎准确性，也非因为极端政治偏见，而是因为他们在分享时没有把准确性放在注意焦点上。只需极小成本地提醒用户关注准确性，就能有效改善虚假信息的生态环境。这一发现为社交平台提供了可操作的策略：无需审查或删帖，只需通过微弱的注意力引导（如随机询问内容准确性），就能大幅提升整体信息质量，同时避免触发用户的抵触情绪（reactance）。
未来的研究应进一步探索此方法在跨文化环境、不同信息类型（如气候变化、疫苗、选举欺诈）以及更长期效果中的应用潜力。

## 2025-5-12
### Liang, Jenny T., Chenyang Yang, and Brad A. Myers. "A large-scale survey on the usability of ai programming assistants: Successes and challenges." In Proceedings of the 46th IEEE/ACM international conference on software engineering, pp. 1-13. 2024.
汇报人：焦骜

#### 主要内容
本文基于对410位开发者的大规模问卷调查，系统探讨了AI编程助手（如GitHub Copilot、Tabnine、ChatGPT等）的使用现状、动机与可用性问题。研究发现，尽管大多数用户出于效率动机使用这类工具，如减少打字、加速开发、回忆语法等，但实际使用中他们面临理解生成依据困难、无法控制输出以及输出内容不符合项目需求等问题。文章聚焦用户与工具之间的“使用落差”，强调当前AI助手虽然生成质量高，但缺乏上下文适配、个性化反馈机制以及对非功能性需求（如可读性、安全性）的支持。

#### 创新点
本研究是首个聚焦“实际开发者大规模使用反馈”的AI助手可用性调查，提供了对用户使用模式（如“加速模式”与“探索模式”）的实证支持，并发现用户更偏好前者。文章还首次明确提出“可控性”与“上下文理解”是影响工具被接受的关键因素，指出未来改进方向应包括交互方式优化、个性化学习机制和对复杂项目需求的支持。

#### Takeaways
AI编程助手的使用门槛较低、提升效率显著，但仍存在可用性短板。大多数用户并非因工具弱智而放弃使用，而是因为它“不够懂我”。只要增强用户控制力、提升上下文理解和支持细化需求，就有望让AI编程助手真正成为可靠的“第二编程大脑”。该研究为未来设计更高适配性的智能开发工具提供了关键实证依据。

## 2025-5-26
### Juncai Liu, Jessie Hui Wang, and Yimin Jiang. 2023. Janus: A Unified Distributed Training Framework for Sparse Mixture-of-Experts Models. In Proceedings of the ACM SIGCOMM 2023 Conference (ACM SIGCOMM '23).
汇报人：文雯

#### 主要内容
这篇文章主要介绍的是一个针对稀疏混合专家模型的统一分布式训练框架。传统MoE训练采用“专家中心”范式，频繁 All-to-All 导致巨额跨机通信与链路瓶颈。Janus 引入“数据中心”范式：保持 token 就地，把所需专家按需异步 pull 到本地；通信模式由 Janus Task Queue 统一调度。框架通过收益比 R 在启动时为每个 MoE 块自动选择数据中心或专家中心，并配合信用缓冲、层级缓存、拓扑感知优先级和预取，最大化 NVLink / PCIe / RDMA 带宽利用。

#### 创新点
- 异步 pull-based 调度：Janus Task Queue + 信用缓冲区，实现“拉一次算一次”的流水式计算通信重叠。
- 层级 & 拓扑感知调度：机内缓存复用、错开顺序 NVLink 拉取、PCIe-switch 感知复制，消除冗余流量并均衡链路负载。

#### Takeaways
当专家参数体积远小于路由 token 激活量时，数据中心范式能大幅降低跨机通信。异步＋分层调度可将计算与通信深度重叠，并充分利用机内高速互连。



## 2025-6-3
### Zhiwei Liu, Xin Zhang, Kailai Yang, Qianqian Xie, Jimin Huang, and Sophia Ananiadou. 2025. FMDLlama: Financial Misinformation Detection Based on Large Language Models. In Companion Proceedings of the ACM on Web Conference 2025 (WWW '25). Association for Computing Machinery, New York, NY, USA, 1153–1157. https://doi.org/10.1145/3701716.3715599
汇报人：闵少杰

#### 主要内容

本文首次提出了面向金融领域的虚假信息检测大模型系统FMDLlama。研究背景：金融信息的准确性直接影响市场稳定与投资决策，因此金融虚假信息的自动检测具有实践价值。然而，目前主流方法多为传统深度学习模型，尚未充分发挥大语言模型的潜力。作者通过构建专门的金融虚假信息多任务指令数据集（FMDID），以及配套的评估基准（FMD-B），首次实现了金融领域特定大模型的微调与评测。实验结果表明，FMDLlama显著超过现有开源LLMs及OpenAI闭源模型，尤其在长文本理解与推理生成任务中表现突出，展现了领域专属指令微调的优越性。


#### 创新点
1. 专属金融虚假信息指令数据集（FMDID）的构建：作者从FinFact和FinGuard两个数据源出发，设计任务模板并转换为指令数据，首创适用于LLM微调的多任务指令数据集，涵盖判断新闻真假及生成理由两个任务类型，为后续模型训练与扩展提供基础。
2. FMDLlama模型研发与多任务训练策略：在Llama2和Llama3.1基础上，构建了FMDLlama2与FMDLlama3，通过多任务指令微调实现分类与解释任务统一训练，展现了领域微调策略在理解长文本、推理逻辑上的显著提升。
3. 全面评估基准FMD-B发布：作者提出首个专用于金融领域的多任务大模型评估Baseline，该Baseline涵盖分类准确率、生成质量（ROUGE/BERTScore）等指标。实验表明：FMDLlama在FinFact复杂任务上取得领先成绩，在FinGuard简单分类中与RoBERTa等持平或更优，全面验证其适用性和优越性。

#### Takeaways
本文验证了在金融虚假信息检测任务中，领域专属指令微调的大语言模型具有明显优势。只需少量高质量的领域数据，即可显著提升模型对复杂金融文本的理解与逻辑推理能力。该研究为垂直领域（如金融、医疗、气候）的信息可信度评估提供了低成本、高性能的模型训练范例，也启发研究人员在未来领域特定的AI系统研发中，需要更加注重微调数据构建与评测体系完善，以实现模型的快速落地与规模化应用。


## 2025-6-16
### Nazzal, Mahmoud, Issa Khalil, Abdallah Khreishah, and NhatHai Phan. “PromSec: Prompt Optimization for Secure Generation of Functional Source Code with Large Language Models (LLMs).” In Proceedings of the 2024 on ACM SIGSAC Conference on Computer and Communications Security, pp. 2266–2280. 2024.
汇报人：焦骜

#### 主要内容
本文提出PromSec框架，以优化提示词生成安全且功能完整的源代码。作者指出当前主流大型语言模型（如GPT-3.5、GPT-4、Bard等）虽能生成高质量代码，但默认情况下常引入严重的安全漏洞（如CWE-78、CWE-89等），其根源在于训练数据中包含大量不安全的开源实践。PromSec通过将静态安全分析工具与图生成对抗网络（gGAN）结合，迭代性地调整提示词，从而引导LLM生成更安全的代码。其核心思想是使用gGAN在抽象语法树（AST）、控制流图（CFG）等代码图表示上施加语义保持但漏洞减少的变换，再由LLM基于改进后的代码反向推导新提示，形成一个闭环。在gGAN中，作者引入对比学习损失函数，以同时优化安全性（减少CWE数量）和功能一致性（图嵌入相似度）。实验表明，PromSec不仅大幅提升代码安全性，且在保留功能、减少查询次数、降低成本等方面优于已有方法，且对未见过的CWE类型、其他LLM模型及跨语言任务具有良好的迁移性。

#### 创新点
PromSec首次提出将安全性与功能性作为联合优化目标，通过gGAN+LLM的交替优化形成高效的prompt演化机制，并用对比学习解决“一函数多实现”的监督学习困难问题，打破了现有手工提示模板与黑盒优化的局限，显著提升了生成代码的安全可信度。

#### Takeaways
不能盲信大语言模型默认输出的代码，尤其是涉及系统调用、输入处理等安全敏感任务。提示词的设计在生成安全代码中起决定性作用，PromSec为此提供了可迁移、低成本、高性能的解决方案，凸显了图结构与对比学习在代码生成安全性保障中的巨大潜力。

## 2025-6-25

### Xuewu Jiao, Weibin Li, Xinxuan Wu, Wei Hu, Miao Li, Jiang Bian, Siming Dai, Xinsheng Luo, Mingqing Hu, Zhengjie Huang, Danlei Feng, Junchao Yang, Shikun Feng, Haoyi Xiong, Dianhai Yu, Shuanglong Li, Jingzhou He, Yanjun Ma, and Lin Liu. 2023. PGLBox: Multi-GPU Graph Learning Framework for Web-Scale Recommendation. In Proceedings of the 29th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD '23). Association for Computing Machinery, New York, NY, USA, 4262–4272. https://doi.org/10.1145/3580305.3599885
汇报人：杜浩然

#### 主要内容
PGLBox 是一个基于 PaddlePaddle（百度开源的深度学习框架） 的多 GPU 图学习框架，面向亿级节点、百亿级边的 Web 规模推荐场景。它通过三级分层存储（HBM、内存 MEM、SSD）管理图结构与稀疏嵌入，采用异步三阶段流水线（子图采样 → 拉取与更新嵌入 → GNN 训练）并行隐藏 I/O 与计算延迟，同时引入元路径切分的子图采样策略，以高效训练深度 GNN 模型。实验证明，在 8×A100 服务器上，PGLBox 在保证准确率的前提下，相较于百度自研 40 节点 MPI CPU 集群，可实现 14× 加速。

#### 创新点
1. 层次化存储设计：将高频邻居列表存于 HBM，稀疏嵌入置于 SSD，MEM 作为缓存桥接，平衡读写压力与存储带宽
2. 异步三阶段流水线与 Work-Stealing：子图采样、嵌入 I/O 与 GPU 训练并行调度，通过工作窃取机制最大化硬件资源利用
3. 改良 Fisher-Yates + 元路径切分采样：在保证随机性的同时，通过元路径分片降低单次采样峰值内存占用，支持更大图规模

#### Takeaways
将不同热点数据（邻居列表、稀疏嵌入）分别置于 HBM、DRAM 缓存和 SSD 上，并通过软件层做智能调度，能显著减轻 GPU 显存压力、平衡带宽与容量需求。PGLBox 从硬件（存储层次、互连拓扑）、软件（采样、调度）到算法（GNN 前向/反向）整体协同设计，展示了系统视角对极限性能优化的重要性。GPU 研究者在攻关单一算子性能时，也应关注端到端瓶颈、跨层次协作与调度策略。

## 2025-6-30

### Liu, Y., Liu, Y., Li, Z., Yao, R., Zhang, Y., and Wang, D. 2025. Modality interactive mixture-of-experts for fake news detection. Proceedings of the ACM on web conference 2025, Association for Computing Machinery, 5139–5150.
汇报人：闵少杰

#### 主要内容
本文针对社交媒体上的虚假新闻检测问题，提出了一种新的多模态检测框架：MIMoE-FND（Modality Interactive Mixture-of-Experts for Fake News Detection）。文章动机：传统方法主要通过融合文本与图像特征来检测虚假新闻，但往往忽略了文本与图像之间可能存在的对齐或冲突关系。MIMoE-FND通过引入模态交互建模机制，将文本与图像之间的关系划分为四种类型：AA（语义一致且预测一致）、AM（语义不一致但预测一致）、DA（语义一致但预测不一致）、DM（语义不一致且预测不一致），以更细致地刻画多模态虚假新闻的属性特征。模型通过一个分层的MoE网络，对不同模态交互类型分别设计专属“专家”模块，最终实现更准确的多模态虚假新闻检测。

#### 创新点
1. 首次引入“模态交互”概念，将文本与图像的关系建模为四种语义-预测交互类型，为多模态信息融合提供了新的视角。
2. 构建分层专家混合架构（Hierarchical MoE），使模型具备根据模态交互差异自适应选择融合路径的能力。
3. 在中英文三大真实数据集（Weibo、Weibo-21、GossipCop）上显著优于现有主流方法（如SAFE、BMR、FND-CLIP），展现了更强的鲁棒性与可解释性。

#### Takeaways
多模态虚假新闻检测的关键在于识别和应对文本与图像之间的复杂交互关系，MIMoE-FND通过结合语义对齐与单模态预测一致性，实现对不同模态交互场景的精细建模与动态路由，显著提升了检测的准确性与鲁棒性。该方法强调多模态数据“差异化融合”，为构建更加真实、可解释、面向实际应用的虚假新闻检测系统提供了新思路。