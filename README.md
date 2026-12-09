# Remanga-Store
Інтернет-магазин манги, манхви та маньхуа

Технології
- Python / Django
- Bootstrap 5
- SQLite для локального запуску (база даних за замовчуванням)
- JavaScript (AJAX)

Функціонал
- Каталог товарів з фільтрацією
- Пошук з автодоповненням
- Реєстрація та авторизація
- Персональний список обраних товарів
- Відгуки та рейтинг
- Hero-слайдер на головній

## Як запустити проєкт

```bash
git clone https://github.com/truesentry/Remanga-Store.git
cd Remanga-Store
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Для локальної розробки використовується SQLite; файл бази даних створюється
командою міграцій у корені проєкту.

Віддалене оновлення через GitHub для демонстрації fetch і pull.

Зміни з вебінтерфейсу надходять до робочої копії через git pull.

Пошук у каталозі враховує назву товару та автора.

## Внесення змін

Створюйте короткоживучу гілку для кожної функції та надсилайте її через pull request.
