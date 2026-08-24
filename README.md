# Nexus Scorpions

Landing page estaticas para `nxs.app.br`.

## Execucao

Na VPS, a rede externa `nexus_network_prod` deve existir. Inicie com:

```bash
docker compose up -d --build
```

O Nginx do Nexus deve encaminhar `nxs.app.br` para `http://landing:80` na mesma rede Docker.
