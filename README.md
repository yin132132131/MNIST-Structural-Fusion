# MNIST Structural Fusion

基於結構特徵融合、動態信心救援與強化 CNN 之手寫數字辨識

## 專案簡介

本專案以 Kaggle Digit Recognizer 為實驗平台，
透過數字結構特徵、模型互補分析、動態信心救援、
幾何資料增強及測試時資料增強（TTA），
逐步提升手寫數字辨識準確率。

## 模型改良方法

- V1：基礎 CNN 分類模型。
- V2：CNN 與 11 項數字結構特徵融合。
- V3：旋轉、平移及縮放資料增強。
- Weighted Fusion：多模型機率加權融合。
- R8：基於信心差距的動態互補救援。
- V4：六層 CNN、Batch Normalization、Dropout、
  AdamW、Cosine Annealing 與強化資料增強。
- TTA：透過不同影像縮放比例進行推論融合。

## 實驗成果

| Model | Validation Accuracy | Kaggle Accuracy |
|---|---:|---:|
| V1 - Baseline CNN | 98.8571% | 98.735% |
| V2 - Structural CNN | 98.8333% | 98.810% |
| V3 - Geometric Augmentation | 99.0238% | — |
| Dual-Model Fusion | 99.1071% | 98.971% |
| R8 - Dynamic Rescue | 99.1190% | 99.071% |
| V4 - Enhanced CNN | 99.6667% | 99.546% |
| V4 + Scaling TTA | **99.7024%** | **99.567%** |

## Kaggle Competition Results

- Competition: Digit Recognizer
- Best Score: **0.99567 (99.567%)**
- Recorded Leaderboard Rank: **250**
- Rank Progression: 694 → 625 → 276 → 250
- Accuracy Improvement: +0.832 percentage points
- Relative Error Reduction: 65.77%
- Last Updated: 2026/12/19

## 研究結論

結構特徵模型與原始 CNN 具有初步互補能力，
透過加權融合及動態信心救援可改善辨識結果。

進一步強化 CNN 架構、資料增強與訓練策略後，
單模型表現明顯提升。最終透過縮放 TTA，
在 Kaggle 官方測試評分達到 99.567% 準確率。

目前結果仍需透過重複訓練與消融實驗，
確認各項改良方法的獨立貢獻及穩定性。

## Development Environment

- Python
- PyTorch
- NumPy
- Pandas
- Scikit-learn
- Kaggle Notebook

## Competition Link

https://www.kaggle.com/competitions/digit-recognizer

Handwritten digit recognition with structural feature fusion, dynamic rescue, enhanced CNN and TTA. Kaggle Accuracy: 99.567% | Recorded Rank: 250.
