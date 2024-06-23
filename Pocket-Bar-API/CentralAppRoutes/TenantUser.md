# Rutas del usuario tenant

Este tipo usuarios son los usuarios principales los cuales van a poder comprar la suscripción y será el administrador del sistema

---

> POST /api/register
> Crea un nuevo usuario

Request:

```json
{
    "name": "farid",
    "email": "farid123@gmail.com",
    "password": "secret123"
}
```

Response:

```json
{
    "name": "farid",
    "email": "farid123@gmail.com",
    "customer_id": "cus_QIfZZZNZoEvtTf",
    "updated_at": "2024-06-15T21:33:55.000000Z",
    "created_at": "2024-06-15T21:33:55.000000Z",
    "id": 2
}
```

> [!NOTE]
> customer_id es el id en stripe, se usa para hacer las transacciones de la suscripción

---

> POST /api/login
> Inicia sesión del usuario

Request:

```json
{
    "email": "faridglez17@gmail.com",
    "password": "12345678"
}
```

Response:

```json
{
    "message": "Login exitoso",
    "token": "1|OsYdKjb3KtbROIGSvUW4tzzaDH2TxmaEwzGhItq8"
}
```

> [!NOTE]
> El token es usado para las rutas que requieran autenticación

---

> POST /api/logout
> Cierra la sesión del usuario

Request:

```json
{}
```

Header:

```json
{
    "authorization": "Bearer 1|XJlvtX7kISHbrS7cXjJyHdtS8bCdR0H0Hj1cniZO"
}
```

> [!NOTE]
> Se tiene mandar el token dado por el metodo de login como bearer token

Response:

```json
{
    "message": "Session cerrada"
}
```

---

> GET /api/user/show
> Muestra la información del usuario

Request:

```json
{}
```

Header:

```json
{
    "authorization": "Bearer 'token'"
}
```

Response:

```json
{
    "id": 1,
    "name": "Farid",
    "email": "faridglez17@gmail.com",
    "customer_id": "cus_PMwc1PHKnDpjzW",
    "trial_ends_at": null,
    "created_at": "2024-01-13T19:18:22.000000Z",
    "updated_at": "2024-01-13T19:18:22.000000Z"
}
```

---

> POST /api/user/update
> Actualiza la información del usuario

Request:

```json
{
    "name": "Farid",
    "email": "nuevoemail@gmail.com",
    "password": "12345678"
}
```

Header:

```json
{
    "authorization": "Bearer 'token'"
}
```

Response:

```json
{
    "id": 1,
    "name": "Farid",
    "email": "faridglez@gmail.com",
    "password": "$2y$10$d4kFx1I1U6aKbql1HwKpSOlkJbKUZC9ZtPL0PCVuRlDt3OQWF.yFC",
    "created_at": "2023-11-19T03:00:51.000000Z",
    "updated_at": "2023-11-19T03:27:37.000000Z"
}
```

---

> POST /api/user/delete
> Elimina la información del usuario

Request:

```json
{}
```

Header:

```json
{
    "authorization": "Bearer 'token'"
}
```

Response:

```json
{
    "message": "Usuario eliminado"
}
```
