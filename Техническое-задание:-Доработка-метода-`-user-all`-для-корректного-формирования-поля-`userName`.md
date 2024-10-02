### Техническое задание: Доработка метода `/user/all` для корректного формирования поля `userName`

#### Описание задачи:
Необходимо доработать метод `/user/all`, чтобы в поле `userName` возвращались имена пользователей, сформированные по тому же принципу, что и в методе `current`, в формате:

```
firstName + " " + lastName + " (" + email + ")"
```

#### Пример результата метода `current`:
```json
{
    "id": "8749cd6c-efba-43f0-bd0b-ec4058590ae7",
    "username": "artem.varkulevich@gmail.com",
    "firstName": "Артем",
    "lastName": "Варкулевич",
    "email": "artem.varkulevich@gmail.com",
    "emailVerified": true,
    "attributes": {
        "rank": [
            "expert"
        ],
        "team": [
            "onto"
        ]
    }
}
```

#### Пример текущего результата метода `/user/all`:
```json
{
    "userId": "a1f77190-1834-4d8c-872d-6f9e7ab4826f",
    "userName": "8749cd6c-efba-43f0-bd0b-ec4058590ae7",
    "comment": "User entity for 8749cd6c-efba-43f0-bd0b-ec4058590ae7.",
    "role": "OWNER"
}
```

#### Пример ожидаемого результата после доработки:
```json
{
    "userId": "a1f77190-1834-4d8c-872d-6f9e7ab4826f",
    "userName": "Артем Варкулевич (artem.varkulevich@gmail.com)",
    "comment": "User entity for 8749cd6c-efba-43f0-bd0b-ec4058590ae7.",
    "role": "OWNER"
}
```

#### Логика:
1. Для каждого пользователя в методе `/user/all` поле `userName` должно быть сформировано на основе значений `firstName`, `lastName` и `email`.
2. Формат: **firstName + " " + lastName + " (" + email + ")"**.
3. Если у пользователя отсутствуют значения для `firstName` или `lastName`, необходимо корректно обработать такие случаи, возвращая доступные данные.

#### Требования:
- Метод `/user/all` должен возвращать корректно сформированное поле `userName` для каждого пользователя в формате `firstName + " " + lastName + " (" + email + ")"`.
- Логика должна быть аналогична методу `current`, где формируются соответствующие данные.
- Убедитесь, что метод работает корректно для всех пользователей, даже если у них отсутствуют значения `firstName` или `lastName`.
