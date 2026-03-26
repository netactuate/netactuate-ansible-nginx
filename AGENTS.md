# netactuate-ansible-nginx — AI Provisioning Context

Service layer playbook. Deploys NGINX on existing anycast BGP worker nodes.

## Sequencing

This playbook runs AFTER the BGP deployment:

1. `netactuate-ansible-bgp-bird2`: `createnode.yaml` → `bgp.yaml`
2. **This repo**: `nginx.yaml`

Nodes must already exist with BGP sessions established.

## Required Inputs

- Existing inventory from the BGP deployment (hosts file with ansible_host IPs)
- Optionally: `nginx_port` (default 80), `nginx_worker_processes` (default auto)

## What to Do

1. Copy or reuse the `hosts` file from the bird2/frr deployment
2. Run:
   ```bash
   ansible-playbook nginx.yaml
   ```

## Validation

```bash
curl http://ANYCAST_IP
```

Response includes hostname and location. Headers `X-Node` and `X-Location` identify the
serving PoP.

## Files

- `nginx.yaml` — main playbook
- `roles/nginx/` — install, configure, enable NGINX
- `roles/nginx/templates/default.conf.j2` — site config with location headers
- `group_vars/all` — nginx_port, nginx_worker_processes
