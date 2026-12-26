# Homelable

Homelable es una herramienta para desplegar y gestionar aplicaciones y servicios en el homelab. Su stack está configurado bajo la ruta `Compose/Homelable/`.

## Configuración y Despliegue

Sigue los estándares definidos en [[Convenciones]] y [[Despliegue]].

- **Frontend:** `3003` (definido en `.env` mediante `HOMELABLE_PORT`; `3000` ya lo usa Homepage).
- **Backend:** `8002` en el host, solo para comunicación interna con frontend/MCP.
- **MCP:** `8001` (definido en `.env` mediante `HOMELABLE_MCP_PORT`).
- **Ruta de configuración:** `/home/villacus/homelable/config`
- **Red:** el backend usa `network_mode: host` para que el escáner pueda descubrir la LAN y las MAC; frontend y MCP usan la red bridge del stack.
- **Docker socket:** no se monta; Homelable no lo requiere según su compose oficial.

Para desplegar manualmente:
```bash
ssh pilla "mkdir -p /home/villacus/homelable/config"
ssh pilla "docker compose --env-file /home/villacus/Homelab/Compose/Homelable/.env -f /home/villacus/Homelab/Compose/Homelable/docker-compose.yml up -d"
```

Enlaces: [[Servicios]] · [[Despliegue]] · [[Convenciones]] · [[000 - Index]]
