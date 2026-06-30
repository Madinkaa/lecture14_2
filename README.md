# Todo List (Next.js)

Простое, красивое и функциональное приложение списка задач на **Next.js 16 + TypeScript + Tailwind CSS**.

## Что сделано

- ✅ Добавление задач (Enter или кнопка)
- ✅ Отметка выполнения (чекбокс с анимацией)
- ✅ Удаление задач (появляется при наведении)
- ✅ Фильтрация: Все / Активные / Выполненные
- ✅ Сохранение в `localStorage`
- ✅ Очистка выполненных задач
- ✅ Адаптивный дизайн (Tailwind CSS)
- ✅ Тёмная тема (авто по системе)

## Запуск локально

```bash
npm install
npm run dev
```

Открыть [http://localhost:3000](http://localhost:3000).

## Следующие шаги (GitHub + Vercel)

### 1. Создать репозиторий на GitHub

**Вариант A — через GitHub CLI (если установлен):**
```bash
gh repo create lecture14_2 --public --source=. --push
```

**Вариант B — вручную:**
1. Зайди на [github.com/new](https://github.com/new)
2. Название: `lecture14_2`
3. Не инициализируй README (уже есть)
4. Скопируй команды для пуша:
```bash
git remote add origin https://github.com/ТВОЙ_НИКНЕЙМ/lecture14_2.git
git branch -M main
git push -u origin main
```

### 2. Задеплоить на Vercel

**Вариант A — через Vercel CLI:**
```bash
npx vercel@latest
```

**Вариант B — через сайт:**
1. Зайди на [vercel.com/new](https://vercel.com/new)
2. Импортируй репозиторий `lecture14_2`
3. Нажми **Deploy**

---

Создано с помощью **Vibe Code** 🚀
