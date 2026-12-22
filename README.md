# testRepo2

Учебный проект на Spring Boot: работа с RabbitMQ, паттерн «Заместитель» (Proxy), дженерики, Stream API и рефлексия.

## Стек

- Java 17
- Spring Boot 3.2.2 (Web, AMQP)
- Lombok
- Maven (wrapper в комплекте)

## Запуск

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

Linux / macOS:

```bash
sh mvnw spring-boot:run
```

Приложение запускается на порту `7777`.

## Тесты

```powershell
.\mvnw.cmd test
```

## API

| Метод | Путь | Параметры |
|---|---|---|
| GET | `/producer` | `empName`, `empId` (обязательные) |

Пример: `http://localhost:7777/producer?empName=Ivan&empId=1`

Сейчас эндпоинт выполняет учебные примеры и выводит результаты в консоль. Сообщение в RabbitMQ он пока не отправляет.

## Настройки

Файл `src/main/resources/application.properties`:

| Параметр | Назначение |
|---|---|
| `server.port` | Порт приложения |
| `demo.rabbitmq.exchange` | Имя exchange |
| `demo.rabbitmq.queue` | Имя очереди |
| `demo.rabbitmq.routingkey` | Ключ маршрутизации |

Подключение к RabbitMQ задаётся в `RabbitMQConfig.java`; параметры `spring.rabbitmq.*` на него сейчас не влияют.

## Структура

Код находится в `src/main/java/com/example/demo5`:

- `RabbitMQConfig`, `RabbitMQSender`, `RabbitMQWebController`: RabbitMQ и REST-контроллер
- `Connector*`, `MyServer`: прокси с проверкой аргументов и ленивой инициализацией
- `Project`, `RealProject`, `ProxyProject`: прокси с отложенной загрузкой
- `Cell`, `Empty`, `Mine`, `EmptyProxy`, `MineProxy`: прокси для ячеек игрового поля
- `Container`, `MyList`: примеры дженериков
- `Employee`, `Employeemain`: модели данных
- `Car`: класс для тренировки работы с Git
