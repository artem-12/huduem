name: Не устанавливается / не работает
about: APK не ставится, ругается система или приложение ведёт себя странно
labels: поддержка
body:
  - type: input
    id: android
    attributes:
      label: Версия Android
      placeholder: 12, 13, 14
    validations:
      required: true
  - type: input
    id: phone
    attributes:
      label: Модель телефона
      placeholder: Redmi Note 12
    validations:
      required: true
  - type: textarea
    id: problem
    attributes:
      label: Что происходит
      description: текст предупреждения или описание шага, на котором всё останавливается
    validations:
      required: true
  - type: textarea
    id: checks
    attributes:
      label: Что уже проверено
      value: |
        - размер файла 9 754 010 байт
        - SHA-256 совпадает с CHECKSUMS.txt
        - разрешена установка из неизвестных источников
