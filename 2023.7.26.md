## Enming Yuan, Wei Guo, Zhicheng He, Huifeng Guo, Chengkai Liu, and Ruiming Tang. 2022. Multi-Behavior Sequential Transformer Recommender. In Proceedings of the 45th International ACM SIGIR Conference on Research and Development in Information Retrieval (SIGIR '22). 
介绍人：杨佩青
### 主要内容
推荐算法所用的数据有两个明显的特征，时序性及多表现。顺序性能够体现用户的兴趣类型的持续变化以及多元性，而多行为可以提供除了目标行为意外的行为以减轻数据的稀疏性的影响。但在此前，结合了这两特征的推荐算法较少，本文提出了一个基于Transformer的时序推荐算法以充分利用数据特征。该模型在给定某个用户的行为和物品序列后，可以预估针对某个物品在下一个时刻做出目标行为的概率。
多行为的顺序数据同时也带来了许多挑战，作者总结出了三个挑战：
* C1：现有的推荐算法习惯将物品和行为分开来涉及模型，但是针对物品的交互行为可以提取出细粒度的多表现依赖关系。如果在细粒度的物品维度将异质的多行为依赖建模为第一个挑战。
* C2：不同行为的依赖关系不同，比如点击与购买并不能视为影响力相同的行为，但是现有模型并未对不同行为加以区分。如何去有效模拟不同多表现的顺序依赖关系是挑战二。
* C3：目标行为（例如购买）的数据是非常稀疏的，但是表现之间也会有对立的情况，加上多表现数据充足，在作为supervision signals时容易引入performance degradation和negative transfer的问题。挑战三则为如何有效挖掘用户多行为顺序。
针对以上三个挑战，提出的模型分为三部分，MB-Trans（Multi-Behavior Transformer）,MB-SPG(Multi-Behavior Sequential Pattern Generator)及BA-Pred(Behavior-Aware masked item Prediction module)。
* MB-Trans是在多头自注意力结构上将行为映射到Q,K,V的计算中，并在attention计算中加入了两个时刻所做的行为对的权重系数。同时为了加深顺序模式，在每个head的attention计算中加入了MB-SPG生成的时序值。
* MB-SPG为一个桶算法，目的是encoding不同物品-行为对的时序关系，由于时序长短个数并不平衡，于是引入一个桶算法，将不同距离划在同一桶中并使用相同的表现形式。针对不同的head加入随机事件。
* BA-Pred是在MMoE的基础上设计的模块，目的是提取不同行为之间的相似性。为此作者设计了behavior experts和shared experts。为防止出现performance degradation等问题，采用了将现有数据随机生成空缺值用于损失函数的计算。
作者在三个不同电商数据集上，与当前多表现行为顺序模型进行对比，设计出的模型相比于其他四个模型都在HR及NDCG指标上有较好表现。

### Takeaways
作者从数据特征出发，找到领域上针对这些特征有较好的现有模型进行目的性的改进，所采用的Transformer还有MMoE都是常用的模型，再结合上有目的性的训练，能达到很好的效果。