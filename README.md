🚀 Skills-App - Документация

https://img.shields.io/badge/Status-%25D0%25B2%2520%25D0%25B0%25D0%25BA%25D1%2582%25D0%25B8%25D0%25B2%25D0%25BD%25D0%25BE%25D0%25B9%2520%25D1%2580%25D0%25B0%25D0%25B7%25D1%2580%25D0%25B0%25D0%25B1%25D0%25BE%25D1%2582%25D0%25BA%25D0%25B5-orange
https://img.shields.io/badge/Stack-HTML%252FCSS%252FJS-blue
https://img.shields.io/badge/License-MIT-green

Skills-App — это веб-приложение для управления и отслеживания профессиональных навыков, построенное на чистом стеке HTML, CSS и JavaScript.
📋 О проекте

Skills-App помогает пользователям систематизировать свои профессиональные навыки, отслеживать прогресс в обучении и визуализировать свой рост в различных технологиях и компетенциях.
🌟 Ключевые возможности

    📊 Визуализация навыков - интуитивные графики и диаграммы

    🎯 Отслеживание прогресса - мониторинг улучшения навыков со временем

    📈 Планирование развития - постановка целей и roadmap

    🔍 Категоризация - группировка навыков по категориям и технологиям

🏗️ Текущее состояние разработки
✅ Реализовано

    Базовая структура проекта и навигация

    Главная страница с обзором навыков

    Система добавления новых навыков

    Локальное хранение данных (localStorage)

    Адаптивный дизайн

    Базовая визуализация прогресса

🚧 В активной разработке

    Система уровней владения навыками

    Детальная статистика и аналитика

    Цели и план развития

    Экспорт данных в PDF/Resume

    Система достижений и бейджей

📅 В планах

    Интеграция с GitHub для автоматического сбора навыков

    PWA (Progressive Web App) версия

    Оффлайн-режим

    Синхронизация между устройствами

🗂️ Структура проекта
text

skills-app/
├── index.html              # Главная страница - Обзор навыков
├── add-skill.html          # Добавление нового навыка
├── statistics.html         # Статистика и аналитика (в разработке)
├── goals.html             # Цели и план развития (в разработке)
├── css/
│   ├── style.css          # Главные стили
│   ├── components/        # Стили компонентов
│   │   ├── skills-grid.css
│   │   ├── progress-bars.css
│   │   └── forms.css
│   ├── layout/            # Стили layout
│   │   ├── header.css
│   │   ├── navigation.css
│   │   └── footer.css
│   └── responsive.css     # Адаптивные стили
├── js/
│   ├── app.js             # Инициализация приложения
│   ├── skills-manager.js  # Управление навыками
│   ├── storage.js         # Работа с localStorage
│   ├── charts.js          # Визуализация данных (в разработке)
│   ├── router.js          # Навигация
│   └── utils.js           # Вспомогательные функции
├── assets/
│   ├── images/            # Иконки, изображения
│   │   ├── icons/         # Иконки технологий
│   │   └── ui/            # UI элементы
│   └── fonts/             # Шрифты
└── docs/                  # Документация
    └── README.md

🚀 Быстрый старт
Установка и запуск
bash

# Клонирование репозитория
git clone https://github.com/your-username/skills-app.git
cd skills-app

# Запуск (выберите один из способов)

Способ 1: Live Server (рекомендуется)
bash

# Установите расширение Live Server для VS Code
# Нажмите "Go Live" в правом нижнем углу
# Приложение откроется на http://localhost:5500

Способ 2: Python сервер
bash

python -m http.server 8000
# Откройте http://localhost:8000

Способ 3: Прямое открытие

    Просто откройте index.html в браузере

💡 Использование
Добавление навыка

    Перейдите на страницу "Добавить навык"

    Заполните информацию:

        Название навыка (например: "JavaScript")

        Категория (Frontend, Backend, DevOps и т.д.)

        Уровень владения (1-10)

        Дата начала изучения

        Описание (опционально)

    Нажмите "Сохранить"

Просмотр навыков

    На главной странице отображается сетка всех навыков

    Цветовая индикация уровня владения

    Быстрый просмотр прогресса

    Фильтрация по категориям

Управление данными

    Все данные хранятся локально в вашем браузере

    Автоматическое сохранение при изменении

    Возможность сброса данных (в настройках)

🔧 Для разработчиков
Архитектура данных
javascript

// Структура навыка
const skillSchema = {
    id: "string",           // UUID
    name: "string",         // Название навыка
    category: "string",     // Категория
    level: "number",        // Уровень 1-10
    targetLevel: "number",  // Целевой уровень
    startDate: "string",    // Дата начала изучения
    lastPracticed: "string", // Дата последней практики
    description: "string",  // Описание
    tags: ["array"],        // Теги
    resources: ["array"],   // Ресурсы для изучения
    isLearning: "boolean"   // В активном изучении
}

// Пример данных
const exampleSkill = {
    id: "js-skill-001",
    name: "JavaScript",
    category: "Frontend",
    level: 7,
    targetLevel: 9,
    startDate: "2023-01-15",
    lastPracticed: "2024-01-20",
    description: "Modern JavaScript including ES6+ features",
    tags: ["programming", "web", "frontend"],
    resources: ["MDN", "JavaScript.info"],
    isLearning: true
}

Основные JavaScript модули
skills-manager.js
javascript

class SkillsManager {
    constructor() {
        this.skills = [];
        this.loadSkills();
    }
    
    // Добавление нового навыка
    addSkill(skillData) {
        const newSkill = {
            id: this.generateId(),
            ...skillData,
            createdAt: new Date().toISOString()
        };
        
        this.skills.push(newSkill);
        this.saveSkills();
        return newSkill;
    }
    
    // Обновление уровня навыка
    updateSkillLevel(skillId, newLevel) {
        const skill = this.skills.find(s => s.id === skillId);
        if (skill) {
            skill.level = newLevel;
            skill.lastPracticed = new Date().toISOString();
            this.saveSkills();
        }
    }
    
    // Получение навыков по категории
    getSkillsByCategory(category) {
        return this.skills.filter(skill => skill.category === category);
    }
}

storage.js
javascript

class StorageManager {
    static STORAGE_KEYS = {
        SKILLS: 'skills-app-skills',
        SETTINGS: 'skills-app-settings',
        USER: 'skills-app-user'
    };
    
    // Сохранение навыков
    static saveSkills(skills) {
        try {
            localStorage.setItem(this.STORAGE_KEYS.SKILLS, JSON.stringify(skills));
            return true;
        } catch (error) {
            console.error('Ошибка сохранения:', error);
            return false;
        }
    }
    
    // Загрузка навыков
    static loadSkills() {
        try {
            const data = localStorage.getItem(this.STORAGE_KEYS.SKILLS);
            return data ? JSON.parse(data) : [];
        } catch (error) {
            console.error('Ошибка загрузки:', error);
            return [];
        }
    }
}

🎨 UI Components
Сетка навыков

    Компонент: skills-grid

    Функции: Отображение всех навыков в адаптивной сетке

    Особенности: Цветовая индикация уровня, hover-эффекты

Прогресс-бар

    Компонент: progress-bar

    Функции: Визуализация уровня владения

    Варианты: Линейный, круговой, с анимацией

Формы

    Компонент: skill-form

    Функции: Добавление и редактирование навыков

    Валидация: Проверка обязательных полей

🚧 Roadmap разработки
Версия 1.0 (Текущая)

    Базовая CRUD функциональность

    Локальное хранение данных

    Адаптивный дизайн

Версия 1.1 (В разработке)

    Детальная статистика

    Система целей

    Экспорт в резюме

    Уведомления о практике

Версия 2.0 (Планируется)

    PWA возможности

    Оффлайн-режим

    GitHub интеграция

    Расширенная аналитика

🤝 Участие в разработке

Мы приветствуем вклад в развитие Skills-App!
Начало работы

    Форкните репозиторий

    Создайте feature-ветку: git checkout -b feature/amazing-feature

    Закоммитьте изменения: git commit -m 'Add amazing feature'

    Запушьте ветку: git push origin feature/amazing-feature

    Откройте Pull Request

Области для контрибьютинга

    🐛 Исправление багов - проверка Issues

    💡 Новые фичи - предложения по улучшению

    🎨 UI/UX улучшения - дизайн и usability

    📚 Документация - улучшение docs

    🔧 Оптимизация - производительность и кодовая база

Стандарты кода

    HTML: Semantic HTML5

    CSS: БЭМ методология, CSS переменные

    JavaScript: ES6+, модульная архитектура

    Коммиты: Conventional Commits

🐛 Известные проблемы

    ⚠️ Лимит localStorage - при большом количестве навыков

    ⚠️ Нет оффлайн-работы - требуется интернет для некоторых функций

    ⚠️ Ограниченная визуализация - базовые графики

📞 Поддержка и контакты

    Issues: Сообщить о проблеме

    Discussions: Обсуждение идей

    Project Board: Трекер прогресса

📄 Лицензия

Этот проект распространяется под лицензией MIT. Подробнее в файле LICENSE.

Skills-App © 2024 - Ваш персональный трекер профессионального роста. Присоединяйтесь к разработке! 🚀
