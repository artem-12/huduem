name: Что добавить в меню или продукты
about: Предложение по блюдам, продуктам и расчётам
labels: база продуктов
body:
  - type: dropdown
    id: kind
    attributes:
      label: Что предлагаешь
      options:
        - продукт в калькулятор КБЖУ
        - блюдо в меню на неделю
        - изменение расчёта или интерфейса
    validations:
      required: true
  - type: textarea
    id: detail
    attributes:
      label: Что именно
      description: название продукта или блюда, обычный способ приготовления, пример порции
      placeholder: «ленивые голубцы, порция 250 г»
    validations:
      required: true
  - type: input
    id: mode
    attributes:
      label: Для какого режима важно
      placeholder: похудение / набор массы / оба
