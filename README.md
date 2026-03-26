# netactuate-ansible-nginx

Deploys NGINX on existing anycast worker nodes provisioned by
[netactuate-ansible-bgp-bird2](https://github.com/netactuate/netactuate-ansible-bgp-bird2).
Run this **after** your anycast BGP infrastructure is deployed and verified.

## What This Deploys

On each existing anycast node:

1. NGINX installed and enabled
2. A default site page identifying the node hostname and PoP location
3. Response headers (`X-Node`, `X-Location`) for anycast routing verification

End state: `curl http://YOUR_ANYCAST_IP` returns a response from the nearest PoP,
with headers showing which node served the request.

## Prerequisites

- Existing anycast nodes from [netactuate-ansible-bgp-bird2](https://github.com/netactuate/netactuate-ansible-bgp-bird2)
  (or [netactuate-ansible-bgp-frr](https://github.com/netactuate/netactuate-ansible-bgp-frr))
- BGP sessions established and anycast IPs bound
- Ansible and venv already set up (from the BGP deployment)

### Control Node Setup (macOS / Linux / Windows / AI-Assisted)

If you already completed the BGP deployment, your environment is ready. Otherwise see the
[bird2 repo](https://github.com/netactuate/netactuate-ansible-bgp-bird2) for setup instructions.

## Configuration

### group_vars/all

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `nginx_port` | integer | `80` | Port NGINX listens on |
| `nginx_worker_processes` | string | `auto` | NGINX worker process count |

### Inventory

Reuse the `hosts` file from your BGP deployment, or create one pointing to existing nodes:

```ini
[nodes]
myapp-LAX-edge1.example.com ansible_host=203.0.113.10 ansible_user=ubuntu
myapp-FRA-edge1.example.com ansible_host=203.0.113.11 ansible_user=ubuntu
```

## Deployment

```bash
source .venv/bin/activate
ansible-playbook nginx.yaml
```

## Validation

```bash
curl http://YOUR_ANYCAST_IP
```

Expected response:
```html
<h1>myapp-LAX-edge1.example.com</h1>
<p>Location: LAX</p>
```

Check response headers:
```bash
curl -I http://YOUR_ANYCAST_IP
```

Look for `X-Node` and `X-Location` headers identifying which PoP served the request.

## Related Resources

- [netactuate-ansible-bgp-bird2](https://github.com/netactuate/netactuate-ansible-bgp-bird2) — BGP prerequisite
- [netactuate-ansible-varnish](https://github.com/netactuate/netactuate-ansible-varnish) — Add Varnish caching in front of NGINX
- [NetActuate Portal](https://portal.netactuate.com)

## Need Help?

- NetActuate support: support@netactuate.com
