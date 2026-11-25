# SillyTavern বাংলা সেটআপ গাইড

SillyTavern হলো LLM-এর জন্য পাওয়ার ইউজার ফ্রন্টএন্ড — নিজের API দিয়ে চ্যাট, ক্যারেক্টার, গল্প লেখা সব করা যায়।
Original repo: https://github.com/SillyTavern/SillyTavern

## ১. যা যা লাগবে

- Docker ও Docker Compose (Docker Desktop / Docker Engine)
- একটি LLM API — OpenAI API key, অথবা লোকাল Ollama / vLLM সার্ভার (OpenAI-compatible হলেই চলবে)

## ২. সার্ভার চালু করা

```bash
# এই ফোল্ডারে যান
cd sillytavern-bangla

# সার্ভার চালু করুন (ব্যাকগ্রাউন্ডে)
docker compose up -d

# লগ দেখতে চাইলে
docker compose logs -f

# বন্ধ করতে
docker compose down
```

ব্রাউজারে খুলুন: **http://localhost:8000**

প্রথমবার খুললে `config/`, `data/`, `plugins/`, `extensions/` ফোল্ডার নিজে থেকেই তৈরি হবে।

## ৩. API সংযোগ (LLM জোড়া দেওয়া)

1. SillyTavern খুলে উপরে **API Connections** (প্লাগ আইকন) চাপুন।
2. **API** ড্রপডাউন থেকে আপনার প্রোভাইডার বেছে নিন:
   - **OpenAI** — API key দিন, মডেল বেছে নিন (যেমন `gpt-4o-mini`)
   - **OpenAI Compatible / Custom** — লোকাল সার্ভারের ঠিকানা দিন, যেমন Ollama `http://localhost:11434/v1` বা vLLM `http://localhost:8000/v1`
3. **Connect** চাপুন — "Connected" দেখালেই তৈরি।

> SillyTavern নিজে কোনো মডেল চালায় না — মডেল চালায় আপনার API প্রোভাইডার (OpenAI, Ollama, vLLM ইত্যাদি)।

## ৪. বাংলা ক্যারেক্টার আমদানি

1. বাম মেনু থেকে **Character Management** খুলুন।
2. **Import** > **Import Character JSON** বেছে `bangla-characters.json` ফাইলটি দিন।
   (ফাইলে ২টি কার্ড আছে — বাংলা শিক্ষক ও খবর সারাংশকারী। একবারে একটি করে import করতে হলে ফাইলটি খুলে একটি কার্ড আলাদা করে নিন।)
3. ক্যারেক্টার বেছে চ্যাট শুরু করুন — প্রথম বার্তাটি বাংলায় আসবে।

## ৫. সমস্যা হলে

| সমস্যা | সমাধান |
|---|---|
| `localhost:8000` খুলছে না | `docker compose ps` দিয়ে দেখুন কন্টেইনার `healthy` কি না; `docker compose logs` দেখুন |
| API connect হচ্ছে না | API key / base URL ঠিক আছে কি না দেখুন; লোকাল সার্ভার (Ollama/vLLM) চালু আছে কি না দেখুন |
| ডেটা হারিয়ে গেল | `data/` ফোল্ডার ব্যাকআপ রাখুন — সব চ্যাট ও ক্যারেক্টার ওখানেই থাকে |
| পোর্ট 8000 ব্যস্ত | `docker-compose.yml`-এর `ports:`-এ `"8000:8000"` বদলে `"8001:8000"` করুন |

বিস্তারিত ডক্স: https://docs.sillytavern.app/
