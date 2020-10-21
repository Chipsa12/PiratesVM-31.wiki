# Authorization
## `USER_LOGIN`
Вход пользователя в аккаунт
- data: `{ login, hash, random }`
- output: `{ token }`
## `USER_LOGOUT`
Выход пользователя из аккаунта
- data: `{ token  }`
## `USER_SIGNUP`
Регистрация пользователя
- data: `{ login, hash }`
- output: `{ token }`

# Chat
## `CHAT/SEND_MESSAGE`
Отправка сообщения пользователям.
Если передан параметр room, то:
1. Если это эхо-комната, то сообщение будет передано участникам, находящимся в этой комнате в определенном радиусе от отправителя
2. Если это обычная комната, то всем в этой комнате
3. Иначе, в общий чат
- data: `{ token, message, room? }`, room - (опционально) название комнаты, в которую отправить сообщение
- output: `{ name, message }`, name и message - имя и сообщение отправителя соответственно
## `CHAT/SUBSCRIBE_ROOM`
## `CHAT/UNSUBSCRIBE_ROOM`

# Lobby
## `LOBBY/READY_TO_START`
Пользователь нажал кнопку "ГОТОВ" в лобби
- data: `{ token }`
- output: `{ }` 

Отвечает сообщением `LOBBY/READY_TO_START` всем пользователям в команде только в том случае, когда **вся команда** готова к старту.

## `LOBBY/TEAM_LIST`
Получить актуальный список команд
- data `{ token }`
- output: `{ teamId, name, players, isPrivate, playingTime }`, где `teamId` - id создателя комнаты, `name` - название комнаты, `players[{}]` - массив из объектов `{ id, name, readyToStart }`, `isPrivate` - приватная ли комната, `created` - время создания комнаты, `playingTime` - время игры