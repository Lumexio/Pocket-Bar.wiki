# Rutas del tenant

---

> POST /api/tenant
> Crea un nuevo tenant

Request:

```json
{
    "domain": "pb|max:20",
    "name": "Pocket Bar",
    "email": "pb@gmail.com",
    "password": "12345678",
    "branch_name": "Pocket Bar",
    "branch_address": "Calle 123",
    "branch_phone": "1234567890",
}
```

> [!NOTE]
> domain es el subdominio del tenant, se usa para acceder a la aplicación del tenant, el dominio completo sería pb.pocketbar.com
> branch_name, branch_address y branch_phone son los datos del bar
> name y email son los datos del usuario principal del tenant

Header:

```json
{
    "authorization": "Bearer 'token'"
}
```

Response:

```json
{
    "message": "Tenant creado",
    "tenant": {
        "tenant_user_id": 2,
        "expiration_date": "2023-12-19T03:53:52.961660Z",
        "id": "63708f18-ec6a-4561-a343-4193f7e908fb",
        "data": null,
        "updated_at": "2023-11-19T03:53:52.000000Z",
        "tenancy_db_name": "tenant63708f18-ec6a-4561-a343-4193f7e908fb",
        "tenant_user": {
            "id": 2,
            "name": "Farid",
            "email": "faridglez17@gmail.com",
            "password": "$2y$10$9VE8hAsTdMcNFsrOfXjOAusrYBrmo.56jY7vwJ3okthdsA.h1fqiS",
            "created_at": "2023-11-19T03:31:31.000000Z",
            "updated_at": "2023-11-19T03:31:31.000000Z"
        }
    },
    "domains": [
        {
            "id": 4,
            "domain": "pb",
            "tenant_id": "63708f18-ec6a-4561-a343-4193f7e908fb",
            "created_at": "2023-11-19T03:53:55.000000Z",
            "updated_at": "2023-11-19T03:53:55.000000Z"
        }
    ]
}
```

---

> GET /api/tenant/:id
> Muestra la información del tenant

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
    "message": "Tenant encontrado",
    "tenant": {
        "id": "beb359ef-5cdc-4918-b3b6-b22a967dc517",
        "created_at": "2023-12-03T22:42:08.000000Z",
        "updated_at": "2023-12-03T22:42:08.000000Z",
        "data": null,
        "expiration_date": "2024-01-02",
        "tenant_user_id": 1,
        "tenancy_db_name": "tenantbeb359ef-5cdc-4918-b3b6-b22a967dc517",
        "domains": [
            {
                "id": 2,
                "domain": "pb.localhost",
                "tenant_id": "beb359ef-5cdc-4918-b3b6-b22a967dc517",
                "created_at": "2023-12-03T22:42:10.000000Z",
                "updated_at": "2023-12-03T22:42:10.000000Z"
            }
        ]
    },
    "domains": [
        {
            "id": 2,
            "domain": "pb.localhost",
            "tenant_id": "beb359ef-5cdc-4918-b3b6-b22a967dc517",
            "created_at": "2023-12-03T22:42:10.000000Z",
            "updated_at": "2023-12-03T22:42:10.000000Z"
        }
    ]
}
```

---

> POST /api/tenant/:id/domain
> Crea un nuevo dominio para el tenant

Request:

```json
{
    "domain": "pb",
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
    "message": "Dominio agregado",
    "tenant": {
        "id": "e66ba64d-ae6d-4046-a27b-557ddcc8d77b",
        "created_at": "2023-11-19T03:44:57.000000Z",
        "updated_at": "2023-11-19T03:44:57.000000Z",
        "data": null,
        "expiration_date": "2023-12-19",
        "tenant_user_id": 2,
        "tenancy_db_name": "tenante66ba64d-ae6d-4046-a27b-557ddcc8d77b"
    },
    "domains": [
        {
            "id": 2,
            "domain": "pb",
            "tenant_id": "e66ba64d-ae6d-4046-a27b-557ddcc8d77b",
            "created_at": "2023-11-19T03:44:59.000000Z",
            "updated_at": "2023-11-19T03:44:59.000000Z"
        },
        {
            "id": 3,
            "domain": "pocketbar",
            "tenant_id": "e66ba64d-ae6d-4046-a27b-557ddcc8d77b",
            "created_at": "2023-11-19T03:45:40.000000Z",
            "updated_at": "2023-11-19T03:45:40.000000Z"
        }
    ]
}
```

---

> PUT /api/tenant/:id/domain/:domain_id
> Actualiza la información de un dominio

Request:

```json
{
    "domain": "pocketbar",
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
    "message": "Tenant actualizado",
    "tenant": {
        "id": "63708f18-ec6a-4561-a343-4193f7e908fb",
        "expiration_date": "2023-12-19",
        "tenant_user_id": 2,
        "data": null,
        "updated_at": "2023-11-19T04:01:49.000000Z",
        "tenancy_db_name": "tenant63708f18-ec6a-4561-a343-4193f7e908fb"
    },
    "domains": [
        {
            "id": 4,
            "domain": "pb.localhost",
            "tenant_id": "63708f18-ec6a-4561-a343-4193f7e908fb",
            "created_at": "2023-11-19T03:53:55.000000Z",
            "updated_at": "2023-11-19T04:01:49.000000Z"
        }
    ]
}
```

---

> DELETE /api/tenant/:id/domain/:domain_id
> Elimina un dominio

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
    "message": "Dominio eliminado"
}
```

---

> DELETE /api/tenant/:id
> Elimina un tenant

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
    "message": "Tenant eliminado"
}
```
