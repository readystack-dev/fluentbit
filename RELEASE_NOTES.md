# Fluent Bit v5.2.0 — ReadyStack release `v5.2.0-CE-ubuntu24.04-r5`

Generated 2026-12-12 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/fluentbit:v5.2.0-CE-ubuntu24.04-r5` (linux/amd64). Index digest `sha256:bd6fc85122acdd3e621b36b9305c93e2b1b8480717b24c21ce98d48e5a06ba49` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:7ff411973db5022500f25effbc749770a9ec1c7f2c7e2b061f847451fc438d1d` [`TARGET_DIGEST.txt`].
- **Upstream:** Fluent Bit v5.2.0 built from source at `v5.2.0` of https://github.com/fluent/fluent-bit — upstream notes: https://github.com/fluent/fluent-bit/releases/tag/v5.2.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `fluentbit`.
- **Build:** `source-rebuild-c`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v5.2.0-CE-ubuntu24.04-r4`.

## What changed in this release

- Upstream version unchanged (v5.2.0); ReadyStack rebuild.
- Fluent Bit v5.2.0 is unchanged from the release this supersedes (v5.2.0-CE-ubuntu24.04-r4); this release rebuilds it. Changes: libc6 moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (CVE-2026-100290, CVE-2026-115819, CVE-2026-121758, CVE-2026-124024, ...). Settings and ports are those of v5.2.0-CE-ubuntu24.04-r4. The image keeps no data and uses no volumes: remove the old container and run this image with the same settings.

## Security status at release (measured 2026-12-12)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `fluentbit` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/fluentbit:v5.2.0-CE-ubuntu24.04-r5` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The monitoring API on port 2020 has no authentication and no TLS: it exposes build information, plugin names, metrics and health. Publish it on 127.0.0.1 or keep it on a private network.
- **Before exposing this service:** If you turn on hot_reload, POST /api/v2/reload on the same unauthenticated port makes Fluent Bit reload its configuration; keep the port private (src/http_server/api/v2/reload.c).
- **Before exposing this service:** The container runs as the non-root user fluentbit and cannot read host files that only root can read (for example /var/lib/docker/containers/*/*-json.log). Grant read access to its group, or run it with --user 0 knowingly.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:7ff411973db5022500f25effbc749770a9ec1c7f2c7e2b061f847451fc438d1d`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 4 of 4 use cases passed (4 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **medium** (upstream): Unauthenticated monitoring API on port 2020 by default [`RSD-fluentbit-b6f1db98fc`]

## Defects fixed

- 3 problems found before release and fixed before it shipped (3 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/fluentbit:v5.2.0-CE-ubuntu24.04-r5
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

