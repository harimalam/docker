### `README.md` for Cloudflare Tunnel Management

# Cloudflare Tunnel Management (arch-homelab)

This tunnel is **Locally Managed**. Do not edit hostnames in the Cloudflare Dashboard; they must be updated here and synced via CLI.

## 1. Add a New Domain

To add a new service (e.g., `api-arch.harimalam.in`):

### Step A: Update `config.yml`

Add the new hostname to the `ingress` section **above** the 404 rule:

```yaml
ingress:
  - hostname: api-arch.harimalam.in
    service: http://traefik:80
  - service: http_status:404
```

### Step B: Sync DNS Record

Run this command to create the CNAME automatically:

```bash
docker run --rm -it -v $(pwd)/data:/home/nonroot/.cloudflared \
cloudflare/cloudflared tunnel route dns [TUNNEL_UUID] api-arch.harimalam.in

```

### Step C: Restart Tunnel

```bash
docker compose restart cloudflared

```

---

## 2. Remove a Domain

To completely remove a service:

### Step A: Delete from `config.yml`

Remove the hostname lines from the `ingress` section.

### Step B: Delete DNS Record

You must do this manually in the [Cloudflare DNS Dashboard](https://dash.cloudflare.com/) by deleting the CNAME record for that subdomain.

Go to the [Cloudflare DNS Dashboard](https://dash.cloudflare.com/):

1. Find the CNAME record for the subdomain.
2. Select **Edit** -> **Delete**.

_Note: The CLI cannot delete DNS records._

### Step C: Restart Tunnel

```bash
docker compose restart cloudflared

```

---

## 3. Troubleshooting

- **Check Logs:** `docker logs -f cloudflared`
- **Check Config Syntax:** `docker exec -it cloudflared cloudflared tunnel ingress validate`
- **List Active Routes:** `docker run --rm -it -v $(pwd)/data:/home/nonroot/.cloudflared cloudflare/cloudflared tunnel route dns list`

---

## Important File Paths

- **Config:** `./data/config.yml`
- **Credentials:** `./data/b2213c7e-8ddc-4ae3-afc4-37d7c6041e83.json`
- **Cert:** `./data/cert.pem`
