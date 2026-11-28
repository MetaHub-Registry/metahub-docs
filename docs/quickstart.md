# Quickstart

MetaHub in five minutes: a registry, a web UI, Neo4j and an S3-compatible object
store, started from published images. Nothing is compiled and no Go toolchain is
needed.

## Requirements

- Docker with Compose v2 (`docker compose version`)
- about 3 GB of disk for images and volumes
- ports **8080**, **8082**, **9000** and **9001** free

## Start it

```bash
git clone https://github.com/MetaHub-Registry/metahub-api
cd metahub-api
./quickstart.sh
```

The first run pulls four images and generates credentials into
`.quickstart.env`:

```
MetaHub is up:

  registry    http://localhost:8080
  web UI      http://localhost:8082
  S3          http://localhost:9000   (console http://localhost:9001)
  login       admin / <generated password>

Stop with ./quickstart.sh stop, remove data with ./quickstart.sh clean.
```

| endpoint | what it is |
|---|---|
| <http://localhost:8080> | registry API — `/v2/`, `/auth`, `/api/v1` |
| <http://localhost:8082> | web UI |
| <http://localhost:9000> | S3 endpoint for layers and manifests |
| <http://localhost:9001> | object store console |

The password is printed once. It is also in `.quickstart.env`, which is the only
copy — the file is ignored by Git.

## Check that it works

```bash
./misc/quickstart/smoke.sh
```

```
smoke ok: pushed demo/hello:smoke, pulled the layer back
```

The script authenticates with the generated login, pushes a config, a layer and
a manifest, then pulls the layer back and compares it. This is the same check CI
runs on every change to the quickstart.

The stack seeds one profile, `generic`, when it starts. Without a profile,
pushes are rejected with `403 failed to authorize push for profile 'generic'` —
that is the first thing to look at if a push fails.

## Stop, restart, reset

| command | effect |
|---|---|
| `./quickstart.sh stop` | stop the containers, keep data |
| `./quickstart.sh` | start again — same data, same credentials |
| `./quickstart.sh clean` | stop and remove the data volumes |

`clean` removes the volumes but keeps `.quickstart.env`. If you delete that file
as well, the next start generates new credentials — and an existing Neo4j volume
still holds the old password, so run `clean` before regenerating.

## Troubleshooting

**A port is already in use.** Something else is on 8080, 8082, 9000 or 9001.
`./quickstart.sh stop` reclaims those the stack took; otherwise stop the other
process or change the port mapping in `docker-compose-quickstart.yaml`.

**The UI loads but shows no data.** The UI reads the API from
`http://localhost:8080` (`METAHUB_API_URL` in the compose file). If you changed
the registry port, change that value too and restart.

**`Neo.ClientError.Security.Unauthorized` in the API log.** Credentials were
regenerated against an existing volume: `./quickstart.sh clean`, delete
`.quickstart.env`, start again.

**The seed did not run.**

```bash
docker compose --env-file .quickstart.env -f docker-compose-quickstart.yaml logs seed
```

## Next

- [Object store](object-store.md) — what the registry needs from S3, and backup
- [Manipulations](manipulations.md) — how layers compose per profile
- [Profile resolution](profile-resolution.md) — how a client gets its profile
- [API reference](api.md) — `/api/v1`
