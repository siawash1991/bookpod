# REFINED_PLAN — BookPod پلتفرم خلاصه کتاب و پادکست
*Orchestrated by هوشنگ خان — نسخه دقیق برای Kilo Agent*

---

## 🏗️ تصمیمات فنی نهایی

| لایه | انتخاب | دلیل |
|------|--------|------|
| Framework | Next.js 14 (App Router) | SSR/SSG برای SEO + سرعت بالا |
| Styling | Tailwind CSS + Shadcn/ui | سریع، RTL-ready |
| Database | Neon PostgreSQL (free tier) | Serverless، مقیاس‌پذیر، رایگان |
| ORM | Prisma | Type-safe، migrations آسان |
| Auth | NextAuth.js v5 | ساده، Google+Email |
| Payments | Stripe | استاندارد صنعت |
| Deploy | Vercel (free tier) | CI/CD خودکار با GitHub |
| Email | Resend (free tier) | ۳۰۰۰ ایمیل/ماه رایگان |
| Language | TypeScript | Type-safety برای تیم آینده |

---

## 📊 Database Schema کامل

```sql
-- Users
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(255),
  image TEXT,
  plan VARCHAR(20) DEFAULT 'free', -- free | premium
  summaries_used INT DEFAULT 0,
  summaries_reset_at TIMESTAMP DEFAULT NOW(),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Books
CREATE TABLE books (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(500) NOT NULL,
  title_fa VARCHAR(500),
  author VARCHAR(255) NOT NULL,
  cover_url TEXT,
  category VARCHAR(100), -- business | psychology | science | biography | philosophy
  year INT,
  pages INT,
  goodreads_rating DECIMAL(3,2),
  amazon_url TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Podcasts
CREATE TABLE podcasts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  show_name VARCHAR(500) NOT NULL,
  host VARCHAR(255),
  episode_title VARCHAR(500),
  episode_number INT,
  duration_minutes INT,
  spotify_url TEXT,
  cover_url TEXT,
  category VARCHAR(100),
  published_at DATE,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Summaries (برای هر دو نوع)
CREATE TABLE summaries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  content_type VARCHAR(10) NOT NULL, -- book | podcast
  book_id UUID REFERENCES books(id),
  podcast_id UUID REFERENCES podcasts(id),
  language VARCHAR(5) DEFAULT 'fa', -- fa | en
  summary_text TEXT NOT NULL,
  key_points JSONB, -- array of strings
  takeaways JSONB, -- main lessons
  reading_time_minutes INT DEFAULT 5,
  is_premium BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW()
);

-- User Saved Items
CREATE TABLE saved_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  summary_id UUID REFERENCES summaries(id) ON DELETE CASCADE,
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, summary_id)
);
```

---

## 🔌 API Endpoints

```
GET  /api/summaries          — لیست خلاصه‌ها (pagination, filter, search)
GET  /api/summaries/[id]     — خلاصه تکی
GET  /api/books              — لیست کتاب‌ها
GET  /api/podcasts           — لیست پادکست‌ها
POST /api/auth/...           — NextAuth endpoints
GET  /api/user/saved         — ذخیره‌شده‌های کاربر
POST /api/user/saved         — ذخیره خلاصه
GET  /api/user/profile       — پروفایل کاربر
POST /api/stripe/checkout    — شروع پرداخت
POST /api/stripe/webhook     — webhook پرداخت
```

---

## 📅 Task Breakdown

### هفته ۱ — Foundation (فاز ۱ — برای Kilo)
- [ ] `npx create-next-app@latest bookpod --typescript --tailwind --app`
- [ ] نصب dependencies: prisma, @prisma/client, shadcn-ui, next-auth
- [ ] تنظیم Neon DB + Prisma schema (schema بالا را بساز)
- [ ] اجرای migrations اولیه
- [ ] ساخت seed data: ۵ کتاب + ۳ پادکست + خلاصه‌های آزمایشی
- [ ] API routes: GET /api/summaries و GET /api/summaries/[id]
- [ ] صفحه اصلی (/) با grid از خلاصه‌ها
- [ ] صفحه خلاصه (/summary/[id])

### هفته ۲ — Auth + UI (فاز ۲)
- [ ] NextAuth.js setup (Google + Email magic link)
- [ ] صفحه ورود (/login)
- [ ] Navigation با وضعیت ورود
- [ ] جستجو (search bar)
- [ ] فیلتر بر اساس category
- [ ] دکمه "ذخیره" برای کاربران ورود کرده

### هفته ۳ — Paywall + Stripe (فاز ۳)
- [ ] Stripe integration
- [ ] صفحه قیمت‌گذاری (/pricing)
- [ ] paywall logic: ۳ خلاصه رایگان/ماه
- [ ] صفحه داشبورد کاربر (/dashboard)
- [ ] ایمیل خوش‌آمدگویی (Resend)

### هفته ۴ — محتوا + Deploy (فاز ۴)
- [ ] ۱۰ خلاصه کتاب کامل (فارسی)
- [ ] ۵ خلاصه پادکست (فارسی)
- [ ] SEO: metadata، OG images
- [ ] Deploy به Vercel
- [ ] تنظیم domain

---

## ⚠️ ریسک‌ها

| ریسک | احتمال | راه‌حل |
|------|--------|--------|
| محتوای کافی نداشتن برای MVP | بالا | ابتدا با ۵ خلاصه دستی شروع کن |
| مشکل پرداخت در ایران | بالا | اول بدون Stripe، با فرم ثبت‌نام دستی شروع کن |
| RTL issues | متوسط | از `dir="rtl"` در layout و tailwind RTL plugin |
| Neon cold start | پایین | connection pooling در Prisma |

---

## ✅ Definition of Done — MVP

- [ ] حداقل ۵ خلاصه کتاب قابل مشاهده
- [ ] ورود با Google کار می‌کند
- [ ] paywall بعد از ۳ خلاصه نمایش می‌دهد
- [ ] روی Vercel با domain deploy شده
- [ ] Core Web Vitals: LCP < 2.5s

---

## 🤖 Prompt فاز ۱ برای Kilo Agent

```
Build a Next.js 14 book/podcast summary platform called BookPod.

REQUIREMENTS:
1. Initialize Next.js 14 with TypeScript, Tailwind CSS, App Router
2. Install and configure: prisma, @prisma/client, @shadcn/ui
3. Set up Prisma schema with these tables: users, books, podcasts, summaries, saved_items
   (see REFINED_PLAN.md for full SQL schema)
4. Create Neon DB connection (use DATABASE_URL from .env)
5. Run prisma migrate dev --name init
6. Create seed.ts with: 3 books (Atomic Habits, Zero to One, Naval Almanack), 2 podcasts (Lex Fridman #400, Tim Ferriss #500)
7. Build API routes: GET /api/summaries (list), GET /api/summaries/[id] (single)
8. Build home page (/) showing summary cards in a responsive RTL grid
9. Build summary detail page (/summary/[id]) with full content

STYLE: Clean, modern, dark theme option, RTL-ready for Persian text.
LANGUAGE: All UI text should be bilingual (Persian primary, English secondary).

When done, commit everything and run: openclaw system event --text "BookPod Phase 1 complete — Next.js setup, DB, API, home page, summary page done" --mode now
```

---

*پلن دقیق‌شده توسط هوشنگ خان | آماده برای Kilo Agent*
