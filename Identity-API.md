# Обзор модуля

Identity API - представляет собой сервис реализующий следующий функционал:

- Регистрацию пользователей в системе
- Аутентификацию пользователей в системе
- Авторизацию пользователей в системе
- Управление пользователями

## Описание API

#### /api/vX.Y.Z (X.Y.Z >= 0.1.0)

- `GET` /ping

  - *response*

  ```json
  {
      "pong": "API version X.Y.Z"
  }
  ```

  

- `GET` /users?page=0&count=50

  - *response*

  ```json
  {
  	"max_page": 0,
  	"users": [
  		"user-uuid-1",
  		"user-uuid-2",
  		....
  		"user-uuni-N"
  	]
  }
  ```

  

- `POST` /user

  - *request*

  ```json
  {
      "nick_name": "gosha20777",
      "first_name": "Georgy",
      "last_name": "Perevozchikov",
      "sur_name": null,
      "email": "gosha20777@live.ru",
      "password": "P@ssw0rd",
      "team": {
          "id": "3745576a-06f4-11eb-9d06-10e7c6e703cx",
          "name": "Lacmus Foundation"
      },
      "roles": ["admin", "user"]
  }
  ```
  
  - *response*
  
  ```json
  {
      "id": "3745576a-06f4-11eb-9d06-10e7c6e703cb",
      "status": "user created"
  }
  ```
  
- `GET` /user/{uuid}

  - *response*

  ```json
  {
      "id": "3745576a-06f4-11eb-9d06-10e7c6e703cb",
      "nick_name": "gosha20777",
      "first_name": "Georgy",
      "last_name": "Perevozchikov",
      "sur_name": null,
      "email": "gosha20777@live.ru",
      "team": {
          "id": "3745576a-06f4-11eb-9d06-10e7c6e703cx",
          "name": "Lacmus Foundation"
      },
      "roles": ["admin", "user"],
      "files_backet": "3745576a-06f4-11eb-9d06-10e7c6e703cx",
      "active_tasks": [
          "3745576a-06f4-11eb-9d06-10e7c6e703cx",
          "3745576a-06f4-11eb-9d06-10e7c6e703cy"
      ],
      "active_sessions": [
          "3745576a-06f4-11eb-9d06-10e7c6e703cx",
          "3745576a-06f4-11eb-9d06-10e7c6e703cy"
      ]
  }
  ```

- `PUT` /user/{uuid}

  - *request*

  ```json
  {
      "first_name": "Georgy",
      "last_name": "Perevozchikov",
      "sur_name": "pavlovich",
      "password": "P@ssw0rd2"
      "team": {
          "id": "3745576a-06f4-11eb-9d06-qqqqqqqqqqq",
          "name": "Liza Alert"
      },
      "roles": ["root", "admin", "user"]
  }
  ```

  - *response*

  ```json
  { 
      "status": "user updated"
  }
  ```

- `DELETE` /user/{uuid}

  - *response*

  ```json
  { 
      "status": "user removed"
  }
  ```

- `GET` /tesms?page=0&count=50

  - *response*

  ```json
  {
  	"max_page": 0,
		"teams": [
  		"team-uuid-1",
  		"team-uuid-2",
  		....
  		"team-uuni-N"
  	]
  }
  ```
  
- `POST` /team

  - *request*

  ```json
  {
  	"name": "Lacmus Foundation",
      "users": [
          "user-uuid-1",
          "user-uuid-2"
      ]
  }
  ```

  - *response*

  ```json
  {
      "id": "3745576a-06f4-11eb-9d06-10e7c6e703cb",
      "status": "team created"
  }
  ```

- `GET` /team/{uuid}

  - *response*

  ```json
  {
  	"name": "Lacmus Foundation",
      "users": [
          "user-uuid-1",
          "user-uuid-2"
      ]
  }
  ```

- `PUT` /team/{uuid}

  - *request*

  ```json
  {
  	"name": "Liza Alert",
      "users": [
          "user-uuid-1",
          "user-uuid-2",
          "user-uuid-3"
      ]
  }
  ```

  - *response*

  ```json
  {
      "id": "3745576a-06f4-11eb-9d06-10e7c6e703cb",
      "status": "team created"
  }
  ```

  
- `DELETE` /team/{uuid}

   - *response*

   ```json
   { 
       "status": "team removed"
   }
   ```

- `POST` /access_token

   - *request*

   ```json
   {
       "email":"gosha20777@live.ru (or nick_name)",
       "password":"pass"
   }
   ```

   - *response*

   ```json
   {
       "access_token": {
           "aud": "https://api.lacmus.org",
           "iss": "https://lacmus.org",
           "sub": "1234567890qwertyuio",
           "jti": "mnb23vcsrt756yuiomnbvcx98ertyuiop",
           "roles": ["user", "admin"],
           "exp": 1735689600
       },
       "exp": 1735689600,
       "user_id": "3745576a-06f4-11eb-9d06-10e7c6e703cb"
   }
   ```

- `PUT` /access_token

   - *request*

   ```json
   {
   	"access_token": "access.token.string"
   }
   ```

   - *response*

   ```json
   {
       "access_token": {
           "aud": "https://api.lacmus.org",
           "iss": "https://lacmus.org",
           "sub": "1234567890qwertyuio",
           "jti": "mnb23vcsrt756yuiomnbvcx98ertyuiop",
           "roles": ["user", "admin"],
           "exp": 1735689600
       },
       "exp": 1735689600,
       "user_id": "3745576a-06f4-11eb-9d06-10e7c6e703cb"
   }
   ```

   