# خطوة لازم تعملها في Supabase قبل ما تجرب البرنامج

روح لـ Supabase Dashboard → مشروعك → **SQL Editor** → الصق الكود ده واعمل Run:

```sql
create table if not exists public.contacts (
  id text not null,
  user_id uuid not null references auth.users(id) on delete cascade,
  data jsonb not null,
  updated_at timestamptz not null default now(),
  primary key (user_id, id)
);

alter table public.contacts enable row level security;

create policy "select own contacts" on public.contacts
  for select using (auth.uid() = user_id);

create policy "insert own contacts" on public.contacts
  for insert with check (auth.uid() = user_id);

create policy "update own contacts" on public.contacts
  for update using (auth.uid() = user_id);

create policy "delete own contacts" on public.contacts
  for delete using (auth.uid() = user_id);
```

هيا دي هتعمل جدول `contacts` وتفعّل حماية (RLS) بحيث كل مستخدم يشوف ويعدّل بياناته هو بس، مفيش حد يقدر يشوف بيانات حساب تاني.

## بخصوص تأكيد البريد الإلكتروني
لو عايز المستخدم يقدر يدخل على طول بعد إنشاء الحساب من غير ما يأكد بريده الإلكتروني (أسرع للتجربة)، روح لـ:
**Authentication → Settings → Email Auth** وقفّل خيار "Confirm email". لو سايبها شغالة، المستخدم هيحتاج يفتح بريده ويأكد الحساب الأول قبل ما يقدر يدخل.

## اللي اتعمل في البرنامج
- شاشة دخول/تسجيل **إجبارية** — مفيش طريقة تدخل البرنامج من غيرها.
- كل حساب (بريد إلكتروني) بياناته منفصلة تمامًا محليًا وعلى Supabase — تقدر تعمل كذا حساب وتنقل بينهم بتسجيل الخروج والدخول بحساب تاني.
- أي تعديل (إضافة/تعديل/حذف جهة اتصال) بيتحفظ محليًا فورًا زي ما هو، وبعدها بيترفع في الخلفية لـ Supabase من غير ما يبطئ البرنامج (فيه تأخير بسيط 900 ملي ثانية بيجمع فيه التعديلات المتلاحقة في رفعة واحدة).
- زرار دائري تحت في ركن الشاشة: وهو بيرفع البيانات بيتقدم دائريًا مع نسبة مئوية، ولما يخلص يتحول لعلامة ✓ صح. تقدر كمان تدوس عليه في أي وقت لعمل مزامنة يدوية فورية (سحب ورفع).
- زرار "مزامنة الآن" داخل الإعدادات كمان بيعمل نفس الحاجة.

## ملاحظة أمان
مفتاح الـ `anon`/`publishable` اللي بعتهولي متوقع إنه يظهر في كود الواجهة الأمامية — ده طبيعي وآمن **بشرط** إن سياسات RLS اللي فوق دي شغالة، لأنها هي اللي بتمنع أي مستخدم من قراءة أو تعديل بيانات حساب تاني.
