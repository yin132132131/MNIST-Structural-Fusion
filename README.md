# MNIST Structural Fusion

基於結構特徵融合與動態信心救援之手寫數字辨識

## 專案簡介

本專案以 Kaggle Digit Recognizer 為實驗平台，探討手寫數字的幾何結構特徵與 CNN 影像特徵之互補性，並透過資料增強、模型融合及低信心動態救援機制，提升辨識準確率。

## 改良方法

- V1：基礎 CNN 影像分類模型。
- V2：融合封閉環、骨架、筆畫方向等 11 項結構特徵。
- V3：加入旋轉 ±3°、平移及縮放等幾何資料增強。
- Weighted Fusion：多模型機率加權融合。
- Dynamic Rescue：根據模型信心差距啟動輔助辨識。

## 實驗成果

| Method | Validation Accuracy | Kaggle Accuracy |
|---|---:|---:|
| Baseline CNN (V1) | 98.8571% | 98.735% |
| Structural CNN (V2) | 98.8333% | 98.810% |
| Augmented CNN (V3) | 99.0238% | — |
| Dual-Model Fusion | 99.1071% | 98.971% |
| Triple-Model Fusion | 99.1071% | — |
| Dynamic Rescue (R8) | 99.1190% | **99.071%** |

## Kaggle Competition Result

- Competition: Digit Recognizer
- Best Score: **0.99071**
- Leaderboard Rank: **625**
- Rank Improvement: 694 → 625
- Accuracy Improvement: +0.336 percentage points
- Relative Error Reduction: 26.56%
- Record Date: 2026/12/18

## 研究結論

實驗結果顯示，結構特徵模型雖未直接超越基準模型，但具有互補辨識能力。透過機率加權融合與動態信心救援，最終模型在 Kaggle 官方測試集達到 99.071% 準確率。

目前結果屬於初步實驗，仍需重複訓練與消融實驗確認各模組的獨立貢獻。

## Development Environment

- Python
- PyTorch
- Scikit-learn
- NumPy
- Pandas
- Kaggle Notebook

## Competition Link

https://www.kaggle.com/competitions/digit-recognizer

MNIST digit recognition using structural feature fusion and confidence-guided dynamic rescue. Kaggle Accuracy: 99.071% | Recorded Rank: 625.
