# Vetora landing page

Samostalna statička Vetora landing stranica servirana preko nginx containera.

## Lokalno pokretanje

```powershell
Copy-Item .env.example .env
docker compose -f docker-compose.yml -f docker-compose.local.yml up -d --build
```

Stranica je dostupna na `http://localhost:8090`.

## ENV varijable

`LANDING_PAGE_PORT=8090` koristi se samo u lokalnom override Compose fajlu. Produkcijski container sluša na portu `80`.

## Coolify

Kreiraj zaseban Docker Compose resource, koristi `docker-compose.yml` i dodijeli domenu servisu `landing_page` na portu `80`. Nisu potrebne produkcijske ENV varijable.
