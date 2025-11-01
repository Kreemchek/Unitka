# 🚀 Обновление GitHub Pages

## Инструкция по обновлению репозитория на GitHub

Ваш старый сайт: https://kreemchek.github.io/regerg24/

## Шаги для обновления:

### 1. Подготовка файлов

Убедитесь, что у вас есть:
- ✅ `index.html` - с полем поиска товаров
- ✅ `script.js` - с функциями поиска и загрузки Excel
- ✅ `styles.css` - с обновленными стилями для Telegram
- ✅ `commission.xlsx` - ваш Excel файл с товарами (переименован из `сomission.xlsx`)

### 2. Загрузка на GitHub

#### Вариант A: Через веб-интерфейс GitHub

1. Откройте репозиторий: https://github.com/kreemchek/regerg24
2. Нажмите **"Add file"** → **"Upload files"**
3. Перетащите все файлы (или выберите):
   - `index.html`
   - `script.js`
   - `styles.css`
   - `commission.xlsx` (важно!)
   - `.htaccess` (опционально)
4. Нажмите **"Commit changes"**
5. Дождитесь обновления GitHub Pages (обычно 1-2 минуты)

#### Вариант B: Через Git командную строку

```bash
# Перейдите в папку проекта
cd "/Users/zalogudachi/Downloads/Архив/WebUnit-economik"

# Если репозиторий еще не инициализирован:
git init
git remote add origin https://github.com/kreemchek/regerg24.git

# Добавьте все файлы
git add index.html script.js styles.css commission.xlsx .htaccess

# Коммит с описанием
git commit -m "Обновление: добавлен поиск товаров и загрузка Excel"

# Отправьте на GitHub
git push -u origin main
# или
git push -u origin master
```

### 3. Важные файлы для загрузки:

**Обязательные:**
- `index.html` - главная страница
- `script.js` - логика приложения
- `styles.css` - стили
- `commission.xlsx` - база товаров (для автоматической загрузки)

**Опциональные (для информации):**
- `README.md`
- `DEPLOYMENT.md`
- `PRODUCTS_LOAD.md`
- `.htaccess` - для отключения кеша (работает только на Apache)

### 4. Проверка обновления

После загрузки:

1. Подождите 1-2 минуты (GitHub Pages обновляется с задержкой)
2. Откройте: https://kreemchek.github.io/regerg24/
3. Нажмите **Ctrl+Shift+R** (Windows) или **Cmd+Shift+R** (Mac) для жесткой перезагрузки
4. Проверьте:
   - ✅ В начале формы должно быть поле "🔍 Поиск товара и автозаполнение комиссии"
   - ✅ При вводе текста появляется список товаров
   - ✅ При выборе товара заполняется комиссия

### 5. Обновление URL в BotFather

Если сайт обновился:

1. Откройте @BotFather
2. Выберите вашего бота
3. Найдите команду для редактирования Web App
4. Убедитесь, что URL правильный:
   ```
   https://kreemchek.github.io/regerg24/
   ```
5. Если нужно, временно измените URL (добавьте `?v=2.0`), сохраните, затем верните обратно

### 6. Очистка кеша Telegram

После обновления на GitHub:

1. Закройте Web App в Telegram полностью
2. Подождите 2-3 минуты
3. Откройте заново через бота
4. Должно появиться уведомление "🎉 Обновление!" с информацией о поиске

---

## 🔍 Проверка работы поиска

После обновления проверьте консоль браузера (F12 → Console):

Должно быть:
```
App version: 2.0 - Updated interface with product search
✅ Поле поиска найдено и доступно
База товаров загружена: X товаров
```

Если товары не загружаются:
1. Проверьте, что файл `commission.xlsx` загружен на GitHub
2. Проверьте, что файл находится в корне репозитория (не в подпапке)
3. Проверьте формат Excel файла (должны быть колонки: Название, Комиссия)

---

## 📝 Быстрая команда для обновления

```bash
cd "/Users/zalogudachi/Downloads/Архив/WebUnit-economik"
git add index.html script.js styles.css commission.xlsx
git commit -m "v2.0: Поиск товаров + Excel загрузка + Улучшенный дизайн"
git push
```

