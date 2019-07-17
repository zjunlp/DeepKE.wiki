使用 GCN 抽取每个句子中最重要的特征，得到句子的特征向量表示，并用于最终的分类。

模型首先通过预训练的 embedding 将句子中的词转化为词向量;随后使用句子的语法解析树构建实体词及其上下文表征词级别的特征，同时，通过 GCN 网络抽取句子级别的特征; 结合这两部分特征生成最终的特征向量表示。最后，将特征向量输入一个全连接的神经网络层对句子所表述的关系进行分类。

![GCN](https://github.com/zjunlp/deepke/blob/pytorch_dev/images/GCN.png)

使用方法：

```bash
python main.py --model gcn
```

参考文献：

- Zhang, Yuhao, Peng Qi, and Christopher D. Manning. "Graph convolution over pruned dependency trees improves relation extraction." arXiv preprint arXiv:1809.10185 (2018).