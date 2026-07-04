# Kaggle Playground 农业灌溉需求预测

本项目用于参加 Kaggle Playground 中的农业灌溉需求预测比赛。任务目标是根据土壤、天气、作物、灌溉方式等特征，预测样本对应的灌溉需求等级 `Irrigation_Need`，类别包括 `Low`、`Medium` 和 `High`。

## 项目文件

```text
.
├── code.ipynb                  # 主要建模代码
├── README.md                   # 项目说明文件
├── train.csv                   # 训练集，需从 Kaggle 比赛页面下载
├── test.csv                    # 测试集，需从 Kaggle 比赛页面下载
├── submission_3models_no_rf.csv
└── submission_4models_with_rf.csv
```

说明：Kaggle 原始数据通常不建议直接上传到 GitHub。提交仓库时可以只上传 `code.ipynb`、`README.md` 和必要的结果文件，训练集与测试集由使用者从 Kaggle 比赛页面自行下载。

## 数据说明

训练集共有 630,000 条样本，测试集共有 270,000 条样本。目标变量为：

- `Irrigation_Need`：灌溉需求等级，取值为 `Low`、`Medium`、`High`

主要特征包括：

- 土壤信息：`Soil_Type`、`Soil_pH`、`Soil_Moisture`、`Organic_Carbon`、`Electrical_Conductivity`
- 天气信息：`Temperature_C`、`Humidity`、`Rainfall_mm`、`Sunlight_Hours`、`Wind_Speed_kmh`
- 作物信息：`Crop_Type`、`Crop_Growth_Stage`、`Season`
- 灌溉与地块信息：`Irrigation_Type`、`Water_Source`、`Field_Area_hectare`、`Mulching_Used`、`Previous_Irrigation_mm`、`Region`

## 方法概述

本项目的 notebook 按以下流程完成预测：

1. 数据读取  
   使用 `pandas` 读取训练集和测试集。

2. 探索性数据分析  
   分析目标变量分布，绘制相关性热力图，并观察土壤湿度、温度、降雨量、湿度等关键特征在不同灌溉需求类别下的分布。

3. 特征工程  
   删除 `id` 列，处理类别变量，并构造以下衍生特征：

   - `Dryness_Index`：温度与湿度组合形成的干燥程度指标
   - `Total_Water_Supply`：降雨量与历史灌溉量之和
   - `Soil_Retention_Capacity`：由有机碳含量和土壤 pH 构造的土壤保水能力指标
   - `Crop_Stage_Cross`：作物类型与生长阶段的组合特征

4. 模型训练  
   使用 5 折分层交叉验证训练多个模型：

   - Random Forest
   - LightGBM
   - XGBoost
   - CatBoost

5. 模型融合  
   基于 out-of-fold 预测结果，使用 `scipy.optimize.minimize` 优化模型融合权重，并比较：

   - 方案 A：LightGBM + XGBoost + CatBoost
   - 方案 B：Random Forest + LightGBM + XGBoost + CatBoost

6. 生成提交文件  
   对测试集进行预测，并生成 Kaggle 可提交的 CSV 文件。

## 实验结果

当前 notebook 中记录的本地交叉验证结果如下：

| 模型 | OOF Accuracy |
| --- | ---: |
| Random Forest | 0.9851 |
| LightGBM | 0.9845 |
| XGBoost | 0.9847 |
| CatBoost | 0.9838 |
| LGBM + XGB + CatBoost 融合 | 0.98491 |
| RF + LGBM + XGB + CatBoost 融合 | 0.98491 |

融合权重优化结果显示，最终有效权重主要集中在 LightGBM 和 XGBoost 上：

- LightGBM：49.0%
- XGBoost：51.0%
- CatBoost：0.0%
- Random Forest：0.0%

两种融合方案在测试集上的预测结果完全一致，差异样本数为 0。

## 环境依赖

建议使用 Python 3.10 或以上版本，并安装以下依赖：

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy xgboost lightgbm catboost jupyter
```

如果本地没有 GPU，可以将 notebook 中与 GPU 相关的参数改为 CPU 运行：

- LightGBM：删除或修改 `device='gpu'`
- XGBoost：将 `device='cuda'` 改为 `device='cpu'`，或直接删除该参数
- CatBoost：将 `task_type='GPU'` 改为 `task_type='CPU'`

## 运行方式

1. 从 Kaggle 比赛页面下载数据集。
2. 将 `train.csv` 和 `test.csv` 放在 `code.ipynb` 同级目录下。
3. 安装依赖。
4. 使用 Jupyter Notebook 打开并运行 `code.ipynb`。
5. 运行完成后会生成提交文件，例如：

```text
submission_3models_no_rf.csv
submission_4models_with_rf.csv
```

6. 在 Kaggle 比赛页面提交生成的 CSV 文件。

## 项目总结

本项目通过特征工程、多模型训练和模型融合完成了灌溉需求三分类预测。实验表明，LightGBM 与 XGBoost 的融合在当前数据上表现较好，最终 OOF Accuracy 约为 0.98491，能够较稳定地完成比赛提交任务。
