Welcome to the complexity wiki!

# Networks



umm先回头写一下`Natural emergence of clusters and bursts in Network evolution`的一个report. 

无意中发现了作者Bagrow的个人主页，发现他正在招机器学习、复杂网络的博士。看他的cv觉得这人很有特点。全物理背景，后来一直在做各种复杂网络的问题。或许以后可以给他发发邮件咨询一些问题。

另外[这个](https://web.stanford.edu/~jugander/mse334_f16/#)是Stanford的MS&E334: The Structure of Social Data 的课程主页。课程讲了很多网络模型。打算忙完kaggle大作业之后研究一下。

## 网络演化过程中的聚落和分裂的自然形成

- 关键词：
	- 偏好依附（preferential attachment，PA）：新生成的点倾向于 以`与网络上已经有的点连边`的方式进入网络。

	
偏好依附产生的矛盾：增加结点（熵增）与网络图的聚集效应相矛盾。
	
我猜是存在那么一个相变点。在单元格中点的密度超过某个数值的时候，这个点开始变成`聚落`，并产生平方反比律的吸引效应（对应的物理背景是，星际分子在宇宙大爆炸刚开始的时候的相作用是可以忽略的（因为形成星体的时间跨度太长），几亿年之后聚合成了恒星等等，就对周围的分子有`有心`的吸引力，控制住一片区域，产生所谓`第二宇宙速度`的限制）。
	
文章中的研究是这样的：
	研究这样一种网络：结点的依附`部分`地依照聚集效应，以研究如下的现象：aging，非泊松爆炸动力学和社区形成。
	
这个理论模型显示，复杂网络结构可以不依赖于多种动力机制生成。动力学机制可能被高估了。

生成网络模型是拓扑联系形成的常用模型。最近的研究兴趣倾向于不止是研究这些系统的拓扑性质和个体如何交互也包括进了这些交互的时间属性。

- [ ] 最成功的生成网络机制是[PA](https://en.wikipedia.org/wiki/Preferential_attachment)。（关于偏好依附网络请看[这里](https://en.wikipedia.org/wiki/Barabási–Albert_model)）PA使用的概率模型是[Beta函数](https://baike.baidu.com/item/贝塔函数/4643050?fr=aladdin)，它在渐进的意义上($x>>0,y\ is\ fixed$)趋近于$x^y$，也就是我们常用的幂律分布。我猜想这里我们可以用一下Beta函数的对称性，交换一下x，y的性质，看一下有没有什么*可做的事*。

文中的$P_{PA}(i)=\frac{k_i}{\sum_jk_k},\Rightarrow P(k)~k^{-(1+a)}$. 也就是这种机制会导出无标度分布。这有很强的*先入优势*。具体来看$k_i\rightarrow  k_i+1$

PA不能导出的真实网络特性：致密模块结构（dense modular structures）、高聚集性（high clustering）。而且它最好的性质*无标度分布*在均衡条件（引入`结点删除`机制）下也会失效。但这种方式的成功之处是：生成了最简单的动力学机制。

- 问题：如果依附概率变成目标结点的`邻域`，会导出什么动力和拓扑性质？

结果是：虽然变化很小，但是动力学结果很显著：我们的模型显示出aging和时变动力特征。它自然的含有对已有结点依附概率的负反馈机制。理论支持的数值模拟显示出，这些效应完全由依附过程控制，而不需要人工添加的规则。
	
具体机制：`CA`，即$P_{CA}(i)\propto c_i^\alpha+\epsilon,c_i=\frac{2\Delta_i}{k_i(k_i-1)},\Delta_i$是点$i$邻域中边的个数。研究如下两种机制：成长模型，与定规模模型（即每次加一个结点减一个结点）。$(k_i\rightarrow  k_i+1, \Delta_i\rightarrow\Delta_i)$ or$(k_i\rightarrow  k_i+1, \Delta_i\rightarrow\Delta_i+1)$
