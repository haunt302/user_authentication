# Описание проекта

Этот проект — небольшой пример веб-приложения на **Django**.  
Он включает регистрацию пользователей, аутентификацию по почте и вход в систему,  
а также простые HTML-шаблоны для отображения страниц.

---

## 🚀 Как запустить проект

1. **Создайте и активируйте виртуальное окружение**, затем установите зависимости:
   ```bash
   python -m venv venv
   source venv/Scripts/activate  # для Windows
   # или
   source venv/bin/activate      # для Linux/MacOS

   pip install -r requirements.txt

   python manage.py migrate

   python manage.py runserver

   После запуска откройте в браузере адрес:
👉 http://127.0.0.1:8000/


📁 Структура проекта

auth_users/   — приложение с логикой авторизации  
templates/    — HTML-шаблоны  
manage.py     — точка входа для команд Django  
requirements.txt — зависимости проекта
