# Telegram Marketplace Mini App
Существующий HTML/CSS/JavaScript frontend без сборщика. Дизайн, категории и языки сохранены.

Локальный запуск из этой папки: `python -m http.server 8080 --bind 127.0.0.1`. На localhost используется API http://127.0.0.1:8000, на GitHub Pages — прежний https://telegram-marketplace-api.onrender.com.

index.html — экраны; style.css — исходная адаптивная вёрстка; app.js — UI, локализация, API, Telegram SDK и Cloudinary upload.

Сессия содержит access_token. Старые записи без токена потребуют входа заново. Remember me сохраняет её в localStorage, иначе sessionStorage. Telegram-вход требует подписанный initData.

Фото товаров/аватары: Cloudinary dw2vkc5ew, preset telegram_marketplace_unsigned. Документы верификации отправляются backend. API secret на frontend отсутствует.

Проверки: `node --check app.js`, локальные ширины 390 и 1280, опубликованная версия 441 на GitHub Pages. Реальный вход и экраны проверены в Telegram Desktop; владелец подтвердил нормальную работу на телефоне. Отдельная проверка одновременно Android и iPhone не заявляется.

Публичная версия: https://p0werful3.github.io/telegram-marketplace-miniapp/ . Бот: https://t.me/marketplace_diplom_bot . 13 реальных скриншотов сохранены в родительском workspace screenshots/restoration-2026-11-28, в публичный репозиторий не включены.
