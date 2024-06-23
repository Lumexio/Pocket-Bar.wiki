# Rutas para consultar los planes existentes

---

> GET /api/plans
> Muestra los planes existentes

Request:

```json
{}
```

Response:

```json
{
    "message": "success",
    "data": {
        "beerTier": {
            "yearly": {
                "id": "beerTierYearly",
                "price": 100,
            },
            "monthly": {
                "id": "beerTierMonthly",
                "price": 10,
            }
            "benefits": [
                "Access to all beers",
                "Access to all events",
                "Access to all beer tastings",
            ]
        },
    }
}

```

---

> GET /api/plans/:id
> Muestra la información de un plan

Request:

```json
{}
```

Response:

```json
{
    "message": "success",
    "data": {
        "beerTier": {
            "yearly": {
                "id": "beerTierYearly",
                "price": 100,
            },
            "monthly": {
                "id": "beerTierMonthly",
                "price": 10,
            }
            "benefits": [
                "Access to all beers",
                "Access to all events",
                "Access to all beer tastings",
            ]
        },
    }
}
```
