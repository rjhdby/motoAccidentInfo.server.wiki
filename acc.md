# Требуется авторизация

## Обязательные параметры
* **a**- адрес.
* **lat** - широта.
* **lon** - долгота.
* **t** - тип.
* **m** - повреждения.
* **d** - описание.

### Тип
* BREAK_TYPE     = 'b'
* SOLO_TYPE      = '1'
* MOTO_MOTO_TYPE = 'm'
* MOTO_AUTO_TYPE = 'a'
* MOTO_MAN_TYPE  = 'p'
* OTHER_TYPE     = 'o'
* STEAL_TYPE     = 's'

### Повреждения
* DEATH_MED   = 'd'
* HEAVY_MED   = 'h'
* LIGHT_MED   = 'l'
* WITHOUT_MED = 'wo'
* NA_MED      = 'na'

## Необязательные параметры
* **test** - тестовое сообщение. Любое значение.
* **stat** - для статистики. Любое значение.

## Возвращаемый набор данных
**{'s':'OK'}**

## Дополнительные ошибки
* **CREATE TIMEOUT**
* **INSUFFICIENT RIGHTS**