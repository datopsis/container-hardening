# At-rest protection research for the November DISA refresh

Research date: 2026-11-29. Decision 10 in the
[owner worksheet](2026-11-owner-worksheet.md) is **DEFERRED**. This is a draft
reference and evidence-workflow proposal for
[PR #25](https://github.com/datopsis/container-hardening/pull/25), not a review,
platform qualification, implementation, or encryption/compliance claim.

The owner needs a separate answer for each place bytes persist: cluster API
objects, host secret stores and their source files, database/object volumes,
application-encrypted fields, temporary/spill paths, logs, snapshots and backups.
For each, identify the data class, owner, key boundary and recoverable copies.
A read-only secret mount establishes neither encrypted storage on its source
host nor protection of other workload data. TLS protects a different boundary.
FIPS module/version/environment validation stays **OPEN** under decision 4;
SC-13 remains research-required. Algorithm names, KMS availability and storage
encryption flags do not close that decision.

## What the two rules actually cover

- [V-257564](../srg/red-hat-openshift-container-platform-4-x-stig/rules/V-257564.md),
  `SV-257564r1262594_rule`, CCI-002476 / SC-28(1): OpenShift keystore encryption.
  Its changed documentation pointer does not establish configuration of a
  particular cluster, nor cover all application persistent volumes.
- [V-206407](../srg/web-server-srg/rules/V-206407.md),
  `SV-206407r1029555_rule`, CCI-001199 / SC-28: information-at-rest protection;
  changing its example to AES-256 supplies no storage evidence.
- [V-206431](../srg/web-server-srg/rules/V-206431.md) is narrower: encryption of
  stored user identifiers/passwords, with an explicit no-user-management NA
  condition. Decision 2 assigns its inventory-backed assessment to the
  storage/keystore layer; this research does not approve that proposal or
  broaden that rule to every kind of stored information.

## Platform mechanisms: configuration and evidence

Versioned vendor references below describe mechanisms, not the versions deployed
by Datopsis. Capture actual platform, driver and key-manager versions before
choosing configuration. Managed Kubernetes offerings can differ from upstream
and require their own provider evidence. Nothing was configured in this task.

### OpenShift: API/etcd encryption and workload storage

The OpenShift 4.21 guide describes unencrypted etcd by default and operator-managed
`APIServer` `spec.encryption.type` values `aesgcm` or `aescbc`. Covered resources
include secrets, config maps, routes and OAuth tokens. It describes automatic
migration and `Encrypted` conditions reporting `EncryptionCompleted` for the
relevant API servers. Backup restoration also needs encryption keys; the guide
requires keeping the key-containing static-resource archive separate from the
etcd snapshot. This protects the specified API resources, not every workload
filesystem. See [Red Hat, etcd encryption](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/etcd/etcd-encrypt).

**Proposed evidence:** version and cluster ID, redacted `APIServer` encryption
setting, completed migration conditions from kube/openshift/OAuth API components,
node/operator rollout health, protected backup/key-retention references and an
isolated restore result. For a dedicated nonsecret test object, retain a
restricted raw-etcd check demonstrating the expected encrypted representation;
do not publish production secret payloads or key-bearing configuration. Inventory
workload PVCs and their storage encryption separately. Configuration intent alone
is insufficient during an incomplete migration.

OpenShift 4.21 separately documents external KMS v2 with a plugin on every control
plane node and external Vault Enterprise prerequisites. It labels this capability
**Technology Preview**, requires `TechPreviewNoUpgrade`, and does not recommend
it for production. Its verification includes migration completion and a KMS-v2
ciphertext prefix in etcd. Do not infer that upstream Kubernetes KMS-v2 stability
makes this OpenShift integration production-supported. See [Red Hat, external key management](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/etcd/external-encryption-key-management).

**Proposed KMS evidence:** exact supported product/provider combination,
plugin deployment/health on each control-plane node, nonsecret provider identity,
key identifier/version, access policy and audit references, migration status,
synthetic ciphertext-format check, and isolated recovery/rotation evidence.
Select a supported mechanism for the actual release; this research does not
recommend enabling a preview feature on a production cluster.

### Kubernetes: API secrets, KMS providers and persistent volumes

Upstream API-resource encryption uses `EncryptionConfiguration` referenced by
`kube-apiserver --encryption-provider-config`. Resource selection and provider
ordering matter: the first provider encrypts new writes; `identity` provides
no encryption. Enabling a provider does not establish migration of old objects;
existing resources must be rewritten through a controlled migration. The guide
explicitly separates API data in etcd from mounted filesystem data, which needs
encrypted storage or application encryption. See [Kubernetes, encrypting confidential data](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/).

KMS envelope encryption separates the data-encryption operation from external
key protection. KMS v2 requires an API-server provider configuration and working
plugin endpoint, with provider/key lifecycle and operational availability part
of the design. See [Kubernetes, KMS provider configuration and verification](https://kubernetes.io/docs/tasks/administer-cluster/kms-provider/).

**Proposed evidence:** actual cluster version, consistent redacted provider/resource
settings across all API servers, plugin health and key IDs/policy, completed
migration inventory, and a synthetic raw-etcd ciphertext check. Record rotation
and restore behavior in an isolated fixture. Also trace each PVC through PV/CSI
volume handle to the actual encrypted backend/key; an encrypted Secret object
is not evidence for PostgreSQL data, object files, query spill or node logs.
Mounted plaintext remains accessible to the authorized process, so record its
access controls separately from encryption at rest.

### Podman and Compose: stored secrets and backing filesystems

Podman's default `file` secret driver stores a read-protected file; that is not
an encryption mechanism. The `pass` driver uses a GPG-encrypted file; `shell`
delegates to custom scripts, whose backend must be assessed. `podman secret
create --driver=pass` selects the documented encrypted driver. Secret replacement
only affects newly created containers, so rotation needs container recreation.
See [Podman, secret drivers and replacement](https://docs.podman.io/en/latest/markdown/podman-secret-create.1.html).

**Proposed evidence:** Podman version, rootless/rootful identity, nonsecret driver
metadata, backing-store location and encryption/key-manager configuration;
map file-driver stores, source files, Compose `.env`/secret files, container
storage and bind/named-volume data to their actual encrypted host filesystems.
For `pass`, additionally retain recipient/key fingerprint and access/rotation
policy, plus a synthetic encrypted-store/restart check. For `shell`, document the
real backend rather than assuming its scripts provide encryption. Avoid secret
payload output or container inspection dumps containing environment values.

Host-volume encryption can cover a file secret at rest while still leaving it
readable to authorized host/container processes. It does not erase copies on an
unencrypted source path or exported backup. `tmpfs` and restrictive permissions
are different controls; record swap, crash dumps and persistence paths before
making an absence-of-at-rest-copy claim. These are proposed inventory checks,
not findings about a live host.

### AWS EBS/KMS for VM hosts

EBS encryption uses AWS KMS for encrypted volumes and snapshots; attached volumes
can be encrypted or unencrypted independently. This is storage protection, not
application-level encryption against a process authorized to read a mounted
filesystem. See [AWS, EBS encryption](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-encryption.html).

Configure encryption and the intended KMS key when provisioning volumes and
snapshot copies. Regional encryption-by-default helps with new resources but
does not retrofit existing volumes/snapshots or change their associated key.
Existing unencrypted storage needs a planned migration rather than just a
settings toggle. See [AWS, encryption by default](https://docs.aws.amazon.com/ebs/latest/userguide/encryption-by-default.html)
and [EBS encryption behavior](https://docs.aws.amazon.com/ebs/latest/userguide/how-ebs-encryption-works.html).

**Proposed evidence:** map each workload mount to filesystem/device, attached
EBS volume ID, account/Region and instance; collect `DescribeVolumes` encryption
state and KMS association for every root/data volume, plus corresponding snapshot
metadata. The EC2 API exposes volume encryption information in
[DescribeVolumes](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeVolumes.html).
Record key identity, usable state, access-policy/retention evidence and isolated
restore results. Include container storage, `/var/lib` data, secret-source files,
logs and disk-backed spill; inventory instance-store, network/object storage and
exported archives as separate boundaries. EBS evidence does not cover S3 or an
arbitrary off-host backup merely because the VM uses an encrypted root disk.

## Datopsis image inventory from read-only repository documentation

The following are **documented capabilities/contracts**, not observed deployed
state or completed encryption evidence. Repository files were read through
`gh api` at the full commits listed below. Paths/configuration must be confirmed
against the exact deployed image digest and mounts. Optional profiles, tests and
planned capabilities are labeled; no build, container or live database was used.

| Image | Documented protected data / secrets / mounts | At-rest boundary still needing evidence | Pinned documentation |
| --- | --- | --- | --- |
| `postgresql-ubi` | Database pages, WAL, role/authentication verifiers and configuration in the persistent `/var/lib/pgsql` volume (`PGDATA` underneath); logical/physical backups are additional copies. Bootstrap password may be a mounted `POSTGRES_PASSWORD_FILE`; TLS certificate/key/CA are operator supplied. | Map the complete data/WAL/tablespace and backup layout to encrypted storage; separately protect password/key source files. SCRAM verifiers and page checksums are not general data encryption. No native database-at-rest claim is established by the docs. | [docs/STORAGE.md](https://github.com/datopsis/postgresql-ubi/blob/c31b5b8f53873c0e733d5271df45fba4643a4334/docs/STORAGE.md), [docs/CRYPTOGRAPHIC-BOUNDARY.md](https://github.com/datopsis/postgresql-ubi/blob/c31b5b8f53873c0e733d5271df45fba4643a4334/docs/CRYPTOGRAPHIC-BOUNDARY.md), [docs/DEPLOYMENT.md](https://github.com/datopsis/postgresql-ubi/blob/c31b5b8f53873c0e733d5271df45fba4643a4334/docs/DEPLOYMENT.md) |
| `postgresql-lakekeeper-ubi` | PostgreSQL data/WAL and Lakekeeper catalog records in `/var/lib/pgsql`; mounted bootstrap secret and TLS key/certificate files. The extension-enabled database also contains Lakekeeper-encrypted credential blobs. | Encrypt database volumes and dumps; preserve Lakekeeper’s separate application encryption key for recovery. Installing pgcrypto or other extensions does not establish transparent encryption of the database. | [docs/STORAGE.md](https://github.com/datopsis/postgresql-lakekeeper-ubi/blob/1054729c5fa934e2a801a36d81a8b2b264aa8829/docs/STORAGE.md), [docs/CONFIGURATION.md](https://github.com/datopsis/postgresql-lakekeeper-ubi/blob/1054729c5fa934e2a801a36d81a8b2b264aa8829/docs/CONFIGURATION.md) |
| `seaweedfs-ubi` | Master topology metadata, volume object bytes/indexes, and embedded filer namespace metadata use separately provisioned `/data` stores. S3 role has no local writable state in the documented separated-role profile. S3 identities, gRPC mTLS, JWT signing keys and filer credentials are runtime configuration. | Cover all three state stores, replicas and coordinated backup archives; inventory secret-source files separately. No blanket server-side object-encryption claim follows from TLS, volume naming or the documented persistence tests. | [docs/STORAGE.md](https://github.com/datopsis/seaweedfs-ubi/blob/fd9b0001ee86a432faf773d40ab6f528dbfdad67/docs/STORAGE.md), [docs/CONFIGURATION.md](https://github.com/datopsis/seaweedfs-ubi/blob/fd9b0001ee86a432faf773d40ab6f528dbfdad67/docs/CONFIGURATION.md), [docs/BACKUP-RESTORE.md](https://github.com/datopsis/seaweedfs-ubi/blob/fd9b0001ee86a432faf773d40ab6f528dbfdad67/docs/BACKUP-RESTORE.md) |
| `clickhouse-ubi` | Tables and metadata live under effective `<path>` (default `/var/lib/clickhouse`) and additional configured disks/paths; temporary work and durable access-control/configuration backups also matter. Supports mounted `CLICKHOUSE_PASSWORD_FILE` and operator TLS/private-trust material. | Inventory each local/remote disk, query/merge temporary path, users/config fragments and backup destination. The documented storage and TLS contracts do not prove encryption of those disks or exported backups. | [docs/PRODUCTION.md](https://github.com/datopsis/clickhouse-ubi/blob/24e174558d316072e238d31cb17920ffa9398ffa/docs/PRODUCTION.md), [docs/ROOTLESS.md](https://github.com/datopsis/clickhouse-ubi/blob/24e174558d316072e238d31cb17920ffa9398ffa/docs/ROOTLESS.md), [docs/TLS.md](https://github.com/datopsis/clickhouse-ubi/blob/24e174558d316072e238d31cb17920ffa9398ffa/docs/TLS.md) |
| `rauthy-ubi` | Production identity data is in external PostgreSQL; `/data` persists the Hiqlite cache. Read-only `/run/secrets` supplies public/cache TLS keys, database password, application encryption key ring/active ID, raft/API secrets and bootstrap password hash; `/bootstrap` JSON can contain user/client/API-key provisioning data. | Protect both database and cache, bootstrap JSON and secret backing stores, and recover them with the key ring. The required encryption-key files alone do not identify every encrypted field or prove cache/backup encryption. Embedded identity storage is test-only. | [docs/CONFIGURATION.md](https://github.com/datopsis/rauthy-ubi/blob/4d196b87639e410a01ca5dab353826ae13ee445c/docs/CONFIGURATION.md), [README.md](https://github.com/datopsis/rauthy-ubi/blob/4d196b87639e410a01ca5dab353826ae13ee445c/README.md) |
| `lakekeeper-ubi` | Catalog metadata and stored warehouse credentials persist in external PostgreSQL; table data/metadata objects are in S3-compatible storage. Default catalog runtime keeps no local state. Database URL/password, `LAKEKEEPER__PG_ENCRYPTION_KEY` and storage credentials are runtime secrets; Phase-A trust material is separately supplied. | The key encrypts stored warehouse credentials, not the whole catalog, database disk or object store. Guarding key presence is not proof of key strength or migration; changing the environment value does not re-encrypt old records. Inventory external database/object/backup encryption independently. | [README.md](https://github.com/datopsis/lakekeeper-ubi/blob/fe19d7f9a5e603c7f7457f4a3a56e1af8cd8d2e7/README.md), [docs/CONFIGURATION.md](https://github.com/datopsis/lakekeeper-ubi/blob/fe19d7f9a5e603c7f7457f4a3a56e1af8cd8d2e7/docs/CONFIGURATION.md) |
| `trino-ubi` | Writable `/var/lib/trino` and executable-native-library temp `/tmp/trino`; read-only `/etc/trino` includes internal shared secret and TLS keystore/PEM. PASSWORD uses mounted hashes; JWT uses HTTPS JWKS or protected PEM/HMAC key files. Optional OPA configuration adds a decision endpoint. | Treat query/temp data as potentially protected, trace actual spill/config/credential paths and swap/dumps. The image retains only OPA, password-authenticator and TPCH plugins; external connectors, spooling and remote cache are not in the documented image boundary. | [README.md](https://github.com/datopsis/trino-ubi/blob/cbacba64eccbb7b6e1c3cc735ff3089ca270bf18/README.md), [docs/CONFIGURATION.md](https://github.com/datopsis/trino-ubi/blob/cbacba64eccbb7b6e1c3cc735ff3089ca270bf18/docs/CONFIGURATION.md) |
| `sail-ubi` | `/tmp` holds spill/temp and `/var/lib/sail` holds working/HOME/local Parquet data; examples use tmpfs, while operators can choose durable volumes. Static AWS credentials arrive via environment or optional read-only shared-credentials file. Phase A mounts public trust in Sail; the separate nginx proxy owns its TLS private key. | Inventory protected query inputs/results/spill and chosen backing volumes plus credential-source files. External S3 data remains a separate storage boundary. The documented Phase-A transport fixture is not Lakekeeper/SeaweedFS interoperability qualification or at-rest evidence. | [README.md](https://github.com/datopsis/sail-ubi/blob/e96e068f926b8fecb3939e953389685ee4780032/README.md), [docs/ICEBERG.md](https://github.com/datopsis/sail-ubi/blob/e96e068f926b8fecb3939e953389685ee4780032/docs/ICEBERG.md), [docs/TLS.md](https://github.com/datopsis/sail-ubi/blob/e96e068f926b8fecb3939e953389685ee4780032/docs/TLS.md) |
| `nginx-ubi` | Read-only mounted configuration, private keys, certificates and trust stores; static content/upstream configuration depend on the chosen profile. `/tmp` contains PID and temporary/buffering paths; large proxied responses can spill there. Logs go to external streams. | Inventory static-content mounts, secret-source files, buffering/temp and collector storage. The documented default requires bounded tmpfs and does not itself establish encrypted backing storage or encryption for every deployment profile. | [README.md](https://github.com/datopsis/nginx-ubi/blob/daa579b519174c033dd40cf0ad65dcc4bfbd54e1/README.md), [docs/RUNTIME-CONTRACT.md](https://github.com/datopsis/nginx-ubi/blob/daa579b519174c033dd40cf0ad65dcc4bfbd54e1/docs/RUNTIME-CONTRACT.md), [docs/CONFIGURATION-OPERATIONS.md](https://github.com/datopsis/nginx-ubi/blob/daa579b519174c033dd40cf0ad65dcc4bfbd54e1/docs/CONFIGURATION-OPERATIONS.md) |
| `datopsis-authz` | Default `main` has only `LICENSE`, so it supplies no image/storage contract. Unmerged PR #12 documents grants/relationship state, SQL bindings and append-only decision/admission audits in external PostgreSQL; protected service/admin/decision/Trino keys, database URL/password file, TLS key and IdP read credential. Gateway/token/socket mounts are role-specific. | No released/main-branch storage behavior is established. Assess database/audit backup encryption and all role-specific secret sources against the chosen future digest. Team catalog tokens belong only to their team Sail mount; they are not gateway-owned keys. | [main tree](https://github.com/datopsis/datopsis-authz/tree/d08a3b6405afc4a076a063c42b56ba2e5c41643b), [PR #12 README](https://github.com/datopsis/datopsis-authz/blob/42276dd6ad2b6518960acf96a52d1e4f204f958a/README.md), [architecture](https://github.com/datopsis/datopsis-authz/blob/42276dd6ad2b6518960acf96a52d1e4f204f958a/docs/ARCHITECTURE.md), [image roles](https://github.com/datopsis/datopsis-authz/blob/42276dd6ad2b6518960acf96a52d1e4f204f958a/docs/IMAGES.md), [Sail mounts](https://github.com/datopsis/datopsis-authz/blob/42276dd6ad2b6518960acf96a52d1e4f204f958a/docs/SAIL.md) |

`datopsis-authz` also has a separate open governance-plan PR; this inventory
uses PR #12's implementation documentation, not an assumption that either PR
is merged. The adapter/catalog image from that branch is distinct from the
separate `lakekeeper-ubi` repository. Trino integration credentials and optional
connectors in that branch likewise do not change the standalone `trino-ubi`
image’s documented minimal plugin set. No repository documentation proves the
actual deployed mount/data inventory without deployment evidence.

### Repository snapshots read through gh

These commits pin the source documents, not deployment or release approval.

| Repository | Full main commit read |
| --- | --- |
| postgresql-ubi | `c31b5b8f53873c0e733d5271df45fba4643a4334` |
| postgresql-lakekeeper-ubi | `1054729c5fa934e2a801a36d81a8b2b264aa8829` |
| seaweedfs-ubi | `fd9b0001ee86a432faf773d40ab6f528dbfdad67` |
| clickhouse-ubi | `24e174558d316072e238d31cb17920ffa9398ffa` |
| rauthy-ubi | `4d196b87639e410a01ca5dab353826ae13ee445c` |
| lakekeeper-ubi | `fe19d7f9a5e603c7f7457f4a3a56e1af8cd8d2e7` |
| trino-ubi | `cbacba64eccbb7b6e1c3cc735ff3089ca270bf18` |
| sail-ubi | `e96e068f926b8fecb3939e953389685ee4780032` |
| nginx-ubi | `daa579b519174c033dd40cf0ad65dcc4bfbd54e1` |
| datopsis-authz | `d08a3b6405afc4a076a063c42b56ba2e5c41643b` |

Additional `datopsis-authz` implementation documentation: unmerged PR #12 at
`42276dd6ad2b6518960acf96a52d1e4f204f958a`.

## Three proposed evidence workflows

All workflows below are **PROPOSALS**, not accepted designs or implemented
checks. Decision 10 stays deferred. Reuse existing hosted platform/image jobs
before adding anything; this document adds no gate or dependency. Actual builds,
scanners, runtime/architecture qualification and storage exercises belong in
existing GitHub Actions jobs or an owner-operated platform qualification workflow,
not a Cloudroom sandbox. No live platform was inspected or changed here.

### Proposal A: platform storage evidence attached to each deployment

The deployment/platform owner produces one versioned inventory linking service,
image index and architecture digests, environment, node/pool, writable paths,
secret sources, volumes and backups to encryption mechanisms and key references.
A platform-specific read-only collector captures settings, migration completion,
volume/key associations and policy/health metadata. Preserve UTC timestamps,
configuration hashes, collector version, evidence scope and explicit missing
entries; compare actual mounts with declared mounts. Do not collect plaintext
secrets or raw environment/inspection dumps.

For AWS hosts, bind mounts/named volumes must resolve to the evidenced encrypted
storage, not just to a named volume. For clusters, evaluate API secrets and PVCs
separately. For Podman, include its driver store, original secret files and
Compose environment files. Exported backups need a destination/key record.

Consequence: this is the quickest way to make every storage handoff reviewable
and expose omissions. It shows effective configuration and coverage, but alone
does not qualify restore behavior or every application-level encryption path.
Missing actual evidence remains a gap, not a default pass.

### Proposal B: isolated synthetic encryption and recovery rehearsal

In a dedicated hosted qualification environment for each platform, use generated
nonsecret markers and the selected exact image digests. Exercise protected
secrets, persistent data, spill, backups and restore through the declared path.
For API secrets, check the raw stored representation of a synthetic object and
migration of a preexisting synthetic object; a successful authorized API read
alone proves decryption, not encrypted persistence. For managed disks, use
provider metadata and volume identity rather than expecting an attached,
authorized filesystem read to return ciphertext.

Restore synthetic state into isolated replacements and verify its expected
content. Exercise rotation/key-access-denial cases only with dedicated test keys
and disposable environments; mock destructive failure paths, never disable a
production key or delete live resources. For Lakekeeper, prove stored warehouse
credential protection and recovery with the correct application key separately
from PostgreSQL-volume protection. Rauthy needs coordinated database/cache/key-ring
recovery; do not assume its presence guard proves successful restore.

Consequence: stronger behavioral evidence, but more platform setup and recurring
cost. Use existing CI artifacts and avoid repeating unchanged expensive tests.
Qualification remains bounded to the tested versions, architecture and platform.

### Proposal C: combine reusable platform evidence with image delta inventories

Qualify each platform/storage/key profile using A plus B once, then attach its
versioned evidence identifier to image deployments. Each image owner maintains
a small data/secret/mount inventory: new paths, secret sources, database fields,
connectors, object stores or backup routes trigger targeted reassessment. At
rollout the deployment owner compares the real mount/device/key bindings with
the qualified profile and records the running image digest and date. Kernel,
platform, storage-driver, key-provider or relevant configuration changes also
invalidate the affected evidence; an arbitrary image signature does not carry
platform evidence forward.

Keep the decision-9 node-audit bundle and decision-1 collector evidence alongside,
with their own scope and results. Use the decision-8 discovery/build/release/rollout
chain to bind the installation record. None substitutes for at-rest proof or FIPS
module validation. Unknown/unsupported storage paths remain open until assessed.

Consequence: fewer duplicate platform rehearsals across ten images while retaining
image-specific accountability. It requires reliable inventory comparison and
explicit evidence freshness; sharing a provider name is not sufficient reuse.

**Recommendation — proposal only:** start with A to establish the actual deployed
inventory and gaps, then use C as the organizing model with B's targeted isolated
rehearsals for each platform profile. This makes ownership and evidence reusable
without claiming that encrypted API secrets protect data volumes or that encrypted
volumes prove application field encryption. Keep FIPS evidence in a separate
module/version/environment record. The owner still needs to select mechanisms,
confirm deployment versions and accept a workflow; this recommendation does not
resolve decision 10.

## Inputs still needed before an at-rest decision

- Actual supported platform/version and node/storage inventory, including the
  current Podman/Compose host storage layout; the RHEL matrix assigns scope but
  contains no completed encryption evidence.
- Per-service data classification and retention, active mount/configuration
  inventory, secret-driver/source paths and backup destinations. Confirm the
  exact `datopsis-authz` branch/image to be deployed.
- Key-management ownership, supported provider configuration, access controls,
  rotation, retention and recoverability requirements; separately identify the
  validation evidence required by decision 4.
- Existing hosted platform/restore artifacts that can be reused, missing coverage,
  and the named deployment owner responsible for collecting it. No repository
  contract or vendor example is itself deployed evidence.

## Validation and limits

Only this research document and the owner decision worksheet change. No source
pins, standard/profile values, applicability drafts, control decisions, review
metadata, checkers, tests, CI jobs, GitHub settings or live service data change.
Vendor documentation was read as linked above; repository documentation was read
at pinned commits using `gh`, without changes to any other repository. The initial
Red Hat `enabling-etcd-encryption` URL returned no usable content/404; the readable
`etcd-encrypt` chapter is the citation used here. Repository and vendor docs may
change after these snapshots; verify the deployed versions before implementation.

No image builds, artifact acquisition/unpacking, scanner runs, container/runtime
checks, architecture validation, key operations, configuration rollout or live
database/cloud changes were performed. Existing hosted amd64/arm64 failures
remain documented in the owner worksheet; no new architecture evidence is claimed.

Local validation: `python3 -m unittest discover -s tests` ran 176 tests:
171 passed and exactly the same five missing-applicability-review tests failed.
All seven tracked YAML files parsed with `yaml.safe_load`; LF, local links and
`git diff --check` passed. No missing review was filled in.
