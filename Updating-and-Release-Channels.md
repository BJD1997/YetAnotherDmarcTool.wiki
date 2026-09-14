# Updating & Release Channels

## Docker Compose (CLI)

Change `IMAGE_TAG` in `.env` and redeploy, or use the in-app "Update now"
button (admin console) — it's wired to the `updater` service, which has
Docker socket access and pulls + redeploys automatically. Requires
`UPDATER_SHARED_SECRET` set (see
[Configuration Reference](Configuration-Reference)); without it, the admin
console still shows "update available" notices from the periodic check,
just without a one-click trigger.

## Portainer Stacks

Change the `IMAGE_TAG` environment variable and redeploy the stack —
Portainer re-pulls the image. The in-app "Update now" button doesn't apply
here; `docker-compose.portainer.yml` omits the `updater` service entirely.

## Azure Container Apps

Re-run the deployment (button or `az deployment group create`) with a new
`imageTag` — updates the `api`, `worker`, and resolver sidecar images
together. Manually: `az containerapp update -n <namePrefix>-api -g <rg>
--container-name api --image ghcr.io/bjd1997/yetanotherdmarctool:<tag>`
(and `--container-name worker` for `-worker`). If a release adds
migrations, run the migrate job again:
`az containerapp job start -n <namePrefix>-migrate -g <rg>`.

## Release channels

Tags follow `vX.Y.Z-betaN` → `vX.Y.Z-rcN` → `vX.Y.Z` as a line stabilizes.
`master` tracks the latest stable release; new feature work happens on its
own `vX.Y-beta` branch until it's ready to promote. `latest` (the default
`IMAGE_TAG`) tracks the newest published stable tag, not `master`'s tip.

---
*[← Production & Scaling](Production-and-Scaling) · [Home](Home)*
