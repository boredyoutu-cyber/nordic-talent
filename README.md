# Nordic Talent – Rekruttering Landingsside (Next.js + Tailwind)

## Kurulum
1. Node.js 18+ kurun.
2. Bağımlılıkları yükleyin:
   ```bash
   npm install
   ```
3. Geliştirme sunucusu:
   ```bash
   npm run dev
   ```
   Tarayıcıda http://localhost:3000

## ATS Embed
- Teamtailor/Recman/Recruitee panelinizden **embed** kodunu alın.
- `app/page.js` dosyasında `id="ats-embed"` alanına yapıştırın.
- Dilerseniz "Gå til karriereside" butonunun href'ine dış kariyer URL'sini koyun.

## Dağıtım (Vercel)
- Vercel hesabı açın.
- Bu projeyi GitHub’a gönderin ve Vercel ile bağlayın.
- Vercel otomatik yapılandırır ve alan adınızı bağlayabilirsiniz.

## GDPR
- Personvernerklæring ve Cookies sayfalarını ayrı sayfa olarak ekleyin:
  - `app/personvern/page.js`
  - `app/cookies/page.js`