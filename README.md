# SillyTavern Bangla — পাওয়ার ইউজারদের LLM চ্যাট ফ্রন্টএন্ড, বাংলায়

SillyTavern Docker সেটআপ + ২টি তৈরি বাংলা ক্যারেক্টার কার্ড, built on **SillyTavern/SillyTavern**.

- **Original repo:** https://github.com/SillyTavern/SillyTavern (LLM Frontend for Power Users)
- **Docs:** https://docs.sillytavern.app/installation/docker/

## কী আছে / What is inside

- `docker-compose.yml` — upstream-এর অফিসিয়াল compose ফাইলের বাংলা-মন্তব্যসহ সংস্করণ: `ghcr.io/sillytavern/sillytavern:latest` ইমেজ, পোর্ট 8000, config/data/plugins/extensions ভলিউম, healthcheck সহ।
- `bangla-characters.json` — ২টি তৈরি বাংলা ক্যারেক্টার কার্ড (SillyTavern character-card ফরম্যাট): **বাংলা শিক্ষক** (বাংলা টিউটর) ও **খবর সারাংশকারী** (Bangla news summarizer)।
- `setup-bangla.md` — বাংলায় ধাপে ধাপে সেটআপ গাইড: Docker চালানো, API সংযোগ, ক্যারেক্টার আমদানি।

## যা ঠিক করা হয়েছে / What was fixed

- Upstream-এর Docker সেটআপ শুধু ইংরেজি ডক্সে ছড়ানো — এখানে একটাই ফাইলে রেডি compose: `docker compose up` দিলেই সার্ভার ওঠে, আলাদা করে `docker run` ফ্ল্যাগ মনে রাখতে হয় না।
- Upstream-এ কোনো বাংলা ক্যারেক্টার নেই — দুটি বাংলা ক্যারেক্টার কার্ড বানানো হয়েছে, যেগুলো সরাসরি SillyTavern-এ import করা যায় (নাম, বর্ণনা, ব্যক্তিত্ব, প্রথম বার্তা, উদাহরণ-সংলাপসহ)।
- ইমেজের নাম আন্দাজে লেখা হয়নি — `ghcr.io/sillytavern/sillytavern` GitHub Container Registry API দিয়ে যাচাই করা হয়েছে (ট্যাগ `latest`, `1.10.8` সহ); ভলিউম পাথ ও healthcheck upstream ডক্স থেকে নেওয়া।

## ব্যবহার / How to use

```bash
# 1. Docker চালু আছে কি না দেখুন
docker --version && docker compose version

# 2. সার্ভার চালু করুন (এই ফোল্ডার থেকে)
docker compose up -d

# 3. ব্রাউজারে খুলুন
# http://localhost:8000
```

তারপর `setup-bangla.md` দেখে API (OpenAI / Ollama / অন্য OpenAI-compatible) সংযোগ করুন, আর `bangla-characters.json` থেকে ক্যারেক্টার import করুন।

বন্ধ করতে:

```bash
docker compose down
```
