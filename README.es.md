[English](README.md) | Español

# Homelab Media Library

Stack autoalojado para mi colección personal de cómics, manga, novelas y música: Komga con Komf para los metadatos, un proxy inverso de Komga detrás de Cloudflare, Suwayomi como lector de manga, Navidrome para streaming de música y una copia de seguridad nocturna del estado de Komga.

> **Solo documentación.** Este repositorio describe la configuración y las decisiones que hay detrás. No contiene el código fuente upstream de Komga, Komf, Suwayomi ni Navidrome, que pertenece a sus autores y se distribuye bajo sus propias licencias. El fichero compose es un extracto sanitizado: hostnames, puertos, rutas y credenciales son placeholders.

## Insignias

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)
![Komga](https://img.shields.io/badge/Komga-Cómics%20%26%20Manga-0066CC.svg)
![Komf](https://img.shields.io/badge/Komf-Metadatos-F5A623.svg)
![Suwayomi](https://img.shields.io/badge/Suwayomi-Lector%20de%20Manga-6E40C9.svg)
![Navidrome](https://img.shields.io/badge/Navidrome-Música-1DB954.svg)
![Licencia: AGPL-3.0](https://img.shields.io/badge/Licencia-AGPL--3.0-blue.svg)

## Por qué

Cómics, manga y música estaban repartidos entre carpetas, dispositivos y apps. El objetivo era un sitio para cada tipo de medio, con metadatos correctos, un lector que funcione desde el navegador o el móvil, y una copia de seguridad que de verdad se pueda restaurar. Todo corre en un único servidor Ubuntu en casa, sin que ninguna nube de terceros guarde la colección.

## Arquitectura

```mermaid
flowchart LR
    subgraph Internet
        U[Lector en móvil o navegador]
    end

    subgraph Edge
        CF[Túnel de Cloudflare<br/>TLS termina aquí]
    end

    subgraph Server["Homelab Ubuntu (Docker, una red bridge)"]
        P[komga-proxy<br/>nginx, HTTP plano]
        K[Komga<br/>cómics y manga]
        KF[Komf<br/>enriquecimiento de metadatos]
        S[Suwayomi<br/>lector y descargador de manga]
        N[Navidrome<br/>streaming de música]
        MANGA[(carpeta de manga)]
        COMICS[(carpeta de cómics)]
        MUSIC[(carpeta de música, solo lectura)]
        SNAP[(directorio de instantáneas SQLite)]
        DUP[Duplicati<br/>copia programada]
    end

    U -->|HTTPS| CF --> P --> K
    KF <-->|eventos de biblioteca y API| K
    S -->|capítulos CBZ| MANGA
    K --- MANGA
    K --- COMICS
    N --> MUSIC
    K -->|sqlite .backup, diario| SNAP --> DUP
```

Puntos clave:

- **Un solo punto de entrada público**: la web de Komga y OPDS, a través del túnel y el proxy. Navidrome y Suwayomi no pasan por el túnel y están pensados para la red local.
- **Komf nunca está expuesto a Internet.** Su UI de administración escucha solo en loopback y habla con Komga por la red interna.
- **Suwayomi y Komga comparten la carpeta de manga.** Suwayomi descarga los capítulos como CBZ en la carpeta que Komga ya indexa, así que no hay paso de importación.
- **Navidrome ve la carpeta de música en solo lectura.** No puede modificar ni borrar ficheros de la biblioteca.

## Stack

| Servicio | Función | Imagen |
|---|---|---|
| Komga | Servidor de cómics, manga y libros con OPDS | `gotson/komga` |
| Komf | Búsqueda de metadatos disparada por eventos de Komga | `sndxr/komf` |
| komga-proxy | Proxy inverso nginx delante de Komga | `nginx` |
| Suwayomi | Lector de fuentes de manga y descargador CBZ | `ghcr.io/suwayomi/tachidesk` |
| Navidrome | Servidor de música compatible con Subsonic | `deluan/navidrome` |
| Duplicati | Copia programada del directorio de instantáneas | `duplicati/duplicati` |

## Funcionalidades

- Bibliotecas de cómics y manga indexadas por Komga, con progreso de lectura por usuario.
- Komf enriquece las bibliotecas de Komga con metadatos. Cada biblioteca tiene un tipo (cómic, manga, novela) y cada tipo tiene su propio orden de proveedores, así una serie de manga no recoge metadatos de cómic.
- Suwayomi descarga capítulos en CBZ y los deja donde Komga los lee.
- Navidrome sirve música por la API de Subsonic, con reescaneos programados.
- Copia nocturna de las bases de configuración de Komga, verificada por log.

## Decisiones de configuración

### Komga detrás de un proxy, no publicado directamente

Komga escucha solo en su puerto interno (`expose`, no `ports`). El proxy nginx es el único salto desde el túnel:

- `proxy_buffering off` y timeouts de lectura largos, para que las descargas de CBZ grandes y el streaming de páginas no se corten.
- `X-Forwarded-Proto https` fijado explícitamente porque el TLS termina en el borde; sin esto, Komga genera enlaces `http://`.
- Un bloque `server` catch-all redirige las peticiones con un `Host` desconocido al nombre canónico, en lugar de servir la biblioteca con cualquier hostname.

### Komf como no-root, sin nuevos privilegios

Komf corre como UID/GID `1000:1000` con `no-new-privileges`, y su puerto de administración solo se liga a `127.0.0.1`. Necesita escritura únicamente en su propio directorio de configuración.

### Música montada en solo lectura

El volumen de música es `:ro`. Navidrome lee etiquetas y sirve streams; no tiene motivo para escribir en la biblioteca, así que un escáner defectuoso o comprometido no puede alterar los ficheros.

### Carpeta de manga compartida, un escritor por responsabilidad

Suwayomi escribe ficheros CBZ y Komga solo los lee, ambos a través del mismo bind mount. El estado de Komga vive en un directorio de configuración separado, así que la carpeta de biblioteca contiene solo la colección.

### Límites de memoria y ajuste de la JVM

Komga tiene un límite de 1,5 GB con un heap de 512 MB a 1 GB, G1 y deduplicación de strings, lo que mantiene el servidor respondiendo durante los escaneos grandes. Komf usa Shenandoah con heurística compacta y liberación periódica de heap nativo, porque está casi siempre inactivo y se despierta por eventos.

### Logs acotados

Komga usa el driver de logs `local` con un límite de 10 MB y tres ficheros, así que un escaneo largo no llena el disco.

## Copias de seguridad

Komga guarda su estado en bases SQLite en modo WAL. Copiar esos ficheros mientras Komga escribe produce copias inconsistentes, y la validación de Duplicati falla con `DatabaseInconsistency`.

La solución es un script corto que se ejecuta una vez al día:

1. Para cada `*.sqlite` del directorio de configuración de Komga, ejecuta `sqlite3 <db> ".backup '<instantánea>'"`. Esto crea una copia atómica y consistente en un directorio de instantáneas aparte.
2. Para el contenedor de Duplicati si está en marcha, lanza una copia puntual del directorio de instantáneas y vuelve a arrancarlo.
3. Añade `OK` o las últimas líneas del fallo a un fichero de log.

El script termina con código distinto de cero si falla, así que una copia rota se ve en el log en lugar de generar un archivo inútil en silencio.

## Capturas

**Pantalla de acceso de Komga** (el punto de entrada público, tras el proxy):

![Acceso a Komga](docs/screenshots/komga-login.png)

**Ajustes de Suwayomi** (configuración del lector y del descargador, sin contenido de la biblioteca):

![Ajustes de Suwayomi](docs/screenshots/suwayomi-settings.png)

## Desplegar esta estructura

1. Copia `.env.example` a `.env` y rellena `TZ`, `MEDIA_ROOT` y `MUSIC_ROOT`.
2. Copia `komga-proxy/default.conf` y sustituye `ebook.example.com` por tu hostname.
3. Sustituye cada `<PLACEHOLDER>` de `docker-compose.example.yml` (puertos publicados) por valores que encajen en tu red.
4. `docker compose up -d`, y después crea las cuentas de administrador en la pantalla de primer arranque de cada aplicación.

No publiques Navidrome ni Suwayomi en `0.0.0.0` en un host expuesto al router. Enlázalos a la dirección de la LAN o a loopback, y pon cualquier acceso remoto detrás del túnel.

## Origen y configuración en este servidor

- Contenedor de Komga creado: 2026-11-06. Es la fecha del commit inicial.
- Los demás servicios se crearon en el mismo periodo (Komf en octubre de 2026, Navidrome y Suwayomi a principios de noviembre de 2026).
- La configuración descrita es el estado del servidor en el momento de escribir esto. Los cambios posteriores quedan registrados en el historial de commits.

## Software upstream

Komga, Komf, Suwayomi, Navidrome, nginx y Duplicati son proyectos de terceros con sus propias licencias y copyright. Este repositorio no incluye ni redistribuye su código. El fichero compose y la configuración de nginx son configuración original escrita para este servidor, publicada bajo AGPL-3.0 (ver [LICENSE](LICENSE)).
