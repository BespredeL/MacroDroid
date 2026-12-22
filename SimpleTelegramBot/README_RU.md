# 🤖 Простой Telegram Бот

[![Readme EN](https://img.shields.io/badge/README-EN-blue.svg)](./README.md)
[![Readme RU](https://img.shields.io/badge/README-RU-blue.svg)](./README_RU.md)
[![GitHub license](https://img.shields.io/badge/license-MIT-458a7b.svg)](../LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-BespredeL%2FMacroDroid-181717?logo=github&logoColor=white)](https://github.com/BespredeL/MacroDroid)
[![MacroDroid](https://img.shields.io/badge/MacroDroid-Template%20Store-orange.svg)](https://templates.macrodroid.com/user/94)

**Многофункциональный. Безопасный. Гибкий.**

Мощный Telegram-бот для удалённого управления Android-устройством с помощью [MacroDroid](https://www.macrodroid.com/). Отлично подходит как для
трекера, так и для полноценной панели управления.

📲 **[Открыть в MacroDroid](https://templates.macrodroid.com/view/25355)** ·
📥 **[Скачать макрос](./Simple_Telegram_Bot.macro)** ·
👤 **[Все макросы BespredeL](https://templates.macrodroid.com/user/94)**

---

## 🔐 Основные возможности

- Авторизация по Telegram ID
- Отключение при несанкционированном доступе
- Поддержка пользовательских команд
- Информация об устройстве (батарея, ОЗУ, модель)
- Геолокация через GPS
- Поиск телефона по звуку/вспышке
- Пересылка уведомлений и SMS
- Отклонение/вызов звонков
- Фото злоумышленника при неверном PIN
- Многоязычный интерфейс
- Автосохранение медиа и документов
- Сохранение текстовых заметок
- Проверка ссылок через VirusTotal *(нужен ключ)*
- Чат с ИИ DeepSeek *(нужен ключ)*

---

## 🛠️ Инструкция по настройке

1. Откройте Telegram и найдите `@BotFather`
2. Введите команду `/newbot`
3. Укажите имя и логин бота
4. Скопируйте API Token
5. Вставьте его в переменную `apiToken` макроса
6. Активируйте макрос и выполните "Test Macro"
   ✅ Готово!

---

## 💬 Команды по умолчанию

| Команда                  | Описание                 |
|--------------------------|--------------------------|
| `/start`                 | Проверка доступа         |
| `/help`                  | Все команды              |
| `/device_info`           | Информация об устройстве |
| `/geo_position`          | Геолокация               |
| `/sound_search`          | Звук для поиска          |
| `/reject_call`           | Отклонить вызов          |
| `/call_to +1234567890`   | Вызов номера             |
| `/note текст`            | Сохранить заметку        |
| `/check_url https://...` | Проверка ссылки          |
| `/deepseek_clear`        | Очистить чат с ИИ        |
| Любое сообщение          | Ответ ИИ *(DeepSeek)*    |

---

## 🌍 Поддержка языков

Встроенные словари позволяют переключать язык интерфейса (EN/RU).

---

## ⚙️ Примечания

- Требуются разрешения (камера, геолокация и пр.)
- MacroDroid не должен выгружаться системой
- По умолчанию некоторый функционал отключен. Для включения активируйте необходимые триггеры
- [Ключ VirusTotal](https://www.virustotal.com)
- [Токен DeepSeek](https://openrouter.ai/deepseek/deepseek-chat-v3-0324:free)

---

## 🧩 Примеры применения

- Трекер устройства
- Панель управления
- Пересылка звонков и SMS
- Telegram-чатбот с ИИ
- Центр запуска макросов

---

## 🙏 Благодарности

- **@vavlut** - тестирование, багрепорты
