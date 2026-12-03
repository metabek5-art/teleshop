# STAYL.UZ — Professional Sneaker E-Commerce

## 1–11. GitHub, Vercel, Telegram Bot va Supabase Sozlash Yo'riqnomasi

1. **GitHub'da repository yaratish:** `stayl-uz` nomli repository oching.
2. **Loyihani GitHub'ga yuklash:**
   ```bash
   git init
   git add .
   git commit -m "feat: initial Stayl.uz release"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/stayl-uz.git
   git push -u origin main
   ```
3. **Vercel akkauntga kirish:** `https://vercel.com` saytiga kiring.
4. **GitHub repository'ni Vercel'ga ulash:** **Add New -> Project -> stayl-uz** ni tanlang.
5. **Environment Variables:** **Vercel -> Project -> Settings -> Environment Variables** bo'limiga quyidagilarni kiriting:
   - `BOT_TOKEN` = Telegram bot tokeni (`@BotFather`)
   - `CHAT_ID` = Buyurtmalar yuboriladigan Telegram chat/kanal/guruh ID
   - `SUPABASE_URL` = Supabase loyiha URL manzili
   - `SUPABASE_ANON_KEY` = Supabase `anon` public kaliti
   - `SUPABASE_SERVICE_ROLE_KEY` = Supabase `service_role` maxfiy kaliti (faqat backend `api/order.js` uchun)
6. **Deploy va Redeploy:** Deploy qiling. Keyin **Redeploy** orqali yangi o'zgaruvchilarni faollashtiring.
7. **Yangi kodlarni qayta deploy qilish:** `git push origin main` bajarilganda Vercel avtomatik yangi deploy qiladi.
