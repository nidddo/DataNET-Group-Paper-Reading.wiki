# Example
## 2022.08.13
### Marco Tulio Ribeiro, Sameer Singh, and Carlos Guestrin. "Why Should I Trust You?": Explaining the Predictions of Any Classifier. KDD '16. 作者列表. 文章标题. 会议/期刊简称'发表年份.
介绍人：黄妮朵

#### 主要内容
这篇文章关注到了用户使用机器学习模型解决分类问题时存在的信任问题，并将信任分为两个层次：(1) 对一次预测结果的信任；(2) 对该分类器模型的信任。针对第一层次，用户得到分类器的一次预测结果，而在这个过程中，分类器对用户而言是一个内部过程不可见的黑盒，这并不利于用户建立对该预测结果的信任；针对第二层次，模型的提出者往往会使用示例数据来评估一个模型的有效性，然而，所选取的测试数据集可能存在数据泄露（data leakage，如病人ID与患病种类存在相关性）或数据偏移（data shift）的情况，导致评估结果无法反映模型现实应用中的真实情况。

针对上述信任问题，作者提出了一种解释器的构想，以模型的特征向量与判断结果为输入，并做出从高维特征向量中提取最显著的可解释性依据，并标注每个依据是否支持判断结果，用户则可结合其先验知识，做出信任与否的判断。作者随后提出了解释器的要求，(1) 可解释性，必须是可为用户理解的，也同特定用户的先验知识水平相关；(2) 局部保真性，提取关键信息必有所遗漏，无法做到全局忠实，但对单词判断而言，必须是局部忠实的；(3) 对模型的全局信任。

针对单次信任问题，作者提出了LIME算法。LIME解释器首先定义了一个可解释表示空间（一组词汇/像素集合），解释器的结果则可以使用一个该空间中的向量进行表示，解释表示的最终确定需要综合考虑该解释表示相对于原特征向量的信息损失与解释表示的复杂程度。为了确保局部保真性，解释器在采样与采样点损失加和权值的赋予上考虑了采样点与目标点的距离。

针对模型的全局信任问题，作者提出SP-LIME（Submodular Pick）。其基本思路为挑选一组原模型数据实例，为用户呈现这些实例的模型分类结果与解释器对该判断过程的解释，帮助用户判断模型的可信程度。这组数据实例的选择依据为，使用尽量少的数据实例覆盖越多的解释表示空间的维度，并忽略只有极少数据实例涉及的维度。

最后，作者使用模拟用户与真实用户，对该解释器的效力与其他解释器方法进行对比测试，分别针对解释器有效性的测试与解释器具体帮助情境的测试。

#### Takeaways
这篇文章关注到了一个十分重要的机器学习模型中的信任问题，其提出的LIME方法是Explainable Artificial Intelligence（XAI）的一种经典且重要的方法。


# Reading Logs

## 2023.4.11
### {Romil22} Bhardwaj R, Xia Z, Ananthanarayanan G, et al. Ekya: Continuous learning of video analytics models on edge compute servers. 19th USENIX Symposium on Networked Systems Design and Implementation (NSDI 22)
介绍人：黄妮朵

#### 主要内容
这篇文章关注edge服务器上的视频识别任务问题，根据文章所分析的目前该领域的痛点，文章设计了ekya框架，使用**持续学习方法**对边缘服务器上的data drift问题进行优化，并完成了ekya框架的实际部署，通过四个真实数据集上的实验，文章验证了ekya框架的有效性。

文章的motivation：
- 出于数据隐私性与网络带宽延迟两方面的考虑，视频流的实时分析与处理工作通常在计算能力有限、硬件资源受限的边缘服务器上进行。
- 虽然现在已有非常多的通用视频处理DNN可以很好地完成边缘服务器所需要进行的视频理解任务，但这些DNN的高准确性往往以较深的网络结构、较大的参数总量与较长的处理时间为代价，这些都不是资源受限且实时面临视频流处理反馈的边缘服务器可以承担的。故而，边缘服务器往往采用针对特定任务而进行压缩的轻量级DNN来承担inference任务的执行。
- 轻量级DNN很容易遭受到Data drift的影响，即，轻量级DNN往往只能拥有记忆少部分的数据情形的能力，但当训练数据集于检测数据集的重合程度很低时，这些DNN的推断准确率会大大下降。
- 一种缓解Data drift的方案是continuous learning，即使模型不断学习新的训练数据，不断更新模型的能力。
- 持续学习需要挤占一部分的GPU资源，导致实时推断任务面临视频帧丢失、与下采样等问题，从而导致inference任务在retraining期间的准确性下降。但持续学习所消耗的GPU资源多少，与重训练模型所选择的参数配置直接相关。

由此，文章提出设计ekya的目标：通过合理选择重训练的参数配置与合理分配重训练任务与推断任务的GPU分配，最大化在总时间中所有视频流推断任务的平均准确性。

ekya的核心组建：
- microprofiler：通过历史数据中的参数配置情况与对新时间窗口中的数据采样，预测不同的参数配置所需要的重训练时间与能达到的预期准确性。
- thief scheduler：根据micro profiler的预测结果，使用贪心算法便利所有任务的不同GPU分配情况，得到最终的最佳GPU配置。

实验部分：
文章对ekya进行了实际的部署，并在4个不同的城市数据集上对结果进行验证。并进行了模型scaling能力、baseline模型提升能力与消融实验等多方位的实验，验证了ekya框架的有效性与高效性。

#### Takeaways
- 文章最大的创新点在于使用continuous learning的方法来解决网络方面的边缘服务器视频解析任务的不足，同时，文章对所提出的框架进行了具体的实际部署，极为有力地证明了框架的有效性与可用性。


## 2023.4.18

### {Hu14}Longke Hu;Aixin Sun;Yong Liu.Your neighbors affect your ratings: on geographical neighborhood influence to rating prediction[A].SIGIR '14: Proceedings of the 37th international ACM SIGIR conference on Research & development in information retrieval[C],2014
介绍人：王少斌

#### 主要内容
本文利用Yelp上的商业评论数据，对商业评级预测进行了研究。通过数据分析观察到，无论企业的类别如何，企业的评级与其邻居的评级之间都存在微弱的正相关关系。基于这一观察，本文假设用户对企业的评级是由企业的内在特征及其地理邻居的外在特征决定的，并使用这两个潜在因素来模拟业务。实验表明，通过结合地理邻域的影响，比包括Biased MF、SVD++和social MF在内的最先进的模型实现了低得多的预测误差。通过结合来自业务类别和评论内容的影响，预测误差进一步减小。

通过数据分析，作者观察到一家企业的平均评级与其邻居的平均评级呈弱相关，并且评级中的弱正相关与企业和其邻居的类别无关。

构建商业评级预测模型，提出的方法是基于矩阵分解（（Matrix Factorization）实现的潜在因素模型。通过矩阵分解，每个用户和每个项目都与一个f维向量相关联，用户向量pu∈Rf×1和项目向量qi∈Rf×1的内积用于近似用户对项目的偏好，构建loss函数进行机器学习，通过已有数据不断学习并调整参数。在构建商业评级预测模型的过程中，逐步加入地理邻居影响、企业类别、用户评论词、受欢迎程度和地理距离因素，并对loss函数进行更新。然后使用平均绝对误差（MAE）和均方根误差（RMSE）对模型进行评估。

通过对各种模型评估结果的对比，得出结论：
- 将地理邻近影响纳入商业评级预测大大减少了MAE和RMSE测量的预测误差。
- 地理距离因素对业务评级预测的准确性有不利影响。这一结果表明，地理距离因子在预测模型中引入了噪声，表明用户和项目之间的地理距离与商业评级预测问题不太相关。
- 在商业评级预测中，地理邻近影响比其他三个因素（类别、评论词和受欢迎程度）的组合更有效。
- 在冷启动预测上，考虑地理邻居和商业类别的模型预测精度最佳。
#### Takeaways
本篇文章在构建商业评级模型时，使用了基于矩阵分解（Matrix Factorization）的方法，并与KNN算法、Biased MF、SVD++、Social MF等推荐算法进行比较，这些都是比较经典的推荐算法。



## 2023.4.25

### Jiaqian Ren, Lei Jiang, Hao Peng, Lingjuan Lyu, Zhiwei Liu, Chaochao Chen, Jia Wu, Xu Bai, and Philip S. Yu. 2022. Cross-Network Social User Embedding with Hybrid Differential Privacy Guarantees. In Proceedings of the 31st ACM International Conference on Information & Knowledge Management (CIKM '22). 
介绍人：刘柯兵

#### 主要内容
User embedding是目前广泛应用于用户表征的技术，user embedding中普遍涉及到用户对于个人隐私问题的担忧；本文提出了DP-CroSUE模型，在保护网络用户隐私的同时，在多个在线社交网络中强化用户嵌入；通过在三个社交媒体数据集上的验证，证实了模型对研究问题的有效性。 

DP-CroSUE要完成的工作包括异构网络的差分隐私保护和跨网络信息传递，模型基本结构为：

1、对每种数据采取适当的差分隐私机制，并选取适当的隐私预算；

2、对采取了适当差分隐私机制的图，采用嵌入技术得到初始的用户嵌入，采用GANS寻找锚定用户，以完成用户链接；

3、最终采用GCN模型整合跨网络的信息，得到强化的用户嵌入。

模型实现

一、混合差分模型

1、对用户属性，直接采用ε-差分隐私；

2、对用户好友关系，研究提取同构用户图，对其采用ε-edge-差分隐私：TmF算法先为每一个边计算一个新的，包含噪声数值，再用过滤器决定哪些原始边缘要被保留或替换；TmF算法能够满足ε-edge-差分隐私；

3、对文本数据采用MDP，本研究选择word2vec作为映射函数，将语料库中的每一个词x映射一个词向量；对两个词x和x‘，定义其距离d(x,x’)等于其对应词向量的欧氏距离，并定义相应的算法；

4、确定各差分隐私机制中的隐私预算大小。

二、基于嵌入的社交用户对齐

文章采用特定关系的转换函数进行进入学习，并定义相应的损失函数；在分别得到两个异构网络的用户嵌入Zu1，Zu2后，采用GANs得到映射矩阵W，进行网络对齐；再利用相似性度量CSLS来寻找等效用户，即可以用于链接的锚定用户；

三、网络间GCN嵌入模型

在完成网络对齐后，可以对网络信息进行更新。首先通过将两个网络中对齐的用户节点的信息融合在一起来实现图间传播层；接下来由锚定用户节点直接将信息传递给同一网络中它k跳范围以内的邻居，实现层次图内传播；

四、模型的目标损失函数：包括user embedding损失函数及正则化部分

文章在foursquare，twitter，weibo数据集上评估DP CroSUE，主要考察该模型对用户预测任务的嵌入有效性、对用户性别、职业推断攻击的抵抗性、不同差分隐私机制对用户隐私保护和有效性的影响、新的网络间GCN模型表现，以兴趣预测任务的准确度和隐私推理攻击准确度作为评估标准进行评价：

通过将DP-CroSUE模型与其它模型效果进行对比，得到结论如下：

*  DP-CroSUE在保证融合网络的有效性的同时保证了对用户的隐私保护；

*  通过隐私预算的合理取值，可以较好地兼顾隐私保护与数据信息的利用程度；

*  CN模型在层次图内传播上的表现由于迭代传播，可以为其它应用场景提供参考。


#### Takeaways
DP-CroSUE利用混合差分隐私机制和新的嵌入模型，更好地在保护用户隐私的同时提高了跨网络信息融合的有效性；GCN模型在网间信息融合上也有着优良的表现，兴趣预测只是作为本文说明的一个应用场景，该模型可以在推荐系统和其他任务的开发中起到作用。

## 2023.5.1

### Marco Morik,Ashudeep Singh,Jessica Hong,Thorsten Joachims,Controlling Fairness and Bias in Dynamic Learning-to-Rank,SIGIR ’20, July 25–30, 2020, Virtual Event, China.
介绍人：王乐祺

#### 主要内容https://github.com/nidddo/MSN-Group-Paper-Reading/wiki/Group-Paper-Reading/_history
针对当前learning to rank 算法中的富者愈富问题和不公平问题提出了一个算法修正。（具体模型稍后补）


## 2023.5.3

### Leigang Qu, Meng Liu, Jianlong Wu, Zan Gao, Liqiang Nie. Dynamic Modality Interaction Modeling for Image-Text Retrieval. SIGIR'21.
介绍人：黄妮朵

#### 主要内容
这篇文章关注图像文本检索任务，提出了一个用于图像文本检索的统一模态交互建模框架，称为DIME。具体来说，文章首先设计了四种类型的单元来执行不同的内部交互操作和用于路由学习的动态路由器；随后，文章引入了一种用于路径决策的语义路径一致性正则化方法。最后，文章使用两个benchmark数据集对所设计的DIME框架进行了实验研究，实验证明DIME模型具有一定的可用性与超越baseline模型的准确性。
- Image-Text Retrieval任务是一种非常经典的多模态感知于交互任务，目前已延伸出非常丰富的下游任务、越来越受到学界与工业界的关注。图像文本信息检索任务往往需要合理地解决下述两个问题：
    - Intra-Modal Reasoning
    - Cross-Modal Alignment\然而，现有的方法往往深度依赖于对于特定数据集特征的处理于label标注，或者使用静态的结构，使得即便面对最简单的图片，模型的推断过程仍然十分冗杂。
- 文章关注到了现有的问题，设计了一种基于四个单元cell与动态路由组建的方式，更好地模拟人脑处理图像/文本信息的直觉、以解决上述两个challenge：
    - Rectified Identity Cell，人往往关注图片/文本的部分片段，模仿这一过程，使用ReLU函数使用突出关键部位的影响、排除无效冗余信息的干扰。
    - Intra-Modal Reasoning Cell，捕捉模态内部局部的语义依赖，参考Attention is all you need. 设计了一种multi-head self-attention mechanism。
    - Global-Local Guidance Cell，使用一种模态的全局信息来调节另一模态的局部学习。
    - Cross-Modal Refinement Cell，为了进一步弥合语义差距并丰富表示，通过探索局部局部跨模态交互来细化片段特征。
    - Soft Router，网络的每一层都有由上述四个cell组成，作者在此设计了一个soft router以调节cell信息的输入方向。


#### Takeaways
文章设计了一个动态的神经网络结构，在提高网络处理效率的同时，也对网络的学习能力进行了提升。
