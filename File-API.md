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

  

- `POST` /predict
  - *request*
  X-User-id
  X-project
  X-description 
  binary

  - *response*

  ```json
  {
  	"job": "id"
  }
  ```

- `POST` /predict/{id}

  - *response*

  ```json
  {
  	"status": "status",
        "objects": [
            {
                "xmin": 0,
                "xmax": 0
                ..
                "babel": "pedestrian" 
        ]
  }
  ```
  

- ftp interface

- s3 interface (for application)
