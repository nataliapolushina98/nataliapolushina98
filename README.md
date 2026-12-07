 
### Наталия Полушина

QA-инженер с опытом ручного тестирования веб-сайтов и мобильного приложения iSpring Learn.  
Тестирую функциональность, интерфейсы, кроссбраузерность, адаптивность и API.  
Составляю тестовую документацию, регистрирую дефекты и участвую в подготовке релизов.

**Йошкар-Ола, Россия**  
Email: `nataliapolushina98@mail.ru`  
Telegram: `@avenathalie`  
GitHub: `[ссылка на GitHub]`  
Резюме: `[ссылка на резюме]`

---

## Проекты

### 1. Тестирование мобильного приложения iSpring Learn

**Тип продукта:** мобильное LMS-приложение для корпоративного обучения.  
**Платформы:** Android, iOS.  
**Инструменты:** `[Android Studio, ADB, Logcat, Charles Proxy, Postman, Figma, Jira/YouTrack — укажите фактические]`.

**Что тестировала:**

- Авторизацию и восстановление доступа.
- Навигацию по разделам приложения.
- Просмотр и прохождение курсов.
- Прохождение тестов и отображение результатов.
- Загрузку, открытие и воспроизведение учебных материалов.
- Уведомления и напоминания.
- Офлайн-режим и синхронизацию данных.
- Обновление приложения и работу после обновления.
- Отображение интерфейса на разных устройствах и разрешениях экрана.

**Результат:**

- Подготовила `[N]` чек-листов и `[N]` тест-кейсов.
- Выявила и задокументировала `[N]` дефектов.
- Участвовала в проверке `[N]` релизов и выпуске нескольких новых фич.
- Проводила регрессионное тестирование перед выпуском обновлений.

**Материалы:**

- [Чек-лист по мобильному приложению](./iSpring-Learn/checklist-mobile.md)
- [Тест-кейсы](./iSpring-Learn/test-cases.md)
- [Баг-репорты](./iSpring-Learn/bug-reports.md)
- [Отчет о тестировании релиза](./iSpring-Learn/release-report.md)

---

### 2. Тестирование веб-сайтов iSpring

**Тип продукта:** корпоративный сайт и веб-сервисы компании.  
**Инструменты:** Chrome, Firefox, Safari `[укажите фактические браузеры]`, Chrome DevTools, Figma.

**Что тестировала:**

- Функциональность ключевых страниц и пользовательских сценариев.
- Формы, валидацию полей, авторизацию и регистрацию.
- Навигацию, фильтры, поиск, ссылки и переходы между страницами.
- Соответствие интерфейса макетам Figma.
- Адаптивность на desktop, tablet и mobile.
- Кроссбраузерность в разных браузерах.
- Ошибки в консоли браузера и сетевые запросы через DevTools.

**Результат:**

- Подготовила `[N]` тест-кейсов и чек-листов.
- Выявила `[N]` дефектов UI, верстки и функциональности.
- Проводила регрессионное тестирование перед релизами.

**Материалы:**

- [Чек-лист веб-сайта](./web-testing/checklist-web.md)
- [Тест-кейсы](./web-testing/test-cases.md)
- [Баг-репорты](./web-testing/bug-reports.md)

---

### 3. Тестирование REST API в Postman

**Цель проекта:** продемонстрировать навыки тестирования API, работы с запросами, ответами и валидацией данных.  
**API:** `[укажите реальный API, например JSONPlaceholder или Swagger Petstore]`.  
**Инструменты:** Postman, JSON, HTTP.

**Что проверяла:**

- Статус-коды ответов: 200, 201, 400, 401, 404, 500.
- Структуру и типы данных в JSON-ответах.
- Корректность создания, получения, изменения и удаления данных.
- Обработку некорректных запросов и обязательных полей.
- Авторизацию и работу с токенами `[если есть]`.
- Негативные сценарии и граничные значения.

**Результат:**

- Создала Postman-коллекцию из `[N]` запросов.
- Подготовила `[N]` позитивных и негативных проверок.
- Задокументировала найденные несоответствия и риски.

**Материалы:**

- [Чек-лист API]([./api-testing/api-checklist.md](https://github.com/nataliapolushina98/nataliapolushina98/blob/main/my-folder/%D0%9F%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0%20%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D0%BE%D0%B2%20%D0%B2%20postman.pdf))
- [Тест-кейсы API](./api-testing/api-test-cases.md)
- [Примеры баг-репортов по API](./api-testing/api-bug-reports.md)

---

## Примеры артефактов

### Пример тест-кейса

**ID:** TC-001  
**Название:** Проверка успешной авторизации в мобильном приложении  
**Предусловия:** Приложение установлено, пользователь зарегистрирован.  
**Шаги:**

1. Открыть приложение.
2. Нажать «Войти».
3. Ввести корректный email и пароль.
4. Нажать «Войти».

**Ожидаемый результат:**  
Пользователь авторизован, открывается главный экран приложения, отображаются доступные курсы.

**Фактический результат:** `[указать при выполнении]`  
**Статус:** Pass / Fail  
**Приоритет:** High

---

### Пример баг-репорта

**Заголовок:** При вводе некорректного email в форме авторизации не отображается сообщение об ошибке.

**Окружение:**  
- Устройство: `[например, Xiaomi Redmi Note 12]`
- ОС: Android 14
- Версия приложения: `[указать]`
- Сеть: Wi-Fi / мобильный интернет

**Шаги воспроизведения:**

1. Открыть экран авторизации.
2. Ввести email в неверном формате, например `test@test`.
3. Ввести корректный пароль.
4. Нажать «Войти».

**Ожидаемый результат:**  
Отображается сообщение: «Введите корректный email».

**Фактический результат:**  
Сообщение об ошибке не отображается, форма не отправляется либо поведение некорректно.

**Severity:** Major  
**Priority:** High  
**Статус:** Open  

**Вложения:** скриншот, видеозапись, лог Logcat или HAR-файл.

---

### Пример чек-листа

| № | Проверка | Результат |
|---|---|---|
| 1 | Приложение открывается без ошибок | Pass |
| 2 | Экран авторизации отображается корректно | Pass |
| 3 | Авторизация с корректными данными проходит успешно | Pass |
| 4 | При неверном пароле отображается понятная ошибка | Pass |
| 5 | Курс открывается и воспроизводится без сбоев | Pass |
| 6 | Прогресс прохождения курса сохраняется | Pass |
| 7 | Приложение корректно работает без интернета | Pass |
| 8 | После восстановления сети данные синхронизируются | Pass |
| 9 | Интерфейс корректно отображается на маленьком экране | Pass |
| 10 | Уведомления приходят и открывают нужный раздел | Pass |

---

## Структура репозитория

```text
qa-portfolio/
├── README.md
├── iSpring-Learn/
│   ├── checklist-mobile.md
│   ├── test-cases.md
│   ├── bug-reports.md
│   └── release-report.md
├── web-testing/
│   ├── checklist-web.md
│   ├── test-cases.md
│   └── bug-reports.md
├── api-testing/
│   ├── postman-collection.json
│   ├── api-checklist.md
│   ├── api-test-cases.md
│   └── api-bug-reports.md
└── screenshots/
    ├── mobile/
    └── web/
```

---
## Инструменты и технологии

### Тестирование API

<p align="left">
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman" />
  <img src="https://img.shields.io/badge/REST_API-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="REST API" />
  <img src="https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white" alt="JSON" />
  <img src="https://img.shields.io/badge/HTTP-5C2D91?style=for-the-badge&logo=http&logoColor=white" alt="HTTP" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
</p>

### Мобильное тестирование

<p align="left">
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="iOS" />
  <img src="https://img.shields.io/badge/Fiddler-1E88E5?style=for-the-badge&logo=progress&logoColor=white" alt="Fiddler" />
</p>

### Веб-тестирование

<p align="left">
  <img src="https://img.shields.io/badge/Chrome_DevTools-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome DevTools" />
  <img src="https://img.shields.io/badge/Google_Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Google Chrome" />
  <img src="https://img.shields.io/badge/Firefox-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Firefox" />
  <img src="https://img.shields.io/badge/Safari-006CFF?style=for-the-badge&logo=safari&logoColor=white" alt="Safari" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
</p>

### Дизайн и тестовая документация

<p align="left">
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white" alt="Figma" />
  <img src="https://img.shields.io/badge/Test_Cases-4CAF50?style=for-the-badge&logo=checkmarx&logoColor=white" alt="Test Cases" />
  <img src="https://img.shields.io/badge/Checklists-4CAF50?style=for-the-badge&logo=checkmarx&logoColor=white" alt="Checklists" />
  <img src="https://img.shields.io/badge/Bug_Reports-E53935?style=for-the-badge&logo=bugatti&logoColor=white" alt="Bug Reports" />
</p>

### Управление задачами и документацией

<p align="left">
  <img src="https://img.shields.io/badge/YouTrack-000000?style=for-the-badge&logo=youtrack&logoColor=white" alt="YouTrack" />
  <img src="https://img.shields.io/badge/Confluence-172B4D?style=for-the-badge&logo=confluence&logoColor=white" alt="Confluence" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

---
