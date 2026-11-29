# IMDB 实验

实验基于 Kaggle **Bag of Words Meets Bags of Popcorn / Word2Vec NLP Tutorial** 的 IMDB 电影评论情感分析项目。
## 数据集

数据来自 Kaggle 的 [Word2Vec NLP Tutorial](https://www.kaggle.com/competitions/word2vec-nlp-tutorial)。

数据文件包括：

- `labeledTrainData.tsv`：带情感标签的训练评论。
- `unlabeledTrainData.tsv`：无标签评论。
- `testData.tsv`
- `sampleSubmission.csv`：提交格式示例。

## 一、word2vec实验
进行了Random Forest、平均词向量 + Random Forest、聚类 + Random Forest的实验。通过kaggle对预测结果进行评分。结果如下
| 排名 | 模型 | 得分 |
| ---: | --- | ---: |
| 1 | Random Forest | 0.84248 |
| 2 | 平均词向量 + Random Forest | 0.83316 |
| 3 | 聚类 + Random Forest | 0.78620 |

## 二、cnn
cnn、cnn+lstm实验，kaggle score如下
| 排名 | 模型 | 得分 |
| ---: | --- | ---: |
| 1 | CNN | 0.96532 |
| 2 | CNN + LSTM | 0.93863 |

## 三、lstm
lstm、lstm+attention、capsule+lstm实验，kaggle score如下
| 排名 | 模型 | 得分 |
| ---: | --- | ---: |
| 1 | Attention + LSTM | 0.96308 |
| 2 | Capsule + LSTM | 0.95790 |
| 3 | LSTM | 0.93578 |
## 四、gru
gru kaggle score 如下
GRU | 0.96128 |
## 五、transformer
transformer kaggle score 如下
Transformer | 0.95691 |
## 六、bert
进行了bert_scratch、bert_native、bert_trainer实验，kaggle score如下
| 排名 | 模型 | 得分 |
| ---: | --- | ---: |
| 1 | bert trainer | 0.97541 |
| 2 | bert native | 0.97339 |
| 3 | bert_scratch | 0.94703 |
## 七、distil_bert
distil_bert trainer与distil_bert native 的kaggle score如下
| 排名 | 模型 | 得分 |
| ---: | --- | ---: |
| 1 | distil_bert Trainer | 0.97099 |
| 2 | distil_bert Native | 0.96989 |
## 八、roberta
roberta kaggle score 如下
RoBERTa | 0.98360 |
## 九、modernbert_unsloth
kaggle score：0.98943
## 十、bert_rdrop
kaggle score：0.97822
## 十一、bert_scl_trainer
kaggle score：0.97584
## 数据汇总
| 排名 | 模型                       | 得分    |
| :--- | :------------------------- | :------ |
| 1    | modernbert_unsloth         | 0.98943 |
| 2    | RoBERTa Trainer            | 0.98360 |
| 3    | bert_rdrop                 | 0.97822 |
| 4    | bert_scl_trainer           | 0.97584 |
| 5    | bert trainer               | 0.97541 |
| 6    | bert native                | 0.97339 |
| 7    | distil_bert trainer        | 0.97099 |
| 8    | distil_bert native         | 0.96989 |
| 9    | CNN                        | 0.96532 |
| 10   | Attention + LSTM           | 0.96308 |
| 11   | GRU                        | 0.96128 |
| 12   | Capsule + LSTM             | 0.95790 |
| 13   | Transformer                | 0.95691 |
| 14   | bert_scratch               | 0.94703 |
| 15   | CNN + LSTM                 | 0.93863 |
| 16   | LSTM                       | 0.93578 |
| 17   | Random Forest              | 0.84248 |
| 18   | 平均词向量 + Random Forest | 0.83316 |
| 19   | 聚类 + Random Forest       | 0.78620 |

