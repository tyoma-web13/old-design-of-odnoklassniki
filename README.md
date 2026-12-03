# Old design of Odnoklassniki
<img width="300" height="188" alt="Логотип" src="https://github.com/user-attachments/assets/5216fe10-6422-4b93-8e1d-189ab61af536" />

🇷🇺: 

Old Design of Odnoklassniki (Старый дизайн Одноклассников)

Браузерное расширение (Manifest V3), которое возвращает классическое оформление социальной сети «Одноклассники» (OK.ru) образца 2012–2014 годов.

⚠️ Дисклеймер: Это неофициальное пользовательское расширение, созданное фанатами ретро-интерфейсов. Проект не связан с компанией VK / Одноклассники и не использует её серверные ресурсы — все изменения применяются локально на стороне браузера через CSS и JavaScript. Советуется войти или зарегистрироваться в OK.ru перед использованием.

✨ Что изменено

• Классическая шапка: Возвращена фирменная оранжевая верхняя панель с градиентом и светлыми иконками навигации.
• Старый логотип: Подмена современного логотипа на классический вариант.
• Компактная сетка и рамки: Убраны крупные современные скругления и лишние отступы — карточки постов и блоков снова имеют чёткие границы (1px) и плотную верстку.
• Шрифты и цвета: Применён классический шрифт Tahoma / Arial, возвращены традиционные синие ссылки и объёмные оранжево-серые кнопки.
• Квадратные аватарки и статусы: Аватарки снова имеют аккуратное минимальное скругление, а индикатор «На сайте» выполнен в классическом стиле.
• Чистая лента: Скрыты некоторые современные отвлекающие блоки («Моменты», лишние промо-виджеты).

📦 Установка


Способ 1. Из каталога расширений (рекомендуется)

• Opera / Яндекс Браузер: Страница расширения в Opera Add-ons (ссылка будет добавлена после прохождения модерации).

Способ 2. Ручная установка (Режим разработчика)

Подходит для Google Chrome, Яндекс Браузера, Opera, Microsoft Edge, Brave и других браузеров на базе Chromium:
1. Скачайте ZIP-архив в репозитории (old-odnoklassniki.zip → download raw file) и распакуйте его в любую удобную папку.
2. Откройте страницу управления расширениями в вашем браузере:
	• Chrome / Edge / Brave: chrome://extensions/
	• Яндекс Браузер: browser://extensions/
	• Opera: opera://extensions/
3. В правом верхнем углу включите Режим разработчика (Developer mode).
4. Нажмите кнопку Загрузить распакованное расширение (Load unpacked) и выберите распакованную папку с файлами проекта.
5. Откройте или обновите вкладку с ok.ru.

📁 Структура проекта
old-design-of-odnoklassniki/
├── manifest.json       # Конфигурация расширения (Manifest V3)
├── styles.css          # Основные стили старого интерфейса
├── script.js           # Скрипт для динамических элементов и подмены текстов
├── old-logo.png        # Графика старого логотипа
└── icons/              # Иконки расширения (16x16, 48x48, 64x64, 128x128)

🤝 Участие в разработке (Contributing)

Верстка сайта периодически обновляется, поэтому некоторые элементы могут отображаться в новом стиле. Если вы заметили баг или хотите улучшить оформление отдельных разделов (Музыка, Сообщения, Профиль):
1. Сделайте Fork репозитория.
2. Внесите правки в styles.css или script.js.
3. Создайте Pull Request с кратким описанием изменений или откройте Issue со скриншотом проблемы.

🇬🇧🇺🇸:

Old Design of Odnoklassniki (Old Design of Odnoklassniki)

Browser extension (Manifest V3) that brings back the classic design of the social network “Odnoklassniki” (OK.ru) from 2012–2014.

⚠️ Disclaimer: This is an unofficial user extension created by fans of retro interfaces. The project is not affiliated with VK / Odnoklassniki and does not use its server resources — all changes are applied locally on the browser side via CSS and JavaScript.

✨ What’s changed

• Classic header: The signature orange top panel with a gradient and light navigation icons has been restored.

• Old logo: The modern logo has been replaced with the classic version.

• Compact grid and frames: Large modern rounded corners and unnecessary padding have been removed — post and block cards once again have clear borders (1px) and dense layout.

• Fonts and colors: The classic Tahoma / Arial font has been used, and the traditional blue links and volumetric orange‑gray buttons have been restored.

• Square avatars and statuses: The avatars once again feature a neat, minimal rounding, and the “On the site” indicator is designed in a classic style.

• Clean feed: Some modern distracting blocks have been hidden (“Moments”, unnecessary promo widgets).

📦 Installation

Method 1. From the extension catalog (recommended)

• Opera / Yandex Browser: Extension page in Opera Add‑ons (the link will be added after it passes moderation).

Method 2. Manual installation (Developer mode)

Suitable for Google Chrome, Yandex Browser, Opera, Microsoft Edge, Brave and other Chromium‑based browsers:

1. Download the ZIP archive from the repository (old-odnoklassniki.zip → download raw file) and unzip it to any convenient folder.

2. Open the extensions management page in your browser:

• Chrome / Edge / Brave: chrome://extensions/

• Yandex Browser: browser://extensions/

• Opera: opera://extensions/

3. Turn on Developer mode in the upper-right corner.

4. Click the Load unpacked extension button and select the unpacked folder with the project files.

5. Open or update the tab from ok.ru .

, Project structure

old-design-of-odnoklassniki/
├── manifest.json      # Extension Configuration (Manifest V3)
├── styles.css         # Basic styles of the old interface
├── script.js          # Script for dynamic elements and text replacement
├── old-logo.png       # Graphics of the old logo
└── icons/             # Extension icons (16x16, 48x48, 64x64, 128x128)

🤝 Contributing to development (Contributing)

The website layout is updated periodically, so some elements may be displayed in a new style. If you notice a bug or want to improve the design of individual sections (Music, Messages, Profile):

1. Fork the repository.
2. Make changes to styles.css or script.js.
3. Create a Pull Request with a brief description of the changes or open an Issue with a screenshot of the problem.
