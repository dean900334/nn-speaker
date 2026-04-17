# **📘 作業三：Wake Word Detection 系統擴展**

## **🎯 作業目標**

本作業目的是讓學生：

1. 理解 wake word detection 的完整流程  
2. 能夠自行訓練並替換語音模型  
3. 熟悉嵌入式 AI（TensorFlow Lite Micro）整合  
4. 實作硬體回饋（LED 狀態控制）

---

## **🧩 作業內容**

請根據課堂提供之投影片與範例專案，完成以下功能：

---

### **(1) 更換 Wake Word**

* 請自行選擇一個新的 keyword（不可使用 `marvin`）  
* 使用提供的 notebook：  
  * `Generate Training Data.ipynb`  
  * `Train Model.ipynb`  
* 訓練新的 wake word detection 模型

---

### **(2) 產生並替換模型**

* 將訓練好的模型轉換為 TFLite  
* 使用以下指令轉換為 C array：

xxd \-i converted\_model.tflite \> model\_data.cc

* 將 `model_data.cc` 替換 firmware 專案中的模型檔案  
* 重新編譯並確認模型可正常運作

---

### **(3) LED 行為控制（重要）**

請實作以下 LED 狀態機：

| 系統狀態 | LED 行為 |
| ----- | ----- |
| 等待 wake word | OFF |
| 偵測到 wake word | ON |
| 錄音 / 傳送語音 | ON |
| 辨識結束（成功或失敗） | OFF |

---

### **⚠️ 必要條件**

請確保：

1. **在偵測到 wake word 當下立即點亮 LED**  
2. **在整個辨識流程結束後關閉 LED**  
3. 不可出現 LED 卡在 ON 的情況

---

### **(4) Firmware 建立**

* 使用 PlatformIO 編譯 firmware  
* 產生：

firmware.bin  
---

## **📦 交付項目**

請完成以下內容：

### **(1) GitHub Repository**

* Fork 原始專案  
* 完成所有修改並 commit

---

### **(2) Pull Request**

* 向原 repo 發送 PR  
* 說明：  
  * 使用的 keyword  
  * LED 行為修改  
  * 測試方式

---

### **(3) 繳交檔案**

請在 Teams 上傳：

1. Repository URL  
2. `firmware.bin`

---

### **(4) Demo**

於 **4/21 上課時現場展示**

展示內容：

* 喚醒詞觸發  
* LED 正確反應  
* 系統完整流程

---

## **⭐ 加分項目（選做）**

有做的請在提交的文件中說明

* 使用自錄語音資料提升準確率  
* 降低 false positive  
* 多 keyword 支援  
* 自訂 LED 動畫效果 

