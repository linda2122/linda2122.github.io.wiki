# RAG

## 背景
RAG 诞生原因：大模型原生缺陷  
a.幻觉问题：生成未在训练数据中存在的虚假事实；  
b.知识滞后：模型知识冻结在训练截止时间，无法实时更新；  
c.推理不可追溯：生成过程黑盒，无法溯源答案依据；  
d.专业领域能力不足：知识密集型任务、垂直行业问答精度差。  

## RAG流程图：  
<img width="509" height="290" alt="image" src="https://github.com/user-attachments/assets/3821a435-d2e7-42dd-8f85-115ec9fbf25a" />

朴素RAG
高级RAG
模块化RAG

## RAG的全流程
<img width="527" height="366" alt="image" src="https://github.com/user-attachments/assets/44dbdefd-8679-49dd-a59c-31a2871cf3bb" />


## 各个流程存在的问题及优化  
1、离线数据库构建  
1.1、文本分块  
1.2、embedding模型选择或微调  
1.3、向量数据库的选择  
2、检索过程  
2.1、问句改写  
2.2、检索过程  
多路召回  
2.3、重排序  
3、生成答案  
3.1、大模型选择  

****
RAG存在的问题  

***
对RAG方案的优化  
1、GraphRAG  
2、llmwiki  

***
对标新产品  


