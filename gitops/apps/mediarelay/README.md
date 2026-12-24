# MediaRelay homelab

Argo CD administra este directorio y su Job de migración. El Image Updater sigue
`ghcr.io/ismola/mediarelay-server:main` y persiste el digest en Kustomize.
La ruta Gateway API utiliza Traefik y el túnel de Cloudflare existente.

El PostgreSQL compartido mantiene un rol y una base dedicados. La aplicación
lee la conexión de `mediarelay-db/MEDIARELAY_DATABASE_URL` y el registro protegido
y las métricas de `mediarelay-app`. Ambos Secrets se aprovisionan fuera de Git.

Prometheus usa el ServiceMonitor de este directorio. Grafana incorpora el
[dashboard MediaRelay](../monitoring/grafana/dashboards/mediarelay.json)
mediante Git Sync. Comprueba el estado operativo con el endpoint público
`/readyz` y el estado de sincronización de Argo CD.

La Raspberry Pi ejecuta el stack Git de Portainer definido en
[MediaRelay](https://github.com/Ismola/MediaRelay), con estado en
`/var/lib/mediarelay`, fuentes bajo `/srv/mediarelay/sources` y el
agente NetworkManager en systemd. La fuente Git de Portainer comprueba la
imagen cada cinco minutos. El lector USB registrado usa un montaje de solo
lectura y el límite de memoria del contenedor se aplica mediante cgroups.
