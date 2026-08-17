# Vetora landing page

Samostalna statička Vetora landing stranica servirana preko nginx containera.

## Lokalno pokretanje

```powershell
Copy-Item .env.example .env
docker compose -f compose.yaml -f compose_local.yaml up -d --build
```

Stranica je dostupna na `http://localhost:8090`.

## ENV varijable

`LANDING_PAGE_PORT=8090` koristi se samo u lokalnom override Compose fajlu. Produkcijski container sluša na portu `80`.

## Coolify

Kreiraj zaseban Docker Compose resource, postavi Base Directory na `/`, Docker Compose Location na `/compose.yaml` i dodijeli domenu servisu `landing_page` na portu `80`. `compose_local.yaml` koristi se samo lokalno. Nisu potrebne produkcijske ENV varijable.
