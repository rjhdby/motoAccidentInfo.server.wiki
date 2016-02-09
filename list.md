## Обязательные параметры
Отсутствуют

## необязательные параметры
* **l** - логин
* **p** - хэш пароля
* **h** - глубина выборки в часах

## Возвращаемый набор данных
**{'r':[массив событий]}**

## Событие
* 'id': (int) 'ID события',
* 'time': (int) 'UNIX time',
* 'a': (string) 'адрес',
* 'd': (string) 'описание',
* 's': (string) 'статус. Описание ниже.',
* 'o': (string) 'автор',
* 'oid': (int) 'ID автора',
* 'lat': (string) 'широта',
* 'lon': (string) 'долгота',
* 't': (string) 'тип события. Описание ниже.',
* 'med': (string) 'Повреждения. Описание ниже.',
* 'm':['массив комментариев']
* 'v':['массив волонтеров']
* 'h':['массив истории']

### Статус
* ACTIVE_STATUS = 'a'
* END_STATUS = 'e'
* DOUBLE_STATUS = 'd'
* HIDE_STATUS = 'h'
* CONFLICT_STATUS = 'c'

### Тип события
* BREAK_TYPE = 'b'
* SOLO_TYPE = '1'
* MOTO_MOTO_TYPE = 'm'
* MOTO_AUTO_TYPE = 'a'
* MOTO_MAN_TYPE = 'p'
* OTHER_TYPE = 'o'
* STEAL_TYPE = 's'

### Повреждения
* DEATH_MED = 'd'
* HEAVY_MED = 'h'
* LIGHT_MED = 'l'
* WITHOUT_MED = 'wo'
* NA_MED = 'na'

## Комментарий
* 'id': (int) 'ID комментария',
* 'o': (string) 'автор',
* 'oid': (int) 'ID автора',
* 't': (int) 'UNIX time',
* 'd': (string) 'текст'

## Волонтер
* 'o': (string) 'волонтер',
* 'oid': (int) 'ID волонтера',
* 't': (int) 'UNIX time',
* 's': (string) 'статус'

### Статус волонтера
* ON_WAY_STATUS   = 'w'
* LEAVE_STATUS    = 'l'
* IN_PLACE_STATUS = 'i'

## История
* 'id': (int) 'ID записи',
* 'o': (string) 'волонтер',
* 'oid': (int) 'ID волонтера',
* 't': (int) 'UNIX time',
* 'a':(string)'Произведенное действие'   (потом опишу)