API 類型： OpenAI-compatible

Base URL： [https://cars-saved-analysts-high.trycloudflare.com/v1](https://cars-saved-analysts-high.trycloudflare.com/v1)

Model： Qwen3-32B

API Key： uyzlGCpurLzVa_goSeukKlIShyexte75lDmlHZz3ZBo

from openai import OpenAI

client = OpenAI(
    base_url="https://cars-saved-analysts-high.trycloudflare.com/v1",
    api_key="uyzlGCpurLzVa_goSeukKlIShyexte75lDmlHZz3ZBo",
)

response = client.chat.completions.create(
    model="Qwen3-32B",
    messages=[{"role": "user", "content": "Introduce yourself in one sentence."}],
    temperature=0,
    max_tokens=256,
    extra_body={"chat_template_kwargs": {"enable_thinking": False}},
)
print(response.choices[0].message.content)
