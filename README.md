# AI Lab — HB

HB 的 AI Product Builder 作品集：把 AI 導入真實工作流程的案例、成效與實際產出畫面，做成一間可以走進去的 3D 實驗室。

- 給 HR 的 1 分鐘重點：https://hby0413.github.io/ai-lab/profile.html
- 3D 實驗室：https://hby0413.github.io/ai-lab/
- 語言：中文／English／ไทย

## 內容

- 8 個案例，每個都依「這是什麼 → 解決什麼痛點 → 帶來的效益 → 實際樣貌 → 親手試試」的順序呈現。
- 實際畫面以 GIF 重現執行過程；證據截圖以模擬資料產生，公司標誌、客戶與部門名稱已遮蔽。
- Live Lab：此版本沒有即時呼叫 AI，每個實驗台都準備了多組範例輸入，結果是事先用 Claude 依同一份提示詞跑出來的，可切換比較；FAQ 問答會把訪客自己輸入的問題比對到最接近的預跑問題。檔案存放規範、去識別化遮罩與道具查詢則完全在瀏覽器內執行。

## 技術

- Three.js（3D 場景，閒置時自動降低更新頻率以節省電力）、原生 HTML／CSS／JavaScript，無建置流程。
- `presets.js`：各實驗台的預跑結果。`relay/`：可選的即時 AI 中繼服務（Cloudflare Worker，金鑰只存在伺服器端，附每日用量上限）。
