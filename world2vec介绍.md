# 简介
word2vec是word-embedding 技术， 用简单三层网络: 表示层、隐藏层及输出层，学习得到word的向量表示
# CBOW
> CBOW 简单来说就是用中心词的上下文（单词）来预测中心词 <br>

**核心步骤** <br>
1. 上下文单词通过one-hot编码，分别乘以权重矩阵w(v,n)，分别得到 向量1*n
2. 对上面的结果进行累加求平均，得到隐含层向量1*n
3. 将隐含层向量1*n 乘以w'(n, v) 矩阵，得到输出层向量 1* v
4. 定义loss-function 为输出层向量1*v 和one-hot编码之前的差距，可以用交叉熵表示
5. 通过梯度下降训练得到矩阵w
6. 最后单词one-hot编码乘以w， 则得到对应的词向量
# Skip-Gram
> Skip-Gram 简单来说就是用中心词来预测上下文词

# 参考链接
1. https://img-blog.csdn.net/20160526193202846

# FastText
> fastText网络结构和word2Vec是一致，它的主要创新点有两个: <br>
> 1. 引入了字符级ngram特征 <br>
> 2. 在计算输出层分类结果的时候引入了分层softmax，加快了softmax分类计算效率 <br>
> ** fastText 核心思想 ** : 将词向量和ngram向量进行加权平均得到文档向量，然后输入到分层softmax分类器进行分类
## 参考链接
1. https://zhuanlan.zhihu.com/p/49972507