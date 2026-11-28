# Object store

MetaHub keeps two kinds of data in an S3-compatible object store:

- **blobs** — layer content and other byte streams, addressed by digest
- **manifests** — image manifests, indexes and OCI artefacts

Everything else (collections, profiles, rules, relationships) lives in Neo4j.
The object store is therefore the part you must be able to back up, restore and
size independently.

## What a backend has to support

The registry talks to storage through nine standard S3 operations and nothing
else:

| Operation | Used for |
|---|---|
| `BucketExists` | startup check |
| `MakeBucket` | creating the `blobs` and `manifests` buckets |
| `PutObject` | layers, manifests, and multipart uploads for large layers |
| `StatObject` | existence and size checks |
| `GetObject` | serving blobs and manifests |
| `PresignedGetObject` | handing out time-limited download URLs |
| `ListObjects` | listing a digest prefix |
| `RemoveObject` | single-object cleanup |
| `RemoveObjects` | bulk cleanup |

Bucket notifications, object lock, versioning, lifecycle rules and tagging are
**not** used, and a backend that does not implement them is fine.

This list is compile-checked against the code by `misc/probe/s3probe` in
`metahub-api`: it runs all nine calls against a live endpoint, including a
multipart upload and a presigned GET. A backend is supported when that probe
passes.

## Backend matrix

| Deployment | Backend | Why |
|---|---|---|
| Demo and quickstart | **RustFS** (`rustfs/rustfs`) | Apache-2.0, official image, anonymously pullable, pinned by digest |
| Production | any S3-compatible store | Ceph RGW, Garage, SeaweedFS, AWS S3, … |

The choice for the demo is about reproducibility, not about endorsing one
vendor: a visitor must be able to pull every image without an account. For
production, pick the store your platform already operates and run the probe
against it once.

!!! note "MinIO"
    Older instructions and test stacks used MinIO. Its quay.io images now
    answer `401` for anonymous pulls and the Docker Hub images were removed, so
    it is no longer a viable default for a public quickstart. Existing
    deployments keep working unchanged — the S3 surface is the same.

## Configuration

The store is configured in the `minio` block of the API configuration (the name
is historical; it is the S3 block):

```yaml
minio:
  url: rustfs:9000            # internal endpoint
  region: us-east-1
  user: <access key>
  password: <secret key>
  ssl: false
  redirect: false
  public_url: registry.example.org:9000   # optional, for presigned URLs
  public_ssl: false
  blobs:
    bucket: blobs
  manifests:
    bucket: manifests
```


Two endpoints can be set: `url` is what the API uses inside the cluster,
`public_url` is what presigned URLs point at when clients reach storage through
a different address. A bucket may override any of these keys under
`minio.blobs.` / `minio.manifests.`.

## Operating the demo store

The compose stack starts RustFS with the credentials from the generated
`misc/config/compose.env` (`MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD` map to
`RUSTFS_ACCESS_KEY` / `RUSTFS_SECRET_KEY`):

```bash
task compose:up:data          # neo4j, rustfs, registry
```

- **S3 endpoint** — `http://localhost:9000`
- **Console** — `http://localhost:9001`
- **Data** — the named volume `rustfs-data`
- **Health** — `GET /health` (not `/minio/health/live`)

Check that the store satisfies the registry's contract:

```bash
set -a; . misc/config/compose.env; set +a
go run ./misc/probe/s3probe -endpoint localhost:9000
```

### Day-to-day operations

Any S3 client works. With the `rc` client that ships inside the RustFS image:

```bash
rc alias set local http://localhost:9000 "$RUSTFS_ACCESS_KEY" "$RUSTFS_SECRET_KEY"
rc bucket list local/
rc bucket list local/manifests
```

`mc`, `aws s3` and `rclone` work against the same endpoint — the registry has no
vendor-specific dependency.

### Backup and restore

Copy both buckets; the graph is backed up separately.

```bash
rclone sync local:blobs    /backup/blobs
rclone sync local:manifests /backup/manifests
```

Restore is the same in reverse. Manifests reference blobs by digest, so copy
blobs first. After a restore, resolve a few known manifests to confirm that
every referenced blob is present.

## Moving to a different backend

1. Run the probe against the target store.
2. Copy `blobs`, then `manifests`.
3. Point the `minio` block at the new endpoint and restart the API.
4. Resolve a handful of tags per profile and verify the digests match what the
   old store served.

Keep the old store readable until step 4 passes; that is your rollback.
