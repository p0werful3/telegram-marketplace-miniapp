# Telegram Marketplace Mini App
Существующий HTML/CSS/JavaScript frontend без сборщика. Дизайн, категории и языки сохранены.

Локальный запуск из этой папки: `python -m http.server 8080 --bind 127.0.0.1`. На localhost используется API http://127.0.0.1:8000, на GitHub Pages — прежний https://telegram-marketplace-api.onrender.com.

index.html — экраны; style.css — исходная адаптивная вёрстка; app.js — UI, локализация, API, Telegram SDK и Cloudinary upload.

Сессия содержит access_token. Старые записи без токена потребуют входа заново. Remember me сохраняет её в localStorage, иначе sessionStorage. Telegram-вход требует подписанный initData.

Фото товаров/аватары: Cloudinary dw2vkc5ew, preset telegram_marketplace_unsigned. Документы верификации отправляются backend. API secret на frontend отсутствует.

Проверки: `node --check app.js`, локальный вход/каталог/форма объявления, ширины 390 и 1280. Физические устройства и реальные Telegram-клиенты ещё не проверены. Изменения пока не опубликованы.
