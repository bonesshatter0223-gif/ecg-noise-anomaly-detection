# 真實心電雜訊下的異常心跳偵測
# ECG Anomaly Detection under Real Electrode-Motion Noise

## 簡介 Overview
比較輕量自編碼器（乾淨訓練與加雜訊訓練）與模板相關係數基準線，
在 MIT-BIH 心電資料加入 NSTDB 真實電極動作雜訊（em）後的抗雜訊表現。

Compares a lightweight autoencoder (clean vs. noise-augmented training)
with a template-correlation baseline on MIT-BIH, using NSTDB `em` noise.

## 方法 Method
- 資料：MIT-BIH 心律不整資料庫、NSTDB（PhysioNet）
- 切分：依病人切分，DS1 訓練、DS2 測試
- 雜訊：測試時以 24 至 −6 dB 的 SNR 加入；訓練用雜訊取自
  與測試不重疊的雜訊錄音段
- 指標：AUROC，3 個隨機種子

## 結果 Result
![AUROC](fig_ecg2.png)

乾淨及 12 dB 以上，自編碼器略優於基準線；6 dB 以下兩者皆趨近隨機，
加雜訊訓練未能超越簡單基準線。

## 限制 Limitations
僅單導程、單一雜訊類型、逐心跳評估，非臨床驗證。
Single lead, single noise type, beat-level; not clinical validation.

## 執行方式 Usage
在 Google Colab 開啟 `ecg_noise_anomaly.ipynb`，依序執行所有儲存格。
