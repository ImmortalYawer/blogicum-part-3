# Блогикум. Часть 3

Учебное приложение на Django: публикации и изображения, профили, комментарии, пагинация и страницы ошибок.

## Локальный запуск

Требуется Python 3.12. Создайте и активируйте виртуальное окружение, затем запустите:

```bash
python -m pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py createsuperuser
python blogicum/manage.py runserver
```

Категории и местоположения можно добавить через панель администратора по адресу `/admin/`.
Локальные письма сохраняются в `blogicum/sent_emails/`. Дамп базы, загруженные файлы и письма в репозиторий не входят. Для постоянного окружения задайте `DJANGO_SECRET_KEY`.

## Проверка

```bash
python -m pytest
flake8 blogicum
```
