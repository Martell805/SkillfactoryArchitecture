# Задание 1. Рефакторинг системы управления онлайн-курсами

---

## 1. Краткий анализ исходной системы

Исходная система построена вокруг единственного класса **CourseManager**, который страдает от следующих проблем:

| # | Проблема                                           | Описание                                                                                                             |
|---|----------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| 1 | **God Object / нарушение SRP**                     | `CourseManager` одновременно создаёт курсы, хранит данные, считает оценки, отправляет уведомления и выполняет оплату |
| 2 | **Нарушение OCP при создании курсов**              | Условные конструкции `if/else if` для типов курсов — добавление нового типа требует изменения существующего кода     |
| 3 | **Жёстко зафиксированный алгоритм расчёта оценки** | Единый метод для всех курсов, нельзя поменять алгоритм без изменения класса                                          |
| 4 | **Тесная связанность с механизмом уведомлений**    | Прямые вызовы `sendEmail(...)` внутри бизнес-методов                                                                 |
| 5 | **Прямая зависимость от внешнего платёжного API**  | Конкретные классы внешней платёжной системы вызываются из бизнес-логики                                              |
| 6 | **Дублирование логики**                            | Похожие действия повторяются в разных методах класса                                                                 |

---

## 2. Предлагаемая архитектура

### 2.1 Используемые паттерны

1. **Factory Method** — создание курсов разных типов
2. **Strategy** — алгоритм расчёта итоговой оценки
3. **Observer** — механизм уведомлений
4. **Adapter** — изоляция платёжной системы

---

### 2.2 Диаграмма классов (UML)

```mermaid
classDiagram
    class Course {
        <<abstract>>
        +String id
        +String title
        +GradingStrategy gradingStrategy
        +addStudent(Student) void
        +calculateGrade(Student) float
        +getType() String
    }

    class OnlineCourse {
        +getType() String
    }

    class OfflineCourse {
        +getType() String
    }

    class Student {
        +String id
        +String name
        +String email
    }

    Course <|-- OnlineCourse
    Course <|-- OfflineCourse

    class CourseFactory {
        <<abstract>>
        +createCourse(title) Course
    }

    class OnlineCourseFactory {
        +createCourse(title) OnlineCourse
    }

    class OfflineCourseFactory {
        +createCourse(title) OfflineCourse
    }

    CourseFactory <|-- OnlineCourseFactory
    CourseFactory <|-- OfflineCourseFactory
    CourseFactory ..> Course : creates

    class GradingStrategy {
        <<interface>>
        +calculate(results) float
    }

    class WeightedAverageGrading {
        +calculate(results) float
    }

    class PassFailGrading {
        +calculate(results) float
    }

    class ExamOnlyGrading {
        +calculate(results) float
    }

    GradingStrategy <|.. WeightedAverageGrading
    GradingStrategy <|.. PassFailGrading
    GradingStrategy <|.. ExamOnlyGrading
    Course --> GradingStrategy : uses

    class NotificationObserver {
        <<interface>>
        +notify(event, student) void
    }

    class EmailNotifier {
        +notify(event, student) void
    }

    class SmsNotifier {
        +notify(event, student) void
    }

    class PushNotifier {
        +notify(event, student) void
    }

    NotificationObserver <|.. EmailNotifier
    NotificationObserver <|.. SmsNotifier
    NotificationObserver <|.. PushNotifier

    class NotificationService {
        -List~NotificationObserver~ observers
        +subscribe(observer) void
        +unsubscribe(observer) void
        +publish(event, student) void
    }

    NotificationService --> NotificationObserver : notifies

    class PaymentPort {
        <<interface>>
        +pay(studentId, amount) PaymentResult
        +refund(transactionId) bool
    }

    class StripeAdapter {
        -StripeClient client
        +pay(studentId, amount) PaymentResult
        +refund(transactionId) bool
    }

    class PayPalAdapter {
        -PayPalClient client
        +pay(studentId, amount) PaymentResult
        +refund(transactionId) bool
    }

    class StripeClient {
        <<external>>
        +charge(token, amount) Response
    }

    class PayPalClient {
        <<external>>
        +createPayment(data) Response
    }

    PaymentPort <|.. StripeAdapter
    PaymentPort <|.. PayPalAdapter
    StripeAdapter --> StripeClient : wraps
    PayPalAdapter --> PayPalClient : wraps

    class CourseService {
        -CourseRepository repo
        -NotificationService notifier
        -PaymentPort payment
        +enroll(student, course) void
        +completeModule(student, course, result) void
        +purchaseCourse(student, course) PaymentResult
    }

    CourseService --> NotificationService : uses
    CourseService --> PaymentPort : uses
    CourseService --> Course : manages

    class CourseRepository {
        +save(course) void
        +findById(id) Course
        +findAll() List~Course~
    }

    class StudentRepository {
        +save(student) void
        +findById(id) Student
    }

    CourseService --> CourseRepository : uses
    CourseService --> StudentRepository : uses
```

---

## 3. Описание основных классов и их ответственности

### Доменный слой

| Класс                            | Ответственность                                                                      |
|----------------------------------|--------------------------------------------------------------------------------------|
| `Course` (abstract)              | Базовая сущность курса; хранит список студентов и делегирует расчёт оценки стратегии |
| `OnlineCourse` / `OfflineCourse` | Конкретные типы курсов со своей спецификой                                           |
| `Student`                        | Данные студента (без логики)                                                         |

### Паттерн Factory Method — создание курсов

| Класс                      | Ответственность                                            |
|----------------------------|------------------------------------------------------------|
| `CourseFactory` (abstract) | Объявляет фабричный метод `createCourse()`                 |
| `OnlineCourseFactory`      | Создаёт `OnlineCourse` с нужными настройками по умолчанию  |
| `OfflineCourseFactory`     | Создаёт `OfflineCourse` с нужными настройками по умолчанию |

> Добавление нового типа курса = создание нового подкласса фабрики. Существующий код не меняется.

### Паттерн Strategy — алгоритм расчёта оценки

| Класс                         | Ответственность                                |
|-------------------------------|------------------------------------------------|
| `GradingStrategy` (interface) | Контракт: метод `calculate(results)`           |
| `WeightedAverageGrading`      | Взвешенное среднее домашних заданий и экзамена |
| `PassFailGrading`             | Зачёт/незачёт по порогу                        |
| `ExamOnlyGrading`             | Оценка только по итоговому экзамену            |

> Каждый курс получает нужную стратегию при создании. Алгоритм меняется без изменения `Course`.

### Паттерн Observer — уведомления

| Класс                              | Ответственность                                                                                  |
|------------------------------------|--------------------------------------------------------------------------------------------------|
| `NotificationObserver` (interface) | Контракт: метод `notify(event, student)`                                                         |
| `EmailNotifier`                    | Отправка email                                                                                   |
| `SmsNotifier`                      | Отправка SMS                                                                                     |
| `PushNotifier`                     | Push-уведомление                                                                                 |
| `NotificationService`              | Хранит список подписчиков; публикует события (`ENROLLED`, `GRADE_CALCULATED`, `PAYMENT_SUCCESS`) |

> `CourseService` вызывает `notifier.publish(...)` — он не знает, кто конкретно получает событие. Добавление нового канала = новый класс-наблюдатель.

### Паттерн Adapter — платёжная система

| Класс                     | Ответственность                                        |
|---------------------------|--------------------------------------------------------|
| `PaymentPort` (interface) | Единый контракт для бизнес-логики: `pay()`, `refund()` |
| `StripeAdapter`           | Переводит вызовы `PaymentPort` → API Stripe            |
| `PayPalAdapter`           | Переводит вызовы `PaymentPort` → API PayPal            |

> `CourseService` зависит только от `PaymentPort`. Смена провайдера = смена адаптера через DI.

### Сервисный и инфраструктурный слой

| Класс               | Ответственность                                           |
|---------------------|-----------------------------------------------------------|
| `CourseService`     | Оркестрирует бизнес-операции: запись, прохождение, оплата |
| `CourseRepository`  | CRUD для курсов (изолирует хранилище)                     |
| `StudentRepository` | CRUD для студентов                                        |

---

## 4. Таблица: проблемы → решения

| Проблема                                                | Решение                                                                                                          | Используемый паттерн                     | Обоснование                                                                                   |
|---------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|------------------------------------------|-----------------------------------------------------------------------------------------------|
| `CourseManager` нарушает SRP — содержит всё сразу       | Выделены отдельные классы: `CourseService`, `NotificationService`, репозитории, адаптеры                         | Разделение ответственности (принцип SRP) | Каждый класс имеет одну причину для изменения                                                 |
| Создание курсов через `if/else if`, нарушение OCP       | Иерархия `CourseFactory` с фабричным методом `createCourse()`                                                    | **Factory Method**                       | Новый тип курса = новая фабрика без изменения существующего кода                              |
| Алгоритм расчёта оценки жёстко зафиксирован             | Интерфейс `GradingStrategy`, реализуемый разными классами; курс хранит ссылку на стратегию                       | **Strategy**                             | Алгоритм подменяется в runtime или при конфигурации без изменения `Course`                    |
| Уведомления встроены в бизнес-логику (`sendEmail(...)`) | `NotificationService` с реестром `NotificationObserver`-ов; `CourseService` только публикует события             | **Observer**                             | Бизнес-логика не знает о конкретных каналах; добавление канала не затрагивает `CourseService` |
| Прямая зависимость от конкретного платёжного API        | Интерфейс `PaymentPort` + адаптеры `StripeAdapter`, `PayPalAdapter`                                              | **Adapter**                              | `CourseService` зависит от абстракции; смена провайдера не меняет бизнес-код                  |
| Дублирование логики в разных методах                    | Общая логика вынесена в `CourseService`; повторяющиеся операции (поиск студента/курса) делегируются репозиториям | DRY + выделение сервисного слоя          | Единое место для каждой операции; репозитории исключают дублирование запросов к хранилищу     |

---

## 5. Краткий вывод

Исходная система страдала от концентрации всех обязанностей в одном классе (`God Object`), что делало её негибкой и трудно расширяемой.

Предложенная архитектура решает каждую из выявленных проблем за счёт четырёх паттернов проектирования:

- **Factory Method** закрывает код от изменений при добавлении типов курсов;
- **Strategy** делает алгоритм расчёта оценки сменным без правки доменного класса;
- **Observer** полностью развязывает бизнес-логику и механизм уведомлений;
- **Adapter** изолирует зависимость от конкретного платёжного провайдера за единым интерфейсом.

Принципы **SRP**, **OCP**, **DRY** и **KISS** соблюдены: каждый класс имеет одну ответственность, расширение системы не требует изменения существующего кода, дублирование устранено через репозитории и сервисный слой.