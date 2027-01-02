# lastfm-userbar

Deploys the lastfm-userbar Flask app as a Docker container with an nginx location config.

## What it does

- Creates the app directory on the remote host
- Syncs application code via rsync (excludes `ansible/`, `.git/`, `__pycache__/`)
- Builds a Docker image from `sources/Dockerfile` (only when code changed)
- Runs the container on the configured Docker network, injecting secrets as env vars
- Deploys the nginx location config (backend resolved per request via `resolver` + `set`, so a recreated container's new IP needs no nginx restart) and removes the static upstream file older deploys left; reloads nginx on change

## Variables

Variables from `defaults/main.yml` (operator-overridable):

| Variable | Default | Description |
|---|---|---|
| `lastfm_userbar_container_name` | `lastfm-userbar` | Docker container name |
| `lastfm_userbar_image` | `lastfm-userbar` | Docker image name |
| `lastfm_userbar_port` | `8100` | Port the container listens on |
| `lastfm_userbar_app_dir` | `{{ docker_volumes_directory }}/lastfm-userbar/app` | Remote code sync destination (build context of the image; no state lives here). Before 22.11.2026 it defaulted to `/opt/lastfm-userbar/app`; the old directory is left behind on upgrade and can be deleted |
| `docker_volumes_directory` | `/opt/docker` | Root for Docker-managed volumes |
| `nginx_confd_path` | `{{ docker_volumes_directory }}/nginx/conf.d` | nginx `conf.d` directory |
| `nginx_custom_upstream_path` | `{{ nginx_confd_path }}/custom-upstream` | nginx upstream config directory (only used to remove the old upstream file) |
| `nginx_docker_container_name` | `nginx-server` | Running nginx container name |

Variables required in inventory `group_vars` (not in defaults):

| Variable | Description |
|---|---|
| `lastfm_userbar_domain` | Domain name used to name nginx config files |
| `docker_network` | Docker network to attach the container to |

Secrets injected as container env vars at deploy time via Infisical:

| Infisical key | Container env var |
|---|---|
| `lastfm-shared-secret-lastfm-userbar` | `SECRET_KEY` |
| `lastfm-api-key-lastfm-userbar` | `LASTFM_API_KEY` |

## Usage

```bash
cd ansible
ansible-playbook -i inventories/zelgray.work/ playbooks/deploy.yml
```

## Container hardening

The container runs as the image's fixed non-root user (UID `10001`, set in `sources/Dockerfile`) with `cap_drop: [ALL]`, `no-new-privileges:true` and a read-only root filesystem (`lastfm_userbar_cap_drop`, `_security_opts`, `_read_only`, `_tmpfs`). The service mounts no volume and writes no file at run time (userbars are rendered in memory), so nothing is `chown`ed and `PYTHONDONTWRITEBYTECODE=1` keeps Python from trying to write `.pyc` files.

- gunicorn runs with `--worker-tmp-dir=/dev/shm`: its worker heartbeat files live on Docker's tmpfs `/dev/shm`, which stays writable with a read-only root.
- gunicorn runs with `--no-control-socket`: since gunicorn 25 it creates a control socket (for `gunicornc`) under the user's home directory, which does not exist in the image and would be read-only anyway (`Control server error: Read-only file system: '/home/app'`); nothing uses it.
- `/tmp` is a small `noexec` tmpfs as a precaution; a smoke test in throwaway containers (this image, the same flags) rendered every page and userbar with and without it, so it is not required today.
- No exceptions: no capability is added back and there is no other writable path.

## Notes

- The Docker image is rebuilt only when rsync reports changes (`_sync.changed`).
- Nginx is reloaded via `docker exec nginx -s reload` rather than restarting the container.
- The role uses `become: yes` only for tasks that require root (file creation, Docker, nginx).
