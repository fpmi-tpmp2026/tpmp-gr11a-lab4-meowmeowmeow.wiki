## Диаграмма последовательности (Sequence Diagram)

<img width="1019" height="618" alt="Sequence diagram flower market drawio" src="https://github.com/user-attachments/assets/aa4979b2-8684-4d73-a315-7fc4ff304672" />

### Назначение:
Показывает взаимодействие объектов во времени для сценария «Оформление срочного заказа».

### Участники:

    Менеджер — инициирует создание заказа

    OrderForm — форма/контроллер заказа (обрабатывает запросы)

    PriceCheck — компонент проверки изменения цены цветов

    OrderDB — база данных заказов

    OrderReportDB — специальная таблица для отчётности

### Хронология взаимодействия:

Менеджер OrderForm PriceCheck OrderDB OrderReportDB  
│ │ │ │ │  
│──Создать──▶│ │ │ │  
│ │ │ │ │  
│ │──Проверить цену цветов──▶│ │  
│ │ │ │ │  
│ │◀────────OK (≤10%)────────│ │  
│ │ │ │ │  
│ │──Сохранить в Order───────▶│ │  
│ │ │ │ │  
│ │◀───────Order ID──────────│ │  
│ │ │ │ │  
│ │──Сохранить в OrderReport─────────────────▶│  
│ │ │ │ │  
│ │◀──────────────────────────────OK──────────│  
│ │ │ │ │  
│◀───Заказ оформлен─────────│ │ │  

### Описание шагов:

    Менеджер → OrderForm: инициация оформления заказа

    OrderForm → PriceCheck: проверка, не превышает ли изменение цены 10%

    PriceCheck → OrderForm: OK (изменение в допустимых пределах)

    OrderForm → OrderDB: INSERT INTO Orders

    OrderDB → OrderForm: возвращает order_id

    OrderForm → OrderReportDB: INSERT INTO Order_Report

    OrderReportDB → OrderForm: подтверждение сохранения

    OrderForm → Менеджер: уведомление об успешном оформлении