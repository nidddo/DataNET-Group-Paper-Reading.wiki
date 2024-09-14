## 2024.1.19

### Shuo Ji, Xiaodong Lu, Mingzhe Liu, Leilei Sun, Chuanren Liu, Bowen Du, and Hui Xiong. 2023. Community-based Dynamic Graph Learning for Popularity Prediction. (KDD '23)
介绍人：刘柯兵

#### 主要内容

背景提出：在线社交网络内容的流行度预测问题，包括网络内容的点击量、转发量，或者商品的浏览量，购买量等

挑战提出：本文指出现有的流行度预测问题存在三个挑战：1、有许多影响因素（对后文的motivation和challenge不是很strong）；2、item和user的特征应该是随着时间变化的；3、社交网络中有许多不确定因素，导致内容流行度呈现幂律分布，且容易受到影响而呈现随机性，不易被预测

方法提出：为了解决上述挑战，本文提出了基于动态图的社区探索与图学习框架，用于解决item和user随时间变化的问题，和node-level的图学习造成的全局信息缺失

方法设计：1、动态图构建：user和item随着交互的发生被添加到异构图中，动态图实质上是user和item交互的时间序列，每条边代表一个交互，拥有一个时间戳；2、动态图更新：每当发生一个新的交互，对涉及到的user和item节点表示更新包括交互发生时间、历史信息的节点表示；3、社区探索：以最新发生交互的节点为中心探索可能的社区，计算社区得分，与上一步的社区相比，选择top-k个作为最新一次更新后的社区；4、信息广播：将中心节点的更新表示广播到整个社区，由此完成全局信息的传递；5、预测，将得到的社区表示与社区中每个结点的表示拼接，作为节点表示，进行回归预测

问题定义：本文中对流行度的定义是item被交互的次数（网页被点击、商品被浏览、视频被播放）；本文中对流行度预测的定义是，利用起始时刻t0的信息，预测接下来一段时间Δt内item的流行度

#### Takeaways

本文创新点有二：动态图的构建方法与节点更新方法，包括了user和item的历史信息在内，以及节点发生交互的时序信息；社区探索与信息传递，实质上也是动态的，随交互的发生不断调整社区结构。另外本文的实验设计非常值得学习，设置了丰富的case study来印证本文提出的挑战的合理性与迫切性，使文章的方法与创新点更有支撑。


## 2024.2.7

### Zhankui He, Zhouhang Xie, Rahul Jha, Harald Steck, Dawen Liang, Yesu Feng, Bodhisattwa Prasad Majumder, Nathan Kallus, and Julian Mcauley. 2023. Large Language Models as Zero-Shot Conversational Recommenders. CIKM '23.
介绍人：文雯

#### 主要内容

在这项工作中，作者提出将大语言模型用作zero-shot对话推荐系统。然后在实验中对LLMs的推荐能力进行研究。作者把在这项研究中的详细贡献分成三个方面，数据、评估和分析。

- 背景：目前大模型在推荐领域的应用，都是把用户过去的行为（比如用户之前的点击） 作为输入，对话推荐场景中有更多的自然语言互动的情况没有被考虑。

- 数据：现有数据集的不足：现有数据集中的对话内容是由许多不同的人合作产生的，不是真实的、自然的对话，可能不能完全反映真实对话中的各种情境和动态。新数据集为Reddit上爬取的真实场景下的对话。

- 评估：
  - 定义：repeated item：之前出现在对话轮次中过；new item：未提到过的。
  - 指标：Recall@K度量了在给定K个推荐的情况下，有多少个真正的相关项目被模型正确地推荐出来。
  - 发现：1、在零-shot设置中，大语言模型超过微调过的CRS模型表现。2、GPT好于开源模型。3、LLM可能会生成超出数据集的物品名称，但很少产生虚构的推荐。

- 分析：
  - 模型知识分类：
把大模型能运用在CRS(conversation recommend system)中的知识分成两种：Collaborative knowledge协作知识、Content/context knowledge内容/上下文知识。
实验中将LLMs的协作知识定义为使用对话背景中提到的item来进行准确推荐的能力。
实验中将LLMs的内容/上下文知识定义为根据除了提到item之外的所有其他对话输入进行准确推荐的能力，例如上下文描述、提及的类型和导演名称。
  - 消融实验：
为了理解LLMs如何使用这两种类型的知识，给定原始的对话上下文S，作者使用以下三种不同的策略对S进行扰动，然后重新查询LLMs。
S0（原始）：使用原始的对话上下文。
S1（仅物品）：保留提到的物品，并删除对话上下文中的所有自然语言描述。
S2（已删除物品）：删除提到的物品，但保留对话上下文中的其他内容。
S3（物品随机）：将对话上下文中提到的物品替换为从该数据集的项目集I中均匀抽样的项目，以消除S2对句子语法结构的潜在影响。
  - 发现：4、LLMs主要依赖内容/上下文知识来进行推荐。5、基于GPT的LLMs拥有比现有的CRS更好的内容/上下文知识。6、LLMs在协作知识方面相对较弱，不如现有的CRS。7、Reddit提供比其他两个CRS数据集更丰富的内容/上下文信息。8、对于当前的模型，协作信息不足以提供令人满意的推荐。9、协作信息可能取决于数据集或平台。10、LLM的推荐受到了CRS中的流行度偏见的影响。11、LLM的推荐表现对地理区域很敏感。

#### Takeaways
从数据、评估、分析三个角度给出11个findings，定义了repeated item和new item，通过消融实验对比得到一系列发现。


## 2024.2.21

### Tsabary I, Eyal I. The gap game[C]//Proceedings of the 2018 ACM SIGSAC conference on Computer and Communications Security. 2018: 713-728.（CCS’18)
介绍人：刘柯兵

#### 主要内容

背景提出：

在较为流行的虚拟货币加密系统中，货币的交易被记录在区块链上。区块链由系统的一部分用户新增和维护，通过共识算法和加密技术确保记录数据的完整性、安全性和不可篡改。在新增区块时，区块链协议的共识算法起到作用。

工作量证明(proof of work)是常用的共识算法之一。基本原理是：当某个用户要新增区块时，需要利用区块头包含的信息（包括父区块哈希值、当前区块的Merkel根、版本号、时间戳、难度、随机值等）根据哈希算法生成一个检验值，并将其广播至区块链中的其它节点，由其它节点用户检验该值是否满足某个条件。当超过50%的用户认为该值满足条件，同意当前用户新增一个区块时，当前用户挖矿成功，可以用这个新的区块记录一部分交易，并收取相应的奖励。

POW的难度指一个用户挖矿所需的时间，时间越长，意味着用户挖矿所需的成本越高，难度越大。难度由协议具体设置，可以通过更改“难度”字段值控制新区块通过检验的时间。

挑战提出：

在当前的区块链POW协议中，用户常见的挖矿成本来源包括：固定成本（购置矿机硬件所需成本）和操作成本（打开矿机需要付出的电力、网络）；用户挖矿收益来源以固定收益为主，即挖出一个新块可以得到的货币比例，还有一部分是随时间积累的交易费。

Carlsten et al.在他们的工作中提出一个mining gap存在的猜想：用户挖到新矿的时间是服从指数分布的，这意味着用户何时打开矿机与她挖到矿的几率无关。因此，用户为了降低操作成本，可能会选择在较晚的时间打开矿机挖矿，进而导致系统中活跃算力比例降低，使得攻击者更易于掌握系统算力的51%以上，更容易攻击区块链系统。

因此，对mining gap的产生、性质和管理十分重要。本文将场景设置为在常见的虚拟货币区块链管理系统中（bitcoin、以太坊，使用POW共识算法，利润考虑固定收益和交易费收益，成本考虑操作成本和固定成本，区块大小有限），对mining gap进行分析。

方法提出：

考虑一个用户控制至少一台矿机，一台矿机只被一个用户控制的情况。本文首先验证了现有的用户打开矿机的策略导致的系统挖矿时间的分布。符合指数分布的叠加规律。

接着，对用户收益与时间进行拟合，得到线性的拟合表达式，定义EBRR = 固定收益/（时间*随时间增加的收益系数）。本文定性地设置了三种挖矿成本，分别是：低op，中op，高op，指操作成本与固定成本的比例高低。接下来对这两个参数进行gap分析。

存在gap的系统挖矿及收益的仿真计算：根据单个矿机挖矿时间的分布，推导出一个区块链系统中，i个用户，每人控制j个矿机的情况下系统挖矿时间的分布；再根据每个矿机理论上的成本和收益，得到每个用户挖矿的收益(utility i)，在不同的EBRR, op值情况下进行仿真，观察多个用户系统、不同用户大小的系统中gap的情况。

结论：

1、gap的存在是可以肯定的。为了减少operational expense，用户会选择一段时间后打开矿机，特别是当op较高、用户掌握的矿机比例较高，EBRR较小时。（EBRR小，说明固定收益不重要，随时间积累的收益重要，用户希望多积累一段时间再挖到矿）

2、op低，时间成本无，starttime早；EBRR高，基础激励高，strattime早；玩家相对实力低，starttime早

3、gap优化-系统中活跃矿工少-攻击者需要攻击的资源少-攻击成本低-系统安全性差，因此，需要找到一个不能晚于某个时间节点的gap值，由于op，EBRR，gap三者相互影响。本文在固定op或者EBRR的情况下，分别对另外两个变量的相互关系进行分析，给出了设置参考。

#### Takeaways

本文灵活利用了指数分布的性质和计算方法，为场景设置、参数分析和仿真计算提供了可靠的简洁的理论参考。

## 2024.3.11

### Liu, Y., Tan, Z., Wang, H., Feng, S., Zheng, Q., & Luo, M. (2023, July). BotMoE: Twitter Bot Detection with Community-Aware Mixtures of Modal-Specific Experts. (SIGIR'23).
介绍人：文雯

#### 主要内容
针对目前社交机器人检测领域存在的特征操纵行为和机器人处于多样化社区的问题背景，提出了BotMoE模型，集成了社区感知和专家混合部分，又通过泛化研究、数据效率研究、消融试验等验证了方法的有效性。

- Framework:将数据分成metadata,text,graph三个模态，分别编码之后，进入对应的专家混合体处理，每个MoE包含n个expert，每个expert负责分析一个特定的Twitter社区，处理得到的三个矩阵，最后通过一个专家融合层整合这三种信息源，评估不同模态之间的信息一致性，并对Twitter用户进行分类。
  - graph encoder:采用了图神经网络RGCN，使用消息传递机制模拟用户之间的互动(AGGREGATE和UPDATE函数)。
  - textual encoder:用预训练语言模型的RoBERTa和T5作为编码器。
  - metadata encoder:考虑了5个数值特征（关注者数量、关注数、状态数、活跃天数、屏幕名长度）和3个分类元数据特征（是否受保护、是否验证、默认头像），进行z-score标准化。
  - community-aware MoE layer:来自元数据、文本和图模态的用户表示首先被送入一个门控网络G。使用KeepTopK函数，根据输入特征x选择最高的k个门控值。然后输入一个两层的MLP。
  - expert fusion layer:使用multihead transformer encoder把三个模态的用户表示结合起来实现模态交互，并评估了图、文本、元数据表示的一致性。
  - training:交叉熵函数、L2正则化、BL平衡损失。
$Loss = -\sum_{i \in Y} t_i \log y_i + \lambda_1 \sum_{\omega \in \theta} \omega^2 + \lambda_2 \sum_{i \in Y} \sum_{\text{mod} \in \{g, t, m\}} BL(x^\text{mod}_i)$
- Evaluation
  - main result:在三个数据集(C-15,TwiBot-20,Twibot-22)上取得了最好的效果(accuracy,f1-score)。
  - feature manipulation study:在TwiBot-20的测试集中用真实用户的特征替换机器人的特征(10%-100%)，BotMoE和RGT的性能下降最少。
  - user community study:用T-SNE可视化社区分配结果。
  - generalization study:使用TwiBot-22基准中的10个子社区来评估BotMoE检测未见社区中机器人的泛化能力，将这些用户社区视为不同的数据折，并检查当在第i个折上训练并在第j个折上测试时BotMoE和baseline模型的准确率。
  - data efficiency study:随机选择TwiBot-20上10%-100%的数据进行训练，结果显示对于边或标签，从100%的数据到仅提供10%的数据，F1分数的下降保持在2%以内。
  - ablation study:从community-aware(replace MoE with MLP | fully activated MoE | w/o MoE),modality和modality fusion(mean pooling | max pooling | min pooling | MLP)三个类别进行消融试验。

#### Takeaways
在构造模型时使用了分而治之的思想，模型验证非常全面，通过混淆矩阵和T-SNE做的泛化实验和社区分布的可视化非常美观。

## 2024.3.18

### Yang, Xuan, Yang Yang, Jintao Su, Yifei Sun, Zhongyao Wang, Shen Fan, Jun Zhang, and Jingmin Chen. 2022. “Who’s Next: Rising Star Prediction via Diffusion of User Interest in Social Networks.” IEEE Transactions on Knowledge and Data Engineering, 1–1.
介绍人：黄妮朵

#### 主要内容

- 本文定义了一种新的预测问题：Rising Star Prediction Problem，旨在识别未来可能成为畅销品的潜在商品。

- Problem Challenges
    - Rising Star预测对于不公平推荐、供需平衡和合理分配营销资源等各种目的都很重要。
    - 由于销售趋势的波动性和外部事件的偶然性，现有的销售预测方法无法有效预测rising star。

- Problem Tackling 
    - 本文提出了一种名为 RiseNet 的新框架，它结合了用户兴趣在社交网络中的扩散来预测新星。
    - RiseNet 使用一种耦合机制来捕捉物品和用户兴趣之间的动态相互作用，并使用一种专门设计的基于图神经网络（GNN）的框架来量化用户兴趣。

- 通过在淘宝网的大规模真实数据集上进行实验，证明了所提出的框架的有效性。

#### Takeaways

文章方法较为简单，同时模型效果表现较差。胜在问题定义清晰、文章组织结构呼应，同时在设计模型结构前，用定量分析的方法证明结构设计的有效性。

## 2024.3.25

### Ribeiro L F R, Saverese P H P, Figueiredo D R. struc2vec: Learning node representations from structural identity. KDD'17
介绍人：刘柯兵

#### 主要内容

本文提出了一种基于节点图结构等效性的节点表征学习方法。

在图学习中，节点的功能（node function）可以从多个角度定义，具有相同功能的节点，在潜在的特征空间的表示应该更加接近。原有的节点功能定义包括：节点特征、边特征。最近有工作考虑从节点结构的特征出发，研究结构等效性定义的节点功能等效性。

已经存在的部分工作中，未考虑结构等效性的文章，不能抓住图节点结构的特征，已经存在的研究节点结构等效性的文章存在对节点结构相似性定义僵硬、没有明确定义等问题。因此，本文挑战/贡献在于：提出了一种定义节点结构相似性的层次方法，并基于此给出寻找节点结构相似性邻域的方法，再使用skip-gram，从邻域中学习节点表示

无监督的图节点聚类实验和有监督的分类实验均验证了本文提出方法的有效性和可扩展性。


#### Takeaways

文章是硬核的算法类文章。核心亮点有：1、问题发掘独到。对节点结构相似性的缺陷考察准确；2、算法优越。层次地定义了节点结构的相似性，效果较好；3、实验部分优秀。首先对比实验选择很合理，本文正解决了对比实验模型不能解决的问题，其次实验设计很完善，无监督与有监督分别说明了struc2vec不同角度的优越性。

## 2024.4.8

### Liu, F., Yang, C., Li, Z., Gong, D., Ma, R., & Liu, F. (2023). Accou2vec: A Social Bot Detection Model Based on Community Walk. IEEE Transactions on Dependable and Secure Computing.
介绍人：文雯

#### 主要内容
Accou2vec框架：
第一步：DANMF算法从输入的社交图中提取出一定数量的社区，将一个大图分割成多个子图，以增强社交网络中子图的同质性。
第二步：用社区漫游描述一个社区中特定节点受到该社区内外节点的影响。根据社区漫游规则生成漫游序列，输入到图嵌入模型中学习节点的表示。
第三步：使用传统的机器学习分类器来预测节点的标签。

DANMF通过最小化两个目标来进行学习和分解：

<img width="268" alt="image" src="https://github.com/nidddo/DataNET-Group-Paper-Reading/assets/96348082/b1e9d25b-9e62-492d-beaf-ef3674960fab">

解码器的目标是通过还原原始邻接矩阵A来学习社区的结构。最小化原始邻接矩阵A和通过非负矩阵分解重构的邻接矩阵之间的差异。这个过程帮助模型捕获社区内部的节点如何相互连接，即社区的内部结构。

<img width="283" alt="image" src="https://github.com/nidddo/DataNET-Group-Paper-Reading/assets/96348082/2647542f-8148-46a3-a8c7-fc8e60f902b9">

编码器目标，模型试图找到一个较低维度的表示，这个表示能够保留原始图中节点的邻接关系，尝试保持网络中节点的社区结构特征。

社区漫游规则：基于当前节点的前一个节点与潜在下一个节点之间的距离
- 如果下一个节点是前一个节点（即节点后退一步），则使用参数p（返回参数）来控制跳转概率，概率为 1/p​。
- 如果下一个节点是当前节点的直接邻居且也是前一个节点的邻居（即两节点在图中相邻），则概率为1（广度优先搜索）。
- 如果下一个节点是当前节点的邻居但不是前一个节点的邻居，使用参数q（进出参数）控制跳转概率，概率为 1/q（深度优先搜索）。
- 如果目标节点位于不同的社区，跳转概率则包含一个惩罚项，这个惩罚项是
$\frac{1}{|Ck(V)|+|Ck(E)|}$
，其中|Ck(V)|和|Ck(E)|分别是目标社区的节点数和边数。

#### Takeaways
贡献其一是使用DANMF社区检测算法，其二是使用社区漫游规则。本来以为是类似struc2vec的工作，但是比较难理解，引用量也不高。

## 2024.4.15

### Hou, Z., Liu, X., Cen, Y., Dong, Y., Yang, H., Wang, C., & Tang, J. (2022). GraphMAE: Self-Supervised Masked Graph Autoencoders. Proceedings of the 28th ACM SIGKDD Conference on Knowledge Discovery and Data Mining, 594–604.

介绍人：黄妮朵

#### 主要内容

文章关注自监督图神经网络方向的发展，自监督方法分为生成式方法与对比式方法，虽然生成式方法在NLP（BERT），CV（MAE）领域已经取得非常好的进展，目前图上的自监督学习，特别是node/graph classification任务，仍然以对比式方法为主。文章首先通过文献review总结了限制GAE（即图上的生成式方法）发展的dilemma，并针对其提出一系列改进方法，并提出改良的GAE模型GraphMAE，文章在三种下游任务中证明了GraphMAE对效果提升的有效性。

**Dilemmas & Improvements**
- 目前的图生成式模型往往以link重构为自监督任务训练目标，使得之前的GAE模型往往具有较好的图拓扑结构理解能力，但对节点的特征信息缺乏理解。->将生成目标更换为节点特征信息，通过重建节点特征信息的学习训练模型理解能力。
- 目前的以特征重构为目标的GAE没有关注到节点特征维度往往<<EMBEDDING维度这一特征，容易陷入平凡解。-> 使用[MASK]+[DEMASK] token进行特征丢弃，要求模型以[MASK]节点的邻居信息进行特征重建。
- MSE指标过于敏感，在训练中最小化到接近零或者很难优化，可能不足以进行有意义的特征重建 -> 使用余弦误差代替，并引入缩放因子，以适应不同的数据集，以不同难度进行特征重建。
- GAE使用MLP作为decoder，而图节点特征往往是连续变化的，MLP的能力不足 -> 使用GNN代替。

文章在节点分类、图分类、以及迁移学习三个下游任务以及多个真实数据集证明了GraphMAE的有效性。

#### Takeaways

经典GNN结构，图自编码器的重要工作，在大模型时代之前的Graph研究热点，唐杰组代表文章之一，2年citation近300.

## 2024.4.22

### Ye F, Chen C, Zheng Z. Deep autoencoder-like nonnegative matrix factorization for community detection[C]//Proceedings of the CIKM'18.

介绍人：刘柯兵

#### 主要内容

背景部分介绍了社区检测的重要性和主要应用场景及意义，简略介绍了目前社区检测研究的发展状况，目前社区检测主要分为两大类方法：基于社区检测指标的目标优化和基于非负矩阵分解（NMF)的社区检测与图重构方法；

提出了基于社区检测指标和基于NMF方法分别的劣势，并着重强调浅层NMF不适用于现实生活复杂网络的社区检测问题。基于此提出了收到深度学习自编码器启发的深度自编码类非负矩阵分解的社区检测方法：DANMF。

DANMF包括：自动编码器与解码器，DANMF首先基于NMF的分解逻辑A =UV 将原始图的邻接矩阵A分解为社区描述矩阵U和节点从属关系矩阵V；自动编码器负责实现V = UTA，解码器负责通过A = UV实现图重构，并将社区映射损失函数和图重构损失共同整合到损失函数中用于优化，从而实现模型的自动编码能力。其中，DANMF与NMF的最主要区别还在于：将NMF中的映射矩阵U分解为多个矩阵，通过多层矩阵分解，提取原始图在不同粒度上的社区结构及其隐藏特征，从而更好地解决现实生活复杂网络中的社区检测问题

#### Takeaways

针对复杂网络具体情况，在NMF基础模型上进行巧妙设计，有事半功倍的效果；针对模型设计的损失函数提出合理的参数更新近似计算方式，降低模型的复杂度，保证其可扩展性。

## 2024.5.6

### Fazil M, Sah A K, Abulaish M. Deepsbd: a deep neural network model with attention mechanism for socialbot detection[J]. IEEE Transactions on Information Forensics and Security, 2021, 16: 4211-4223.

介绍人：杜浩然

#### 主要内容
随着技术的成熟，botherder会调整社交机器人的行为以绕过潜在的检测方法。在现有文献中，基于监督机器学习的方法是最受欢迎的，同时还有基于图划分和基于行为和时间建模的检测方法，但上述方法均存在一定的局限性，且容易被bot绕过检测机制，本文提出了一个BiLSTM、CNN和基于注意力的深度神经网络模型DeepSBD，用于分析用户，以检测OSN上的社交机器人。基于深度学习的方法，联合用户个人信息、时间、活动和内容信息来建模用户的行为表示。

__Contributions__
- DeepSBD使用个人信息、时间、活动和内容信息对用户行为进行联合建模，模型的输入信息更全面。
- 使用了CNN和BiLSTM的具有注意力机制的建模方法，结合上下文对推文进行分析。
- 探索最常用的数据平衡方法SMOTE，验证DeepSBD在不平衡数据集的有效性。

DeepSBD使用CNN和BiLSTM架构联合建模用户行为。它将配置文件、时间和活动信息建模为序列，并将其馈送到两层堆叠的BiLSTM，而内容信息则提供给深度CNN。DeepSBD通过五个真实的数据集进行评估，与现有最先进的深度学习、特征工程和基于行为建模的方法相比，其表现更好。

#### Takeaways

本篇文章对于建模的过程解释较为详细，并使用大量篇幅讲述实验部分，分为对比实验、样本比例、消融实验、训练时间等对比了DeepSBD相较其他模型的优势所在，整篇文章的可读性较强，有值得学习借鉴的地方。

## 2024.5.27

### Wang X, Zhu M, Bo D, et al. Am-gcn: Adaptive multi-channel graph convolutional networks[C]//Proceedings of the 26th ACM SIGKDD International conference on knowledge discovery & data mining. 2020: 1243-1253.

介绍人：杜浩然

#### 主要内容
图卷积网络在处理各种图和网络数据的分析任务中得到了广泛的应用，但最近的一些研究提出了GCNs能否在信息丰富的复杂图中最优地集成节点特征和拓扑结构的问题。本文首先提出了两种情况下GCNs无法胜任的任务，之后顺势提出了一种用于半监督分类的自适应多通道图卷积网络(AM-GCN)，其核心思想是同时从节点特征、拓扑结构和它们的组合中提取特定的和共同的嵌入信息，并使用注意机制来学习嵌入信息的自适应重要性权重。

__Contributions__
- 发现了GCNs的不足之处，在拓扑结构和节点特征不对应的情况下会出现正确率很低的情况。
- AM-GCN使用了单独卷积和共同卷积的机制，并通过注意力机制调节权重，适应多种任务情况。
- 同各种比较经典的模型进行了对比，在绝大多数情况都是最优的模型。

#### Takeaways

这篇文章的整个模型论述都比较清晰，是一篇较为易懂的论文，在阅读完后我大概有三个方面的启发：
- 图结构的设计在图学习和图分析中十分重要，图的拓扑结构一定要选择的既不繁琐也不缺漏，否则会引入大量噪声。
- 图结构的预处理，对于节点的特征和边的信息是否需要进行sample或者聚合等工作。
- 拓扑结构和节点特征（本文使用knn代替了节点特征）一定程度上会相互影响，有时候执着于顾全二者信息也许会负优化模型。

## 2024.6.3

### Chris Hays, Zachary Schutzman, Manish Raghavan, Erin Walk, and Philipp Zimmer. Simplistic Collection and Labeling Practices Limit the Utility of Benchmark Datasets for Twitter Bot Detection. Proc. of WWW, 2023.

介绍人：文雯

#### 主要内容
本文通过实验论证了当前bot detection相关的benchmark数据集的局限性。文章有三个发现（贡献）：
- 即使仅使用少量特征和浅层决策树，也能在不同的数据集上达到不错的检测效果
- 单个数据集提供的信息不能泛化到其他数据集
- 对于一些特定类型的机器人账户，简单的决策规则就可以识别出给定机器人来自哪个数据集

#### Takeaways
- 第一次在bot detection的文章中看到对benign bot的定义. “Some bots are benign and serve content which is entertaining or directly enhances the accessibility of the site (e.g., by providing captions for otherwise uncaptioned videos on a platform)“
- 文章给出了关于acc和f1的局限性说明，并且选择了新的指标bal.acc. "When a dataset is not balanced between classes, the accuracy may be misleading since a naive model can achieve a high accuracy by always predicting the majority class." "The F1 score does not incorporate the number of true negatives, i.e., humans correctly labeled as humans, which is potentially misleading in contexts where bots outnumber humans."


## 2024.6.10

### D. Eckles, E. Mossel, M. A. Rahimian, and S. Sen, “Long ties accelerate noisy threshold-based contagions,” *Nat Hum Behav*, pp. 1–8, Apr. 2024, doi: [[10.1038/s41562-024-01865-0](https://doi.org/10.1038/s41562-024-01865-0)].


介绍人：闵少杰

#### 主要内容


文章探讨了网络结构如何影响信息传播，特别是，对于threshold-based模型，低于阈值的噪声(noisy)以及长连接(long ties)对传播速率产生的影响。虽然以往的研究认为高度聚集的网络有利于提升传播效率，但作者指出，长连接可以加速threshold-based的信息传播，同时，传播速率的变化趋势在不同的噪声参数下表现出明显的差异。

**Dilemmas & Improvements**


- **网络拓扑结构的影响**：以往认为高度聚集的网络有利于信息的传播，但作者指出，长连接（常常代表着降低网络聚集系数）同样可以提升传播速率。文章证明了不同类型的长连接都具有相同的效果。
- **噪声的引入**：noisy threshold-based模型允许在未达到严格阈值时以小概率传播，作者发现，仅对噪声参数引入微小的改变，就会使得传播速率表现出截然不同的变化趋势。
- 信息传播速率上界推导：作者对多个union random graphs在2-complex contagion背景下的传播速率进行了数学建模和理论推导。

#### Takeaways


这篇文章揭示了长连接对信息传播速率的提升有促进作用，这种结论并不完全与以往研究的观点相符 -- 过往研究认为高聚集系数网络意味着更快的信息传播，而将短连接重连为长连接常常会导致降低网络整体的聚集系数。作者对问题的探讨并不是建立在应用“很厉害的模型”的基础上的，反而，并没有使用高超的算法或者新颖的模型，而是通过建模分析、严谨的数学推导，从多个角度对"noisy threshold-based”以及"long ties”进行了足够深入的讨论，并得出了令读者眼前一亮而又同时足够具有说服力的观点。

## 2024.6.24

### Chen T, Guestrin C. Xgboost: A scalable tree boosting system[C]//Proceedings of the 22nd acm sigkdd international conference on knowledge discovery and data mining. 2016: 785-794.

介绍人：杜浩然

#### 主要内容
提升树是一种高效且被广泛使用的机器学习方法。本文描述了一个可扩展的端对端的提升树系统，叫做XGBoost，该系统被数据科学家广泛使用，在许多机器学习任务中取得了显著效果。针对稀疏数据，提出一种新的稀疏数据感知算法。文中也提出了分布式加权分位数草图来近似实现树模型的学习。文章还特别陈述了缓存访问模式、数据压缩和分片的见解以构建可扩展的提升树系统。通过结合这些知识，XGBoost可以使用比现有系统少得多的资源就能够扩展数十亿的实例。

__Contributions__
- 设计并构建了一个高度扩展的端对端的提升树系统
- 提出了一个用于高效运算的理论上正确的加权分位数草图
- 为并行树模型学习提出了一种新颖的稀疏感知算法
- 提出了一种有效的缓存感知块结构用于树模型的核外学习

#### Takeaways

XGBoost是一种基于boosting增强策略的加法模型，训练时使用前项分布算法贪婪地学习一棵 cart树拟合前t-1棵树的预测值与真实值之间的残差。使用二阶泰勒展开，目标函数加入正则化项、支持并行以及默认缺失值处理等优化。XGBoost的核心原理：如何构建目标函数–>如何优化目标函数–>如何引入树结构到目标函数–>如何找到最优的树结构，通过稀疏性感知算法和用于近似学习的理论上合理的加权分位数草图算法，XGBoost能够使用最少量的资源解决大规模的实际问题。

## 2024.7.1

### Huang, H., Tian, H., Zheng, X., Zhang, X., Zeng, D. D., & Wang, F. Y. (2024). CGNN: A Compatibility-Aware Graph Neural Network for Social Media Bot Detection. IEEE Transactions on Computational Social Systems.

介绍人：文雯

#### 主要内容
背景：当前基于GNN的方法难以捕捉社交媒体环境中多样化的邻居偏好，在性能和效率上都存在局限。

本文介绍了一种兼容性感知的图神经网络（CGNN），用于社交机器人的检测。CGNN包括一个高效的特征处理模块，和一个轻量级的兼容性感知GNN编码器，该编码器通过模拟异质兼容性函数来增强模型描述异质邻居关系的能力。

edge category prototype network (ECPN)：学习嵌入向量来表征兼容性，对边的类型进行分类以及决定消息传递的权重

message aggregation network (MAN)：从邻居节点收集信息并更新节点表示

#### Takeaways
从pairwise-Markov random field的兼容性概念中获得启发，用于bot detection.


## 2024.7.8


### M. Wolfowicz, G. M. Campedelli, A. Seaward, and P. Gill, “Arrests and convictions but not sentence length deter terrorism in 28 European Union member states,” *Nat Hum Behav*, pp. 1–12, Sep. 2023, doi: [10.1038/s41562-023-01695-6](https://doi.org/10.1038/s41562-023-01695-6).


介绍人：闵少杰

#### 主要内容


文章探讨了欧洲28个国家在法律实践中“逮捕、定罪、以及定刑”等行为对“恐怖袭击”的影响。文章通过Generalized Method of Moments (GMM) dynamic panel data analysis的方法，将“逮捕、定罪、以及定刑”行为建模为内源性变量，在定量分析这三个变量与“恐怖袭击”关系的同时，也量化了其他的潜在变量对“恐怖袭击”的影响。此外，文章还通过Meta-Analysis的方式论证了文章发现与前人的研究结果相吻合。

**Dilemmas & Improvements**


- 研究对象：先前研究大多选择单一变量(single counterterrorism policy)对恐怖袭击进行分析，本研究基于多变量（“逮捕、定罪、以及定刑”）对欧洲恐袭进行建模；
- 对误差的理解：大多数研究将误差作为参数学习的评判标准，并不会考虑自变量和误差之间的关系。本研究将自变量设计为内生性变量，运用GMM对变量和误差进行了的整体分析。
- DataSource的选择：恐怖袭击的研究大多数基于GTD数据集（Global Terrorism Database)，而GTD的恐怖袭击数据虽然经过一定的筛选，但是在语义信息上不够明确。

#### Takeaways


通常在解决回归问题的过程中，我们习惯将误差作为参数学习的评判标准，尝试在解空间中寻找最小化误差的最优解，并不会考虑自变量和误差之间的内在关系（i.e., $Cov(X,\mu)$）。而文章考虑了自变量，即“逮捕、定罪、以及定刑”，与误差之间的关系。例如，“逮捕”这个自变量(X)背后可能存在隐藏的潜在变量(Z)，而这个潜在变量与误差无关，仅与自变量有关（i.e., $Cov(X, \mu) \ne 0, Cov(Z, X) \ne 0, Cov(Z, \mu) = 0$），其中，潜在变量Z通过自变量X的差分实现。这个方法（GMM）也是经济学中研究因果关系的常用方法。GMM的思想为数据分析在做回归任务时提供了思路，当回归任务的误差较大或者难以收敛时，我们可以通过潜在变量(Z)考虑误差和自变量之间的关系，并且并不需要对Z的语义赋予解释。

## 2024.7.22

### Shi D, Shang F, Chen B, et al. Local dominance unveils clusters in networks[J]. Communications Physics, 2024, 7(1): 170.
介绍人：杜浩然

#### 主要内容
社团检测（Community Detection）是网络科学中的一个关键任务，旨在找出网络中的集群，通过识别和划分网络中的节点，使得相同社团内的节点之间存在较为密集的连接，而不同社团之间的连接相对较少。发表在 Nature 子刊 Communications Physics 上的一项最新研究提出一种新的社团检测算法——局域搜索算法（Local Search）。该方法在多个标准基准测试中表现优异，尤其是在检测社团层次结构方面。与传统的社团检测方法相比，LS算法在保持高准确性的同时，显著提高了效率，例如在三十万节点、一百万条连边的大规模PubMed网络上速度比现有经典的最快算法Louvain快近五倍。

__Steps__
- 计算每个节点的度值（这里是为了计算节点的影响力，完全可以使用其他网络中心性指标或者节点的属性值）
- 构建局域优势关系
- 识别局域领导者（Local Leader）
- 局域广度优先搜索（Local Breadth-First Searching，LBFS）
- 确定社团中心、分配社团成员

#### Takeaways

尽管LS算法最初是为网络社团检测设计的，但其基于局域优势的概念同样适用于向量数据的聚类分析。在处理高维向量数据时，传统的聚类方法可能会遇到挑战，如维度灾难或对全局结构的依赖。LS算法这种基于局域信息的聚类方法，可能有助于克服这些挑战。LS算法还展现出了良好的鲁棒性。即使在网络结构受到随机噪声干扰或数据缺失的情况下，它依然能够准确地识别出社团结构。这一点在实际应用中尤为重要，因为现实网络往往充满了不确定性和不完整性。后续将会把LS算法集成进入EG平台。

## 2024.7.30

### Xiangguo Sun, Hong Cheng, Jia Li, Bo Liu, and Jihong Guan. 2023. All in One: Multi-Task Prompting for Graph Neural Networks. In Proceedings of the 29th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD '23).

介绍人：文雯

#### 主要内容
希望将NLP的prompt技术运用到图神经网络当中。prompt有三要素：prompt token（和输入单词/点向量相同格式的向量化prompt信息）; token structure（如何解决图神经中不同token之间的非线性连接形式）; inserting pattern（需要找地方将prompt添加到输入数据中）。

文章提出的prompt图的插入模式:

<img width="297" alt="image" src="https://github.com/user-attachments/assets/c2b74931-dd0b-4e6f-a0bf-661ca8530e5e">

本工作中error bound可以控制得更好，就代表可以更灵活的转换以适应更多样的预训练策略。

#### Takeaways
这个工作从NLP的prompt中获得启发，统一了图神经网络的prompt格式，将节点层面和边层面的任务reformulate到图层面，运用元学习技术形成稳定的prompt，并通过全面的实验验证有效性。


## 2024.8.5


### Yuqing Kong, Yunqi Li, Yubo Zhang, Zhihuan Huang, and Jinzhao Wu. 2024. Eliciting thinking hierarchy without a prior. In Proceedings of the 36th International Conference on Neural Information Processing Systems (NIPS '22). Curran Associates Inc., Red Hook, NY, USA, Article 969, 13329–13341.


介绍人：闵少杰

#### 主要内容


文章是北大前沿计算研究中心孔雨晴老师关于“人脑思维模式等级制度”的研究。文章假设人类大脑在进行逻辑思考时会调用多个“思维模式（Oracles)”，而不同思维模式具有等级制度的特点，即对于一组思维模式 $\{ O_1, O_2, \cdots, O_k \}$ ，有能力调用思维模式 $O_j$ 的个体一定可以调用 $O_r, r\le j$ ，而最大能力只能调用思维模式 $O_j$ 的个体无法调用 $O_r, r\ge j$。为了验证该假设，作者设计了一个“关于同一问题的回答-预测”矩阵，通过对该矩阵使用同余三角化分解，成功提取了思维模式等级制度 $\{ O_1, O_2, \cdots, O_k \}$。

**Dilemmas & Improvements**


- 该文章对人脑思考问题的思维过程进行了建模，并通过问卷的形式对四个问题进行了“关于同一问题的回答-预测”矩阵的构建，以此为实验基础，对于“人脑思维模式等级制度”的假设进行了分析和验证。
- 根据该问题的矩阵分解特性，作者提出了Non-negative Congruence Triangularization (NCT)对形如 $M \to W^T \Lambda W$的分解问题提出了分解策略。

#### Takeaways


这篇文章是我比较感兴趣的研究内容，即，针对社会问题进行建模，并提出针对性的分析方法论。我收获最大的是作者叙述角度，以及如何把一个新的概念和分析对象无偏的转达给读者。

### 相关文章 Takeaways：Caucheteux, C., Gramfort, A., and King, J.-R. 2023. Evidence of a predictive coding hierarchy in the human brain listening to speech. Nature Human Behaviour.

- 该文章通过fMRI成像分析对人说话过程中的“大脑结构层次等级制度”进行了建模分析，发现不同的生理结构对应这不同复杂等级的语言行为，可以认为从生理结构的角度为上述文章提供了支撑。
- 文章将(1).人脑在说话过程中生理结构的活动；和(2).GPT-2在生成语言(NLP Prediction task)的过程中激活层的活动进行了对比。发现了两者之间具有相似之处。



## 2024.9.9


### Zexi Huang, Arlei Silva, and Ambuj Singh. 2021. A Broader Picture of Random-walk Based Graph Embedding. In Proceedings of the 27th ACM SIGKDD Conference on Knowledge Discovery & Data Mining (KDD '21). Association for Computing Machinery, New York, NY, USA, 685–695. https://doi.org/10.1145/3447548.3467300

介绍人：文雯

#### 主要内容
这篇文章可以看成对于基于随机游走的图嵌入问题的一个综述。作者将图嵌入的过程拆解成三个部分：随机游走过程->相似性函数计算->嵌入算法。

- 随机游走过程可以看成一个马尔可夫链。在标准的随机游走过程中，转移概率和边的权重是成比例的。

- 文章中提到了两种基于随机游走的相似性函数：点互信息和自协方差。

- 嵌入算法包括矩阵分解和采样。

#### 文章贡献：

- 提出了一种基于随机游走的图嵌入的统一视角。
- 展示了如何将自协方差作为相似性函数应用于创建新的嵌入。
- 阐明了如何利用随机游走相似性的多尺度特性，进一步优化嵌入性能。
- 对该框架进行了广泛的实验评估，在各种下游任务中验证其效果，并提供了理论上的解释以支持实验结果。

#### Takeaways
对随机游走的方法有了一个大致且全面的了解，在读论文的过程中也引发了如果任务只需要节点本身的属性，图嵌入是无意义的思考。
