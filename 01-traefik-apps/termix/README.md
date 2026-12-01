# Termix

Terminal web + gestor de hosts SSH. Imagen oficial `ghcr.io/termix-ssh/termix`
con el set de plugins **standard** (tag sin sufijo).

- URL: https://termix.joseluna.dev (Traefik, router `termix` en `00-proxies/traefik/dynamic/termix.yml`)
- Puerto interno: `8080` (sin publicar en el host; solo por la red `proxy`)
- Datos: `./data` → `/app/data` (SQLite, claves de cifrado, plugins, subidas y grabaciones)
- Usuario del contenedor: `PUID`/`PGID` 1000 (jose), `./data` debe pertenecerle

## Levantar

```bash
docker compose up -d
```

## Actualizar

```bash
docker compose pull
docker compose up -d
```

Fijar versión: cambiar el tag por uno exacto (`26.10.0`, etc.). Sufijos
disponibles: `-minimal`, `-full`; sin sufijo = standard.

## Backup

Copiar `./data` con el contenedor detenido (contiene las credenciales de los hosts).
