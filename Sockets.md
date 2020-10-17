# Authorization
## `USER_LOGIN`
- data: `{ login, hash, random }`
- output: `{ token }`
## `USER_LOGOUT`
- data: `{ token  }`
## `USER_SIGNUP`
- data: `{ login, hash }`
- output: `{ token }`

# Chat
## `CHAT/SEND_MESSAGE`
## `CHAT/SUBSCRIBE_ROOM`
## `CHAT/UNSUBSCRIBE_ROOM`