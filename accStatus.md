# Требуется авторизация

## Обязательные параметры
* **id** - ID события.
* **s** - новый статус.

### Статус
* ACTIVE_STATUS   = 'a'
* END_STATUS      = 'e'
* DOUBLE_STATUS   = 'd'
* HIDE_STATUS     = 'h'
* CONFLICT_STATUS = 'c'

## Возвращаемый набор данных
**{'s':'OK'}**

## Дополнительные ошибки
* **INSUFFICIENT RIGHTS**