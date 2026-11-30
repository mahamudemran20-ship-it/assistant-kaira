# Kaira — Merged App

`public/index.html` হলো আপনার আগের Kaira অ্যাপ (full-screen অ্যানিমেটেড Kaira, ভয়েস, ব্যবসা, কন্টাক্ট, Supabase সিঙ্ক) আর তার সাথে নতুন ট্যাব: কাজ (Tasks), মেমোরি, নোট, আরও (সংযোগ, ডিভাইস, নিরাপত্তা)।

## শুধু ফ্রন্টএন্ড (Netlify ইত্যাদি)
`public` ফোল্ডারটা হোস্ট করুন। AI চলবে Supabase লগইনের মাধ্যমে, আগের মতো।

## Node সার্ভার (Render)
1. `npm install`, তারপর `.env.example` কপি করে `.env` বানিয়ে `OPENAI_API_KEY` দিন।
2. `npm start` → http://localhost:3000
3. Render-এ `render.yaml` দিয়ে ডিপ্লয় করুন, `OPENAI_API_KEY` secret হিসেবে দিন।
Supabase সংযুক্ত না থাকলে অ্যাপ নিজে থেকে সার্ভারের `/api/chat` ব্যবহার করে।

## সীমাবদ্ধতা
- Google, Facebook, WhatsApp সংযুক্ত নয়। কল, SMS, WhatsApp লিংক খুলে দেয়।
- কাজ, নোট, মেমোরি ব্রাউজারে থাকে; Supabase সংযুক্ত থাকলে সিঙ্ক হয়।
- `.env` বা API key কখনো GitHub-এ দেবেন না।

## AI চালু করা (জরুরি)
Supabase-এ `kaira-ai` নামে একটি Edge Function ডিপ্লয় করা আছে। এটা চালাতে:
1. Supabase → Edge Functions → Secrets-এ `ANTHROPIC_API_KEY` (অথবা `OPENAI_API_KEY`) যোগ করুন।
2. অ্যাপে কন্টাক্ট ট্যাব → "ক্লাউডে সংযোগ" চেপে Supabase ইমেইল-পাসওয়ার্ড দিয়ে লগইন করুন।

## সবচেয়ে সহজ উপায়: অ্যাপের ভেতরেই API key
"আরও" ট্যাব → AI সেটিংস → Gemini / ChatGPT / Claude বেছে API key বসিয়ে ✓ চাপুন, তারপর "পরীক্ষা করুন"। key শুধু ওই ডিভাইসের ব্রাউজারে থাকে। Supabase বা Node সার্ভার ছাড়াই চলে।
