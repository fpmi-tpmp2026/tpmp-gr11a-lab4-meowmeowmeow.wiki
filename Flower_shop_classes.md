## Диаграмма классов (Class Diagram)

<img width="1299" height="605" alt="Classes diagram flower market drawio" src="https://github.com/user-attachments/assets/1197eca1-dd83-4fde-807d-b779a479aae3" />

### Назначение:
Описывает структуру приложения: классы, атрибуты, методы и связи.
Для реализации на языке C — структуры данных и файловую структуру проекта.

### Класс Flower (Цветок):

    id: int — уникальный идентификатор

    name: string — название цветка

    variety: string — сорт цветка

    cost_per_unit: float — стоимость одного цветка

    getPrice() — возвращает стоимость цветка

    updatePrice(newPrice) — обновляет стоимость с проверкой ограничений

### Класс Composition (Композиция):

    id: int — уникальный идентификатор

    name: string — название композиции

    flower_id: int — ID входящего цветка

    variety: string — сорт цветка

    quantity: int — количество цветков в композиции

    getTotalFlowerCost() — расчёт стоимости всех цветов в композиции

### Класс Order (Заказ):

    id: int — уникальный идентификатор

    order_date: date — дата принятия заказа

    completion_date: date — дата выполнения заказа

    customer: string — данные покупателя

    total_cost: float — общая стоимость заказа

    calculateCost() — расчёт стоимости заказа

    applyUrgencyFee() — применение наценки за срочность (25% за 1 день, 15% за 2 дня)

### Вспомогательные классы/функции:

    PriceCheckTrigger — функция-триггер, запрещающая увеличение цены более чем на 10%

    OrderReportOnDate — функция вывода информации о заказах на указанную дату

### Связи между классами:

    Composition → Flower : ассоциация (1 ко многим)

    Order → Composition : ассоциация (1 ко многим)

    Order → PriceCheckTrigger : зависимость (использование)

### Файловая структура проекта (для C):  
├── main.c # Точка входа  
├── db_interface.h/c # Интерфейс работы с БД  
├── flower.h/c # Работа с цветами  
├── composition.h/c # Работа с композициями  
├── order.h/c # Работа с заказами  
├── triggers.h/c # Триггерные функции  
└── reports.h/c # Функции отчётности  