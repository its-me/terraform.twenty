# terraform.twenty

Terraform config that deploys [Twenty](https://twenty.com) CRM to Google Cloud Run, on the
shared network, Cloud SQL and Redis from
[terraform.infrastructure](https://github.com/its-me/terraform.infrastructure).

## What it creates

- **Cloud Run service `twenty`**, the server, running
  `docker.io/twentycrm/twenty:<image_tag>`.
  - It runs database migrations and registers cron jobs.
  - It keeps one instance warm and allows unauthenticated invocation, so the shared load
    balancer can reach it.
  - Its startup probe allows about 10 minutes, because Twenty's boot can be slow.
- **Cloud Run worker pool `twenty-worker`**, running `yarn worker:prod` on a fixed
  number of instances, with migrations and cron registration turned off.
- **A database and user** (`default` and `twenty` by default) on the shared Cloud SQL
  instance. It uses Redis DB index `redis_db` (default 0) on the shared Memorystore
  instance.
- **GCS bucket `<project_id>-twenty`** for file storage, used through GCS's
  S3-compatible API with an HMAC key.
- **Secret Manager secrets** for `PG_DATABASE_URL`, `ENCRYPTION_KEY`,
  `FALLBACK_ENCRYPTION_KEY`, `APP_SECRET`, and the storage secret. The keys are generated
  randomly.
- **Service account `twenty-cloud-run`**, shared by the server and the worker, with access
  to the secrets, the bucket and Cloud SQL.

This config doesn't create the shared network, Cloud SQL instance or Redis instance; it
reads them back by name. It also doesn't create the load balancer or DNS records; those
come from `backends` in terraform.infrastructure.

`ENCRYPTION_KEY` encrypts data stored in the database. If it's lost, that data can't be
decrypted, so back up the secret before replacing or destroying it.

## Prerequisites

In terraform.infrastructure, a part that provides the network (with VPC connector),
Cloud SQL and Redis, and a `backends` entry routing your domain to Cloud Run service
`twenty`.

## Usage

```sh
cp terraform.tfvars.example terraform.tfvars  # set project_id, region, domain
terraform init
terraform apply
```

`cloud_run_url` works immediately. The custom domain works once DNS points at the load
balancer and its managed certificate is active.

## Main inputs

| Name | Description | Default |
|---|---|---|
| `project_id` | GCP project ID. | required |
| `region` | Region for all resources. | required |
| `domain` | Public hostname, e.g. `crm.example.com`. | required |
| `image_tag` | Twenty image tag. | `"latest"` |
| `network_name`, `postgresql_instance_name`, `redis_instance_name` | Names of the shared resources. | `"tools"`, `"postgresql0"`, `"redis0"` |
| `postgresql_name`, `postgresql_user` | Database and user to create. | `"default"`, `"twenty"` |
| `redis_db` | Redis DB index; must be unique per app on the instance. | `0` |
| `server_cpu`, `server_memory` | Server resources; migrations need about 2Gi. | `"1"`, `"2Gi"` |
| `server_min_instance_count`, `server_max_instance_count` | Server instance range. | `1`, `1` |
| `worker_cpu`, `worker_memory`, `worker_instance_count` | Worker resources and instance count. | `"1"`, `"512Mi"`, `1` |

See [variables.tf](variables.tf) for the rest.

## Outputs

`cloud_run_url`, `domain`, `storage_bucket`, and the shared resources' names and
addresses: `postgresql_instance_name`, `postgresql_private_ip`, `postgresql_port`,
`postgresql_instance_connection_name`, `redis_instance_name`, `redis_host`, `redis_port`.

## Destroying

Destroy this repo before the terraform.infrastructure part it uses. `terraform destroy`
here only removes what this repo owns: the server, the worker pool, the secrets, the
service account, the bucket, and this app's database and user. The bucket has
`force_destroy = false`, so empty it first.

## License

[MIT](LICENSE)
