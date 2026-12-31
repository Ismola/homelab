# Susan · Quality Support for Teachers

Web estática Astro publicada en https://susan.ismola.dev/.

- Código: https://github.com/Ismola/susan-qsforteachers
- GitHub Actions construye la imagen para amd64 y arm64 y la publica en GHCR.
- Argo CD descubre esta carpeta mediante el ApplicationSet de homelab.
- Argo Image Updater sigue el digest de `ghcr.io/ismola/susan-qsforteachers:main`.
- El HTTPRoute usa el Gateway Traefik existente y la entrada del túnel de Cloudflare ya configurada para este dominio.
- El formulario funciona en el navegador; no hay servicio de envío de correos ni almacenamiento de datos.

Para volver a una versión anterior, fija el digest previo en `kustomization.yaml`.
