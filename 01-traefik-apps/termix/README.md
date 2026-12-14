# Termix

Terminal web + gestor de hosts SSH. Imagen oficial `ghcr.io/termix-ssh/termix`
con el set de plugins **standard**, fijada a la versión `26.12.1` (actualizada el
14-dic-2026; la anterior era `latest`).

- URL: https://termix.joseluna.dev (Traefik, router `termix` en `00-proxies/traefik/dynamic/termix.yml`)
- Puerto interno: `8080` (sin publicar en el host; solo por la red `proxy`)
- Datos: `./data` → `/app/data` (SQLite, claves de cifrado, plugins, subidas y grabaciones)
- Usuario del contenedor: `PUID`/`PGID` 1000 (jose), `./data` debe pertenecerle
- Consumo: ~540-710 MB de RAM en reposo (server node + workers de plugins).
- **Siempre encendido**: desde el 14-dic-2026 ya no está bajo Sablier (se quitaron el
  middleware `sablier-termix@file` del router y los labels `sablier.*` del servicio),
  así que no se apaga por inactividad y no muestra pantalla de espera.

## Levantar

```bash
docker compose up -d
```

## Actualizar

```bash
docker compose pull
docker compose up -d
```

El tag está **fijado** en `compose.yaml` (`ghcr.io/termix-ssh/termix:26.12.1`), así que
`docker compose pull` no salta sola a la última versión: para subir de versión hay que
editar el tag. Sufijos disponibles: `-minimal`, `-full`; sin sufijo = standard.

Antes de actualizar, respaldar los datos:

```bash
docker stop -t 15 termix
tar czf /root/termix-data-$(date +%Y%m%d).tar.gz -C . data
docker compose pull && docker compose up -d
```

El contenedor ignora SIGTERM, así que `docker stop` termina en SIGKILL: la SQLite
aguanta el corte, pero el respaldo se hace con el contenedor detenido igual.

## Backup

Copiar `./data` con el contenedor detenido (contiene las credenciales de los hosts).