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

### Zhankui He, Zhouhang Xie, Rahul Jha, Harald Steck, Dawen Liang, Yesu Feng, Bodhisattwa Prasad Majumder, Nathan Kallus, and Julian Mcauley. 2023. Large Language Models as Zero-Shot Conversational Recommenders. In Proceedings of the 32nd ACM International Conference on Information and Knowledge Management (CIKM '23). Association for Computing Machinery, New York, NY, USA, 720–730. https://doi.org/10.1145/3583780.3614949
介绍人：文雯

#### 主要内容

在这项工作中，作者提出将大语言模型用作zero-shot对话推荐系统。然后在实验中对LLMs的推荐能力进行研究。作者把在这项研究中的详细贡献分成三个方面，数据、评估和分析。

- 背景：目前大模型在推荐领域的应用，都是把用户过去的行为（比如用户之前的点击） 作为输入，对话推荐场景中有更多的自然语言互动的情况没有被考虑。

- 数据：现有数据集的不足：现有数据集中的对话内容是由许多不同的人合作产生的，不是真实的、自然的对话，可能不能完全反映真实对话中的各种情境和动态。新数据集为Reddit上爬取的真实场景下的对话。

- 评估：
定义：repeated item：之前出现在对话轮次中过；new item：未提到过的。

指标：Recall@K度量了在给定K个推荐的情况下，有多少个真正的相关项目被模型正确地推荐出来。

发现：1、在零-shot设置中，大语言模型超过微调过的CRS模型表现。2、GPT好于开源模型。3、LLM可能会生成超出数据集的物品名称，但很少产生虚构的推荐。

- 分析：

  - 模型知识分类：
把大模型能运用在CRS(conversation recommend system)中的知识分成两种：Collaborative knowledge协作知识、Content/context knowledge内容/上下文知识。
实验中将LLMs的协作知识定义为使用对话背景中提到的item来进行准确推荐的能力。
实验中将LLMs的内容/上下文知识定义为根据除了提到item之外的所有其他对话输入进行准确推荐的能力，例如上下文描述、提及的类型和导演名称。

  - 消融实验：
为了理解LLMs如何使用这两种类型的知识，给定原始的对话上下文S，作者使用以下三种不同的策略对S进行扰动，然后重新查询LLMs。

• S0（原始）：使用原始的对话上下文。

• S1（仅物品）：保留提到的物品，并删除对话上下文中的所有自然语言描述。

• S2（已删除物品）：删除提到的物品，但保留对话上下文中的其他内容。

• S3（物品随机）：将对话上下文中提到的物品替换为从该数据集的项目集I中均匀抽样的项目，以消除S2对句子语法结构的潜在影响。
  - 发现：4、LLMs主要依赖内容/上下文知识来进行推荐。5、基于GPT的LLMs拥有比现有的CRS更好的内容/上下文知识。6、LLMs在协作知识方面相对较弱，不如现有的CRS。7、Reddit提供比其他两个CRS数据集更丰富的内容/上下文信息。8、对于当前的模型，协作信息不足以提供令人满意的推荐。9、协作信息可能取决于数据集或平台。10、LLM的推荐受到了CRS中的流行度偏见的影响。11、LLM的推荐表现对地理区域很敏感。

#### Takeaways
从数据、评估、分析三个角度给出11个findings，定义了repeated item和new item，通过消融实验对比得到一系列发现。