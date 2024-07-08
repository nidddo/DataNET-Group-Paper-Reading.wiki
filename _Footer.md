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
