# Matrix privado para Hermes
URL: https://matrix.joseluna.dev
Servidor: Synapse + PostgreSQL. Sin registro público ni federación. No hay puertos de DB publicados.
Datos: /mnt/media/matrix; .env tiene permisos 0600. No subir secretos a Git.
Arranque: docker compose up -d. Estado: docker compose ps.
Cliente: Element Desktop/Android/iOS, elegir servidor personalizado matrix.joseluna.dev.
Para crear cuentas: docker compose exec synapse register_new_matrix_user -c /data/homeserver.yaml http://localhost:8008
Respaldar PostgreSQL con pg_dump y todo /mnt/media/matrix/synapse (incluye claves, configuración y medios). Respaldar también .env y el almacén E2EE de Hermes.
El nombre de servidor es permanente. TLS por Traefik; solo API cliente, no API admin/federación por el proxy.

## Cuentas e integración
Cuentas normales: @jose:matrix.joseluna.dev y @hermes:matrix.joseluna.dev. Credenciales en secrets/accounts.json (0600); no compartir este archivo. Configuración privada del bot en secrets/hermes.env. Ejemplo sin secretos: hermes.env.example.
Cliente web Element incluido en la URL principal. Acceso LAN/VPN mediante DNS local de ambos AdGuard (10.0.0.4 y 10.0.0.16). No se creó publicación en Pangolin. No asumir acceso exterior.
Pruebas realizadas: TLS válido, API versions, login de ambas cuentas, mensaje leído por el destinatario, archivo cargado y descargado con integridad, adaptador Matrix de Hermes conectado con crypto inicializado. Falta activar el gateway compartido y verificar respuesta LLM de extremo a extremo y mensajes E2EE reales.
Las credenciales/estado E2EE del gateway están en la VM de Hermes; no borrar su almacén criptográfico.

## Login QR / MAS
Autenticación migrada a MAS 1.28.0. URL pública: https://matrix.joseluna.dev/auth/. Base separada mas en PostgreSQL; config y claves en /mnt/media/matrix/mas/config.yaml (0600). Respaldar AMBAS bases (synapse y mas), configuración MAS y Synapse y almacén E2EE de Hermes. Registro público MAS deshabilitado.
MSC4108 y MSC4388 habilitados. Pruebas: tokens anteriores preservados, login contraseña migrada, descubrimiento OIDC, registro de cliente OAuth y device grant, rendezvous creado y leído por HTTPS. Pendiente: escaneo real desde el dispositivo del usuario.
Backup previo verificado: /mnt/media/matrix-backups/20261104-030211. No volver a ejecutar syn2mas tras iniciar MAS ni restaurar solo una base a ciegas.
