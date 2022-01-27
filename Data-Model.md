# Схема базы данных

## UML диаграмма классов:

![](https://github.com/moevm/nosql2h21-go/blob/main/wiki/uml.png)

## Список сущностей модели:
В БД хранятся следующие объекты следующих классов:
- **Match** - партия в го между двумя игроками. Хранит следующее:
    - поле типа Event, содержащее название, место и дату проведения игры
    - два поля Player, для черного и белого игроков
    - komi - Коми
    - result - Результат игры
    - массив элеметов типа Turn для 
- **Player** - один из участников игры. В базе данных хранятся имя, фамилия и ранг игрока.
- **Event** - чемпионат, в данный момент не вынесен в отдельную коллекцию по причине отсутствия требуемых данных в датасете. В данный момент эти данные хранятся напрямую в Match

## Графическое представление схемы БД:

![](https://github.com/moevm/nosql2h21-go/blob/main/wiki/db.png)

### Описание нереляционной модели данных

- Events collection (на данный момент отсутствует)
  - _id: ObjectId - уникальный автоматически сгенерированный id.
  - event: String - название турнира
  - place: String - место проведения турнира

- Matches collection
  - _id: ObjectId - уникальный автоматически сгенерированный id.
  - event: String - название турнира
  - date: String - дата игры
  - place: String - место проведения турнира
  - komi: String - Коми (дополнительные баллы чёрному игроку)
  - whitePlayer: ObjectId - ссылка на игрока
  - blackPlayer: ObjectId - ссылка на игрока
  - result: String - Результат матча
  - turns: [TurnSchema] - Массив ходов игроков

- Players collection
  - _id: ObjectId - уникальный автоматически сгенерированный id.
  - name: String - Имя игрока
  - lastName: String - Фамилия игрока (если указана явно)
  - rank: String - Звание игрока

### Оценка удельного объема хранимой информации

Размеры типов данных
- ObjectID - 12 bytes
- Number - 4 bytes
- String - 2*N bytes (средняя длина строки - 16 символов) ~ 32 bytes
- Boolean - 2 bytes
- TurnSchema - 12 bytes

Размеры данных
Player - ObjectID + 3 * String = 108 bytes
Match - 3 * ObjectID + 5 * String + N * TurnSchema ~ 2596 bytes (N = 200, в среднем 200 ходов на игру)
Сумма = 2704 bytes

Пример:
10 игроков, 1080 bytes ~ 1kb
100 турниров, 259600 bytes ~ 259kb
Сумма = 260kb

Избыточность:
Player - ObjectID = 12 bytes
Match - 3 * ObjectID = 36 bytes
Cумма = 48 bytes
Избыточность : 2704/2656 = 1.02

### Аналог SQL

![](https://github.com/moevm/nosql2h21-go/blob/main/wiki/sql.png)

#### Описание модели
- Таблица Event хранит информацию о турнире
- Таблица Match хранит информацию о конкретной игре
- Таблица Player хранит информацию о игроке
- Таблица Turn хранит информацию о ходах всех игр, в качестве связи к конкретной игре используется её id

### Оценка SQL

Размеры данных
Event - 100 bytes
Player - 100 bytes
Match - 20 bytes
Turn - 18 bytes
Сумма = 238 bytes

Пример:
10 игроков, 1000 bytes ~ 1kb
10 турниров, 1000 bytes ~ 1kb
100 игр, 200 bytes
200 ходов на игру, итого 20000 ходов, 360000 bytes ~ 360kb
Сумма = 362kb

Вывод - nosql модель требует на 29% меньшее места

### Запросы к модели

#### Player

- Список пользователей
```js
PlayerModel.aggregate([{ $match: matches }])
```

- Создание пользователя
```js
        const whitePlayerRef =
            (await PlayerModel.findOne({ name: whitePlayer.name, lastName: whitePlayer.lastName })) ||
            (await PlayerModel.create(whitePlayer));
```

#### Match
- Добавление турнира:
```js
        const match = {
            event: metaData.EV ?  metaData.EV : "Fox Go server",
            date: metaData.DT,
            place: metaData.PC,
            komi: metaData.KM,
            whitePlayer: whitePlayerRef,
            blackPlayer: blackPlayerRef,
            result: metaData.RE,
            turns: turns,
        };
        const matchRef = await MatchModel.create(match);
```

- Список игр
```js
MatchModel.aggregate([
    { $lookup: { from: "players", localField: "whitePlayer", foreignField: "_id", as: "whitePlayer" } },
    { $set: { whitePlayer: { $first: "$whitePlayer" } } },
    { $lookup: { from: "players", localField: "blackPlayer", foreignField: "_id", as: "blackPlayer" } },
    { $set: { blackPlayer: { $first: "$blackPlayer" } } },

    { $match: matches },
  ])
```

- Поиск сущности
```js
MatchModel.findOne({ _id: id })
    .populate("whitePlayer")
    .populate("blackPlayer")
    .catch(() => (null))
```

### SQL запросы к модели
```sql

Вывод всех игр:
SELECT * FROM matches
WHERE ...;

Создание игр:
INSERT INTO matches( ...)
VALUES (...);

Поиск игр:
SELECT * FROM matches
WHERE id = ....;

Изменение игр:
UPDATE matches
SET event=...
WHERE id=...;
```

## Пример хранения данных Mongo:

![](https://github.com/moevm/nosql2h21-go/blob/main/wiki/Example.png)

## Вывод

В данном случае использование noSQL оказалось оптимальнее sql, так как требует меньше места, а также списки ходов хранятся отдельно для каждой игры, что делает запросы к базе данных проще в написании и быстрее