# Mate Food

Лендінг і робоче демо сервісу замовлення їжі Mate Food (статичний сайт, без збірки).

## Файли
- `index.html` — уся сторінка (HTML, CSS, JS)
- `og.png` — картинка для прев'ю посилання (1200×630)
- `favicon.svg` — іконка вкладки
- `vercel.json` — налаштування Vercel

## Деплой
1. Створіть репозиторій на GitHub і завантажте всі файли з цієї папки в корінь.
2. На vercel.com натисніть **Add New → Project**, виберіть репозиторій.
3. Framework Preset: **Other**. Build Command і Output Directory залиште порожніми. Натисніть **Deploy**.
4. Після деплою скопіюйте адресу сайту (наприклад `https://mate-food.vercel.app`).
5. У `index.html` замініть усі `https://YOUR-DOMAIN.vercel.app` на свою адресу (їх 3: `og:url`, `og:image`, `twitter:image`), зробіть commit. Vercel задеплоїть оновлення автоматично.
6. Telegram кешує прев'ю: щоб оновити його, надішліть посилання боту @WebpageBot.
