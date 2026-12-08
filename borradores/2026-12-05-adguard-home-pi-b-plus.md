# AdGuard Home en Raspberry Pi Model B+ — 2026-12-05

## Resultado

- **Pi Model B+ v1.2 (2014, BCM2835 armv6, 512 MB)** sirviendo DNS con bloqueo de ads para toda la red.
- **AdGuard Home v1.0.1** (binario `linux_armv6`), servicio systemd (auto-start), DNS en `0.0.0.0:53`, UI en `:3000`.
- Dirección: **192.168.18.186** · UI: **http://192.168.18.186:3000**
- Router Huawei EG8021V5 (Euskaltel) entrega la Pi como DNS por DHCP — verificado end-to-end (`doubleclick.net → 0.0.0.0`, log `FilteredBlackList`).
- OS: Raspberry Pi OS Lite 13 (trixie), 32-bit. Hostname `adguard`, usuario `sasha`, 3 claves SSH instaladas.
- Backup de la tarjeta SD original (Android 2017–2018): `~/Backups/sd32-phone-2018/` (1.2 GB esenciales: grabaciones de clase DCIM + audiobook). Fotos personales: cero en la tarjeta.

## 💡 Tip: arreglar el DNS en el router (campo Primary DNS bloqueado)

- **Video con la solución: https://www.youtube.com/watch?v=_N_xG4GQzVY**
- El firmware ISP (Euskaltel) bloquea el campo *Primary DNS Server* en LAN → DHCP Server.
- Lo que funcionó aquí: override de DNS en la conexión WAN (Forward Rules → WAN Config) → el proxy DNS del router ahora reenvía por la Pi.
- Plan B (si el router no colabora): DNS por dispositivo (iPhone: Config DNS Manual; Android: IP estática + DNS 1). Dejar **Secondary DNS vacío** — un secundario público filtra pedidos alrededor del bloqueador.

## Datos clave

- **Login Pi:** `ssh -i ~/.ssh/id_ak sasha@192.168.18.186` (claves `id_ak`/`id_at`/`id_bg` instaladas; están scopeadas en `~/.ssh/config` a otros hosts — usar `-i` o agregar bloque `Host adguard`).
- **Admin AGH:** usuario `sasha`; contraseña = bootstrap (cambiarla; el plaintext vivió solo en el chat y `/tmp/pi-bootstrap-pw` del laptop — no guardar aquí).
- **Assets de re-flash:** `~/Backups/raspios_lite_armhf.img(.xz)` + `~/Backups/flash-pi.sh` (escribe imagen + inyecta ssh/userconf/hostname/claves + verify).
- **MAC Pi:** `b8:27:eb:44:b2:74` — reservar en router como IP estática.
- Bloqueo activo: AdGuard DNS filter (200k reglas, filtro id=1). Extra opcional: Hagezi (`https://hagezi.net/dns/pro.txt`).
- API v1.0.1: querylog movió a `/control/querylog` (sin underscore); schema del wizard: `{web:{ip,port},dns:{ip,port},username,password}`.

## La saga del lector (por qué las tarjetas "muertas" no estaban muertas)

- **Lector Super Top SY-T18 (14cd:1212)** (genérico €5, behind 2 hubs USB2 en cadena): **ACKea escrituras pero no las commitea** — `dd` terminaba OK y tras power-cycle el sector 0 seguía sirviendo el MBR viejo. Miente a nivel de firmware.
- Funciona bien en **puerto directo** (sin hubs). Regla: nunca confiar en un flash sin verificación **escribir → power-cycle → leer de vuelta**.
- La tarjeta Android de 32 GB se jubiló igual (rot at-rest desde 2018: thumbnails de podcasts corruptos en la tarjeta misma). Tarjeta Bullseye reutilizada — verificada sin nada personal antes de borrar (`/home/pi` stock + PDF oficial).
- Los errores de lectura/USB-resets de dmesg eran el lector+hub, no las tarjetas.

## Diagnóstico 2026-12-07: "AdGuard rompe YouTube" — falso positivo

- Síntoma: navegador de este laptop (192.168.18.20) pide `rr1/rr3---sn-ab5l6nsr.googlevideo.com` → NXDOMAIN → spinner infinito.
- **AdGuard inocente**: respuestas byte-idénticas a 1.1.1.1/8.8.8.8 en todos los dominios YouTube; 0 entradas filtradas en querylog; `sn-ab5l6nsr` es NXDOMAIN **en Cloudflare, Google y Quad9 a la vez** — clúster CDN retirado. El manifiesto de reproducción (cacheado o servido por la API) apuntaba a un edge muerto.
- Fix: limpiar caché del navegador / ventana incógnito / reiniciar app → manifiesto fresco con clúster vivo (`sn-2capjvn-x1xl` resolvía bien ese mismo día).
- Reset de contraseña AGH hecho (bcrypt vía `htpasswd -bnBC 10` → stop → yaml línea 16 → start). La vieja bootstrap se recuperó offline del chat verificándola contra el hash SHA-512 de `flash-pi.sh` (salt conocido, sin brute-force).
- Gotcha API v1.0.1: querylog sin underscore; entradas llevan `status` (NOERROR/NXDOMAIN) y `cached`, el bloqueo real se ve en `reason`/`rules`.

## Pendientes

- [x] Cambiar contraseña admin de AGH — hecho 2026-12-07 (queda rotar Linux `passwd`; el plaintext nuevo vive en `/tmp/pi-new-pw` del laptop).
- [ ] Confirmar reserva DHCP estática en el router (MAC → 192.168.18.186).
- [ ] Opcional: lista Hagezi Pro.
- [x] Bloque `Host adguard` en `~/.ssh/config` (2026-12-07: añadido y ya gestionado por chezmoi → `dot_ssh/private_config`; `ssh adguard` sin user/clave/IP).
