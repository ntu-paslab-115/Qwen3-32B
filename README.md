# Qwen3-32B 共用推論 API 使用指南

本服務透過 `vLLM` 在實驗室 GB300 伺服器託管 `Qwen3-32B` 模型，並經由 Cloudflare HTTPS 加密通道對外提供標準 OpenAI 相容介面（OpenAI-compatible REST API）。使用者無需申請伺服器帳號、無需設定 SSH 跳板機或 VPN，在任何具備網路連線的 Windows、macOS、Linux 或 Google Colab 環境皆可直接呼叫。

---

## 1. 連線參數總覽

在任何支援自訂 OpenAI 端點的程式庫或用戶端工具（如 `openai` Python SDK、LangChain、Google ADK、Chatbox 或 Cherry Studio）中，填入以下參數即可連線：

| 參數項目 | 設定值 | 說明 |
| --- | --- | --- |
| **API 類型** | `OpenAI-compatible` | 標準 `/v1/models` 與 `/v1/chat/completions` 介面 |
| **Base URL** | `[https://cars-saved-analysts-high.trycloudflare.com/v1](https://cars-saved-analysts-high.trycloudflare.com/v1)` | 已啟用 TLS 加密之公開端點 |
| **Model Name** | `Qwen3-32B` | 模型識別名稱（區分大小寫） |
| **API Key** | `uyzlGCpurLzVa_goSeukKlIShyexte75lDmlHZz3ZBo` | Bearer Token 驗證金鑰 |
| **Context Length** | `32768` | 最大支援上下文長度（輸入加輸出總 Token 數） |

---

## 2. 終端機快速連通測試

在撰寫應用程式前，建議先透過 `curl` 驗證網路與金鑰是否正常。第一個指令查詢可用模型列表（回傳 JSON 中包含 `"id":"Qwen3-32B"` 即代表連線成功），第二個指令發送單輪對話測試並關閉思考模式以降低延遲。

### Linux / macOS / WSL 終端機測試

```bash
# 1. Verify endpoint reachability and API key
curl --connect-timeout 5 --max-time 15 \
  "https://cars-saved-analysts-high.trycloudflare.com/v1/models" \
  -H "Authorization: Bearer uyzlGCpurLzVa_goSeukKlIShyexte75lDmlHZz3ZBo"

# 2. Send a test chat completion request (thinking mode disabled)
curl --connect-timeout 5 --max-time 180 \
  "https://cars-saved-analysts-high.trycloudflare.com/v1/chat/completions" \
  -H "Authorization: Bearer uyzlGCpurLzVa_goSeukKlIShyexte75lDmlHZz3ZBo" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen3-32B",
    "messages": [
      {"role": "user", "content": "Introduce yourself in one sentence."}
    ],
    "temperature": 0,
    "max_tokens": 256,
    "chat_template_kwargs": {"enable_thinking": false}
  }'

```

### Windows 命令提示字元（CMD）測試

Windows 原生 `cmd.exe` 需使用 `curl.exe` 並以反斜線跳脫雙引號，請使用以下單行指令測試：

```cmd
curl.exe --connect-timeout 5 --max-time 180 "https://cars-saved-analysts-high.trycloudflare.com/v1/chat/completions" -H "Authorization: Bearer uyzlGCpurLzVa_goSeukKlIShyexte75lDmlHZz3ZBo" -H "Content-Type: application/json" -d "{\"model\": \"Qwen3-32B\", \"messages\": [{\"role\": \"user\", \"content\": \"Introduce yourself in one sentence.\"}], \"temperature\": 0, \"max_tokens\": 256, \"chat_template_kwargs\": {\"enable_thinking\": false}}"

```

---

## 3. Python 程式串接範例

### 標準 OpenAI Python SDK

請先安裝官方套件（`pip install openai`）。若需關閉 `Qwen3-32B` 預設的深度推理鏈（`<think>` 區塊）以加快回應速度，必須透過 `extra_body` 傳遞 `chat_template_kwargs` 參數：

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://cars-saved-analysts-high.trycloudflare.com/v1",
    api_key="uyzlGCpurLzVa_goSeukKlIShyexte75lDmlHZz3ZBo",
    timeout=180.0,
)

# Example 1: Fast direct response (thinking mode disabled)
response = client.chat.completions.create(
    model="Qwen3-32B",
    messages=[
        {"role": "system", "content": "You are a helpful research assistant."},
        {"role": "user", "content": "Summarize the key benefit of systolic arrays in one sentence."},
    ],
    temperature=0.2,
    max_tokens=512,
    extra_body={"chat_template_kwargs": {"enable_thinking": False}},
)
print(response.choices[0].message.content)

# Example 2: Streaming response with thinking mode enabled (default behavior)
stream = client.chat.completions.create(
    model="Qwen3-32B",
    messages=[
        {"role": "user", "content": "Derive the time complexity of standard matrix multiplication."},
    ],
    temperature=0.6,
    max_tokens=2048,
    stream=True,
)
for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        print(delta, end="", flush=True)
print()

```

### Google ADK（Agent Development Kit）整合

若要在 Google ADK 專案中呼叫此共用模型，可透過 `LiteLlm` 轉接器指定 `openai/Qwen3-32B` 與對應的 `api_base`：

```python
from google.adk.agents import LlmAgent
from google.adk.models.lite_llm import LiteLlm

agent = LlmAgent(
    name="SharedQwen3Agent",
    model=LiteLlm(
        model="openai/Qwen3-32B",
        api_base="https://cars-saved-analysts-high.trycloudflare.com/v1",
        api_key="uyzlGCpurLzVa_goSeukKlIShyexte75lDmlHZz3ZBo",
    ),
    instruction="You are a concise technical assistant.",
)

```

---

## 4. 使用規範與注意事項

* **思考模式（`enable_thinking`）與輸出預算：** `Qwen3-32B` 預設開啟推理模式，模型會先生成內部思考過程再輸出最終答案，可能消耗數百至數千個 Token。執行一般摘要、格式轉換或低延遲任務時，建議明確設定 `enable_thinking: False`；執行複雜數學或程式推理時，請將 `max_tokens` 設為 `2048` 以上，避免思考過程尚未結束即遭截斷。
* **多工並發與逾時設定：** 本端點由多位成員共用同一組 GPU 推論實例，請避免同時發送大量高並發請求，並將用戶端 `timeout` 設為 `120` 至 `180` 秒以因應長文本生成。
* **金鑰與網址保密：** 請勿將此 `Base URL` 與 `API Key` 上傳至公開的 GitHub 儲存庫。目前使用的 `trycloudflare.com` 為臨時通道網址，若通道重啟將會配發新網址，屆時請向維護者索取更新後的 `Base URL`。

---

## 5. 通道維護指令（僅限維護者於 `paslab45` 執行）

對外轉發通道由 `paslab45` 上的 `qwen_cf` 與 `qwen_ssh` 兩個背景 `tmux` 工作階段維持。若需檢查通道狀態、查詢目前網址或結束共用並關閉公網入口，可登入 `paslab45` 執行以下指令：

```bash
# Check active bridge sessions
tmux ls

# Retrieve current public Cloudflare URL from log
grep -oE 'https://[a-zA-Z0-9-]+\.trycloudflare\.com' ~/qwen_cf.log | head -n 1

# Close public tunnel and SSH port forwarding when sharing is complete
tmux kill-session -t qwen_cf
tmux kill-session -t qwen_ssh

```
