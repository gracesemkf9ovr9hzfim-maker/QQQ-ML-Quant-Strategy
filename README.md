# 📈 QQQ Machine Learning Quant Strategy

> **A rigorous exploration of Machine Learning in daily-frequency US Equity prediction.**
> 
> 本项目探索了利用机器学习算法（随机森林、逻辑回归）对纳斯达克 100 ETF (QQQ) 进行日频方向预测的可行性。项目重点不在于刻意追求高回测收益，而在于构建一套**严谨无未来函数**的工业级量化投研管线，并深度剖析单一日频模型在宏观“概念漂移 (Concept Drift)”下的实盘失效原因。

## 🚀 项目亮点 (Project Highlights)
git init
1. **端到端工程化 (End-to-End Pipeline)**: 实现了从 `yfinance` 数据抓取、极值清洗 (Winsorization)、特征工程构建、自动化调参到实盘盲测的完整闭环。
2. **严守量化铁律 (Lookahead Bias Prevention)**: 彻底摒弃传统的 K-Fold 交叉验证，全程使用 **`TimeSeriesSplit` (滚动窗口)** 进行参数寻优，确保模型“永远只用过去预测未来”。
3. **领域知识注入 (Domain-Driven Features)**: 剔除极易造成过拟合的绝对价格数据，手动构建了衡量动量与均值回归的相对情绪指标（如 MA Bias, RSI_14, 滚动年化波动率）。
4. **深度的错题本归因 (Deep Error Analysis)**: 未停留在性能指标表面，通过提取“假正例 (False Positives)”，精准捕捉到模型在 2023 年“美债风暴”中的失效节点，验证了宏观环境切换带来的降维打击。

## 📂 目录结构 (Directory Structure)

```text
QQQ_ML_Trading_Strategy/
│
├── data/               # 数据仓库 (原始数据与清洗后的特征基座)
│   ├── raw/            
│   └── processed/      # 核心特征文件: qqq_features_full.csv
│
├── notebooks/          # 投研核心代码 (Jupyter Notebooks)
│   ├── 01_data_collection_and_cleaning.ipynb   # 数据获取与截尾清洗
│   ├── 02_feature_engineering.ipynb            # 金融特征构造与交叉验证体检
│   └── 03_model_training_and_evaluation.ipynb  # GridSearchCV 调优与实盘诊断
│
├── requirements.txt    # 项目环境依赖
└── README.md           # 项目自述文件