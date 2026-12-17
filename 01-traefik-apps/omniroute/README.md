# OmniRoute — Kiro (Amazon)

Instancia sencilla: un contenedor, SQLite persistente, sin Redis ni sidecars.
Imagen estable fijada: `diegosouzapw/omniroute:3.8.52`.
Panel: http://10.0.0.6:20128
API compatible OpenAI: http://10.0.0.6:20128/v1
Acceso publicado únicamente en la dirección LAN del host; no se añadió dominio ni ruta pública.

## Primer uso
1. Obtén INITIAL_PASSWORD del archivo privado `.env` y entra al panel.
2. Providers → Add Provider → Kiro → AWS Builder ID / Device Code.
3. Autoriza tu cuenta Amazon en tu navegador. No necesitas instalar kiro-cli en Debian.
4. Comprueba la conexión y los modelos disponibles; usa el identificador exacto mostrado (`kr/...`).
5. Crea una API key en el panel para tus clientes. La API exige autenticación.

No hay cuentas/proveedores conectados inicialmente. Configura solo Kiro; no hace falta combo ni fallback.
Los catálogos de otros proveedores forman parte de OmniRoute, pero no tienen credenciales configuradas.
La documentación upstream advierte que los términos de Kiro restringen proxies/harnesses de terceros; revisa las condiciones de tu cuenta.

## Operación
```sh
cd /root/moon-stack/01-traefik-apps/omniroute
docker compose ps
docker compose logs --tail 100
docker compose up -d
```
Datos: `./data` (directorio local del host, persistente).
Secretos: `.env` (0600), fuera de Git. Conserva este archivo junto con los datos en tus backups.
No está conectado al socket Docker ni a directorios de otros proveedores del host.
No se ha cambiado ningún otro servicio. No se ha hecho commit ni push.
