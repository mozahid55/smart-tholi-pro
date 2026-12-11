Smart Tholi PRO — Complete Professional Site (Domain + Real Database Ready)
=========================================================================

এটা ফাইনাল প্রফেশনাল প্যাকেজ। এডমিন প্যানেলসহ পুরো সাইট, রিয়েল ডাটাবেজ + কাস্টম ডোমেইন কানেক্ট করার জন্য রেডি।

WHAT'S INSIDE
-------------
- Home + Shop + Product Page + Cart + Checkout (COD / bKash / Nagad + TrxID, জেলা সিলেক্ট, 11-digit মোবাইল চেক)
- Admin Panel: Dashboard, Products, Categories, Orders, Customers, Zila / Delivery Charge, Coupons, Landing Pages, Basic Edit, Marketing & Tracking (FB Pixel + CAPI, TikTok Pixel, Search Console), Notifications, Settings
- Landing Page Builder: Product Picker + Countdown + FAQ + Offer
- src/main.tsx: Supabase থাকলে Supabase, না থাকলে localStorage — সাইট কখনো বন্ধ হবে না
- supabase/schema.sql: রিয়েল ডাটাবেজের টেবিল
- netlify.toml / vercel.json: ডেপ্লয় রেডি

STEP 1 — SUPABASE (FREE, 5 মিনিট) — রিয়েল ডাটাবেজ
---------------------------------------------------
1. supabase.com > Start your project > New Project (Free)
2. Project URL + anon key কপি করুন (Settings > API)
3. SQL Editor > New Query > supabase/schema.sql-এর পুরো কোড পেস্ট > Run
4. Storage > New Bucket > নাম: product-images > Public: ON

STEP 2 — NETLIFY-তে ডেপ্লয় (FREE)
----------------------------------
1. এই ফোল্ডারটা GitHub-এ আপলোড করুন (smart-tholi-pro নামে repo)
2. netlify.com > Add new site > Import from GitHub > repo সিলেক্ট
   Build command: npm run build | Publish directory: dist
3. Site Settings > Environment variables > Add:
   VITE_SUPABASE_URL = আপনার Supabase URL
   VITE_SUPABASE_ANON_KEY = আপনার anon key
4. Trigger deploy > Clear cache and deploy site
5. লিংক পাবেন: https://smart-tholi.netlify.app
   Vercel-এ চাইলে একইভাবে vercel.com থেকে Import করুন।

STEP 3 — CUSTOM DOMAIN কানেক্ট (প্রফেশনাল)
--------------------------------------------
ডোমেইন কিনুন: Hostever / Namecheap / GoDaddy থেকে, যেমন smarttholi.com বা smarttholi.com.bd
তারপর Netlify-তে:
1. Site Settings > Domain management > Add a domain > আপনার ডোমেইন লিখুন > Verify
2. Netlify আপনাকে ৪টা DNS দেখাবে — ডোমেইন যেখান থেকে কিনেছেন সেখানে DNS / Nameserver-এ বসান:
   (Netlify DNS ব্যবহার করলে Nameserver ৪টা বসালেই হবে — সবচেয়ে সহজ)
   অথবা External DNS: A Record @ -> 75.2.60.5, CNAME www -> smart-tholi.netlify.app
3. ৫-৩০ মিনিট অপেক্ষা করুন — HTTPS / SSL অটো চালু হবে (Let's Encrypt)
4. Primary domain সেট করুন: www.smarttholi.com বা smarttholi.com
Vercel-এও একই: Project > Settings > Domains > Add

STEP 4 — ADMIN LOGIN + প্রথম সেটআপ
--------------------------------------
1. সাইট খুলে Account / Admin-এ যান, Admin লগইন করুন
2. Admin > Basic Edit: লোগো + কালার সেট করুন
3. Admin > Zila: ঢাকা ৬০৳ / বাইরে ১২০৳ চেক করুন, চাইলে বদলান
4. Admin > Products > Add Product: আসল প্রোডাক্ট, দাম, ছবি দিন
5. Admin > Marketing & Tracking: Facebook Pixel ID + TikTok Pixel ID বসান
6. Footer > WhatsApp নাম্বার (01984-479348) চেক করুন
7. একটা টেস্ট অর্ডার দিন (নিজের নাম্বারে), WhatsApp-এ অর্ডার আসে কিনা দেখুন

PROFESSIONAL CHECKLIST (লঞ্চের আগে)
--------------------------------------
[ ] ডোমেইন কানেক্ট + HTTPS (তালা চিহ্ন) চালু
[ ] Supabase Env Var দেওয়া + schema.sql Run করা
[ ] ডেমো প্রোডাক্ট ডিলিট করে আসল প্রোডাক্ট দেওয়া
[ ] Facebook Pixel + TikTok Pixel বসানো
[ ] Google Search Console-এ ডোমেইন ভেরিফাই
[ ] WhatsApp নাম্বার + bKash/Nagad নাম্বার ঠিক আছে কিনা
[ ] COD / রিটার্ন পলিসি ফুটারে লেখা

SUPPORT / NEXT STEP
-------------------
- Supabase-এর বদলে Firebase চাইলে বলুন, ওই ভার্সন বানিয়ে দিবো।
- ডোমেইন কিনে ফেললে ডোমেইন নামটা দিন — DNS সেটিংসটা আপনার ডোমেইনের জন্য মিলিয়ে লিখে দিবো।
