# Rutas para manejar los metodos de pago

---

> GET /api/payment-method
> Retorna los metodos de pago existentes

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
    "message": "success",
    "paymentMethods": [
        {
            "id": "1",
            "tenant_user_id": "1",
            "stripe_id": "pm_1J5J5zLzZ1eZzZzZzZzZzZzZ",
            "brand": "Visa",
            "last4": "4242",
            "exp_month": "12",
            "exp_year": "2024",
        }
    ]
}
```

---

> POST /api/payment-method/create-setup-intent
> Crea un intento de pago

> [!NOTE]
> Usa el metodo de pago que tenga por defecto el usuario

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
    "message": "Setup intent created",
    "client_secret": "pi_1J5J5zLzZ1eZzZzZzZzZzZzZ"
}
```

---

> POST /api/payment-method/attach-payment-method
> Adjunta un metodo de pago a un usuario

Request:

```json
{
    "payment_method": "pm_1J5J5zLzZ1eZzZzZzZzZzZzZ",
    "default": true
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
    "message": "Payment method attached"
}
```

---

> POST /api/payment-method/set-default
> Establece un metodo de pago por defecto

Request:

```json
{
    "payment_method": "pm_1J5J5zLzZ1eZzZzZzZzZzZzZ"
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
    "message": "Default payment method updated"
}
```
