# Idenplane Cloud node artifacts

What a new Idenplane Cloud tenant server downloads while it provisions itself:

| Artifact | Where | Built from |
|---|---|---|
| The node agent (`idenplane-agent-linux-amd64`, `-arm64`) | [Releases](https://github.com/idenplane/node/releases), tag `agent-v<version>` | the private control-panel repository, `scripts/release/build-agent.sh` (reproducible: two builds of the same source give the same bytes) |
| The tenant PostgreSQL image (official PostgreSQL + pgBackRest) | `ghcr.io/idenplane/node-postgres` | [`images/postgres/Dockerfile`](images/postgres/Dockerfile), by the `postgres-image` workflow |

Nothing here is secret. Public on purpose: servers download these without
credentials. Integrity does not come from where they are hosted: a server runs
the agent only if its SHA-256 matches the one it was configured with, and the
PostgreSQL image only by the digest listed in a release catalog signed offline.
A changed file is refused.

Each release lists the SHA-256 of every binary (`SHA256SUMS`) and the entry
for the signed agent releases document (`release.json`).

## Verifying the PostgreSQL image

From `17.12-pgbackrest2.60.1-3`, each published digest is signed keylessly with
cosign by the `postgres-image` workflow on `main`. It carries an SPDX SBOM as
a signed attestation, and BuildKit's SBOM and SLSA provenance:

```bash
cosign verify ghcr.io/idenplane/node-postgres@sha256:<digest> \
  --certificate-identity https://github.com/idenplane/node/.github/workflows/postgres-image.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
cosign verify-attestation ghcr.io/idenplane/node-postgres@sha256:<digest> --type spdxjson \
  --certificate-identity https://github.com/idenplane/node/.github/workflows/postgres-image.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## License

[MIT](LICENSE).
