# AIOStreams — https://aiostreams.joseluna.dev

- Imagen: `ghcr.io/viren070/aiostreams:2026.11.24.2042-nightly` (v2.38.1) — pinneada, `restart: unless-stopped`
- Datos: `/mnt/media/aiostreams/data` (sqlite + caches + database de anime)
- Traefik: `/root/moon-stack/00-proxies/traefik/dynamic/aiostreams.yml` → `http://aiostreams:3000`
- Publicado en `127.0.0.1:18430` y en la red externa `proxy`
- Healthcheck: el propio de la imagen (`/app/scripts/healthcheck.js`)

## URLs
- Manifest (alias corto): https://aiostreams.joseluna.dev/stremio/u/jose/manifest.json
- Manifest (canónico, con token): en `config-credentials.json` → `stremio_manifest`
- Configurar: https://aiostreams.joseluna.dev/stremio/configure
- Dashboard: https://aiostreams.joseluna.dev/dashboard (usuario `jose`, password en `AIOSTREAMS_AUTH` del `.env`)
- Jellyfin / Infuse: `https://aiostreams.joseluna.dev/jellyfin`
  - usuario `jose` (o el UUID), password del config
  - picker: https://aiostreams.joseluna.dev/jellyfin/u/jose

## Ficheros
- `compose.yaml`, `.env` — despliegue y bootstrap (BASE_URL, SECRET_KEY, AIOSTREAMS_AUTH, ALIASED_CONFIGURATIONS, TRUSTED_UUIDS)
- `config.json` — config del addon sin secretos (presets, filtros, orden, dedupe)
- `config.active.json` — copia de lo último publicado por `apply_keys.py`
- `config-credentials.json` — uuid, password, token cifrado y URLs (chmod 600)
- `apply_keys.py` — inyecta la API key de TorBox (+ SubDL opcional) y publica el config

## Config publicado
- Servicio: TorBox (`Cached Only` = `excludeUncached: true`) + `serviceWrap` sobre Torrentio/Peerflix/Comet/MediaFusion
- Presets: Torrentio (con MejorTorrent, Wolfmax4K, Cinecalidad), Peerflix (`https://peerflix.mov/manifest.json`),
  Comet, MediaFusion, OpenSubtitles v3
- Resoluciones: solo 2160p/1080p (`requiredResolutions`; *Included* en AIOStreams es lista de protección, no whitelist)
- Excluidos: CAM/TS/SCR (qualities), 3D (visual tag)
- Idiomas preferidos (sin bloquear): Latino, Spanish, English
- Regex preferida: `/\b(lat|latino|espanol|español|dual|multi|esp-lat)\b/i`
- Dedupe: filename + infoHash, modo `single_result` en cached/uncached/p2p/http
- Orden: cached → quality → resolution → language → seeders

## Limitaciones conocidas
- `torbox-search` (antes "TorBox Search") y el preset nativo `torbox` están retirados en 2.38.x: la API que usaban
  se cerró. TorBox aporta resultados vía servicio debrid + serviceWrap.
- MediaFusion responde 0 streams sin configuración propia (necesita configurarse en mediafusion.elfhosted.com).
- DonTorrent no existe como provider de Torrentio ni como preset; Peerflix cubre parte del catálogo hispano.
- Proxy integrado desactivado: los scrapers ya consultan desde la IP de casa. Activable en Dashboard → Proxy
  (el usuario `jose` tiene permiso `proxy`).
- Acceso externo pendiente: crear el recurso en Pangolin para `aiostreams.joseluna.dev` (el DNS interno ya apunta a 10.0.0.6).

## Estado "full" (30-nov)
- Presets: torrentio, peerflix, comet, mediafusion, opensubtitles, cinemeta, streaming-catalogs,
  anime-kitsu, torrent-catalogs  -> 29 catálogos (movie/series/anime)
- Servicio TorBox + serviceWrap (todo `[TB+]` con URL; Jellyfin necesita URL, no P2P)
- Extras: preferredSubtitles (Spanish/Latino/English), hideErrors, resultLimits.global=250,
  jellyfin.maxVersions=10, precacheNextEpisode
- `subhero` no se puede usar: el addon fue retirado upstream (host caído, 521)
