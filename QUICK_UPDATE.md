# ⚡ Быстрое обновление GitHub - 3 способа

## ✅ Способ 1: Готовый скрипт (самый простой)

Я создал скрипт `update_github.sh`. Запустите его:

```bash
cd "/Users/zalogudachi/Downloads/Архив/WebUnit-economik"
./update_github.sh
```

Если попросит пароль - используйте **Personal Access Token** (см. ниже как создать).

Или с токеном сразу:
```bash
./update_github.sh YOUR_GITHUB_TOKEN
```

---

## ✅ Способ 2: Через веб-интерфейс GitHub (без токена)

1. Откройте: https://github.com/kreemchek/regerg24
2. Нажмите **"Add file"** → **"Upload files"**
3. Перетащите эти файлы:
   - `index.html`
   - `script.js`
   - `styles.css`
   - `commission.xlsx`
4. Сообщение коммита: `v2.0: Поиск товаров + Excel + Новый дизайн`
5. Нажмите **"Commit changes"**

**Готово!** Через 1-2 минуты сайт обновится.

---

## ✅ Способ 3: Через Git с токеном

### Создайте Personal Access Token:

1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token (classic)
3. Выберите scope: **repo** (все галочки в разделе repo)
4. Скопируйте токен (показывается только раз!)

### Обновите репозиторий:

```bash
cd "/Users/zalogudachi/Downloads/Архив/WebUnit-economik"

# Файлы уже в git (я их подготовил)
# Просто запушите с токеном:
git push https://YOUR_TOKEN@github.com/kreemchek/regerg24.git main
```

**Замените YOUR_TOKEN на ваш токен!**

---

## 🎯 Все готово!

Я уже:
- ✅ Инициализировал git репозиторий
- ✅ Добавил все файлы (index.html, script.js, styles.css, commission.xlsx)
- ✅ Создал коммит
- ✅ Настроил remote на ваш репозиторий

**Вам осталось только запушить!** Используйте любой из 3 способов выше.

---

## 📋 Проверка после обновления

После push подождите 1-2 минуты и проверьте:
- https://kreemchek.github.io/regerg24/
- Должно быть поле "🔍 Поиск товара" в начале формы
- Консоль браузера (F12) должна показать: `App version: 2.0`

