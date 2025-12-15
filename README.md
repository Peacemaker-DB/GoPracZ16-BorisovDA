# Практическое задание № 16 Борисов Денис Александрович ЭФМО-01-25

Цели:

1.	Освоить интеграционное тестирование REST API: проверка «маршрут → хендлер → сервис → репозиторий → реальная БД».
2.	Научиться поднимать изолированную тестовую среду БД в Docker.
3.	Освоить 2 подхода к инфраструктуре тестов:
o	A. Локальная среда через docker-compose (просто и наглядно).
o	B. Программный подъём контейнеров через testcontainers-go (изолировано и удобно для CI).
4.  Научиться инициализировать схему БД (миграции/auto-migrate), сидировать тестовые данные, очищать окружение.
5.  Внедрить интеграционные проверки CRUD-эндпоинтов (статусы, заголовки, JSON-ответы, эффекты в БД).


# Выполнение практического задания.

1. Структура проекта

  Для выполнения практической работы была сделана следующая структура проекта

<img width="207" height="402" alt="image" src="https://github.com/user-attachments/assets/20cf05f7-61b5-4bd2-8c58-c3d69fd75c11" />

2.	Модель данных.
  Для реализации практики была написана модель в файл note.go

  <img width="223" height="230" alt="image" src="https://github.com/user-attachments/assets/264837a8-8c0d-4246-a4fd-9e5ef9f76e00" />

3. Postgres репозиторий.
   
 Для выполнения практики была написана файл postgres.go. В котором реализован CRUD для обработки заметок при помощи Postgres-контейнера.
  Фрагмент фаайла

  <img width="585" height="1102" alt="image" src="https://github.com/user-attachments/assets/3bc0f28a-83f2-4386-b0b7-9d3755ff008c" />

4. Миграция.

   Для реализациии миграции в Postgres-контейнера, был написан файл 001_create_notes.sql

  <img width="393" height="161" alt="image" src="https://github.com/user-attachments/assets/9236494a-78de-44cc-ad3f-c39686f6c732" />

5. Docker-Compose

  Для реализации контейнеризации практики был написан файл docker-compose.yml

  <img width="455" height="315" alt="image" src="https://github.com/user-attachments/assets/7100e57c-f9e1-4a7b-9c16-fea01bbca1b4" />

6. Uni-тестирование

  Для тестирования был написан файл notes_integration_test.go
  Фрагмент файла, функция для проверки подключения к БД

<img width="648" height="690" alt="image" src="https://github.com/user-attachments/assets/f494f7a7-5a43-4e30-9927-827a2c5a4033" />

# Тестирование

  Для проверки работоспособности был запущен контейнер в Docker:

  <img width="823" height="139" alt="image" src="https://github.com/user-attachments/assets/1bce8894-7f27-4d7f-8f1c-4eb46f4039d9" />

  Выполнение тестов:
  Тест на запуск и подключение к контейнеру, а также создание заметки

  <img width="643" height="574" alt="image" src="https://github.com/user-attachments/assets/969b13cb-dd73-4a6f-b9b2-aaa1cb90f079" />

  Тест на получение одной и всех заметок

  <img width="637" height="497" alt="image" src="https://github.com/user-attachments/assets/1ba50b75-1513-477f-b58b-7955cdd7b5e1" />

  Тест на обновление и удаление заметок, а также обращение к несуществующей заметке

  <img width="635" height="777" alt="image" src="https://github.com/user-attachments/assets/9872e8e9-89b4-4f3d-b42d-481c17032f12" />

