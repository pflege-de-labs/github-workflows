# Rekor v2 migration

This page describes why keyless signing fails on and off, what the workflows do about it today,
and how to move signing to Rekor v2. It records the state on 2026-12-11.

## Problem

Rekor is the Sigstore transparency log. `cosign sign` and `cosign sign-blob` write one entry to it
for every signature. The public Rekor v1 log at `https://rekor.sigstore.dev` returns HTTP 500 on
and off:

```
Post "https://rekor.sigstore.dev/api/v1/log/entries": giving up after 2 attempt(s): status 500: {"code":500,"message":"unexpected result from transparency log"}
```

cosign tries two times and then stops. The sign step fails, and the job fails with it, but the
image or the artifact was built correctly.

## Current fix: retry the sign step

The four sign steps call cosign through a small `retry` shell function:

* `image-build.yml`: Sign the image
* `image-release.yml`: Sign the image
* `go-binaries.yml`: Sign the checksums
* `helm-release.yml`: Sign the charts

The function runs the command up to four times. It waits 30, 60 and 90 seconds between attempts,
so a job waits for at most three minutes. Each failed attempt writes a warning to the job log.

A retry is safe. If an attempt fails after Rekor stored the entry, the next attempt adds a second
entry for the same digest. Both entries are valid, and `cosign verify` accepts either one.

If Rekor v1 is down for longer than three minutes, the retry does not help.

## Rekor v2 state

Rekor v2 is a new log with a new API. Its first public instance (shard) is
`https://log2025-1.rekor.sigstore.dev`.

| Item | State |
|---|---|
| cosign in the workflows | v3.1.x from `sigstore/cosign-installer` v4.1.4. It writes the new bundle format, which Rekor v2 needs. |
| Sigstore trusted root (TUF) | Lists `log2025-1.rekor.sigstore.dev`, valid from 2025-09-23. `cosign verify` can check its entries. |
| Sigstore default signing config (`signing_config.v0.2.json`) | Lists only Rekor v1. For this reason, cosign writes to v1 unless the workflow gives it a different signing config. |

To read the current state, run `cosign initialize`. Then read the files in
`~/.sigstore/root/tuf-repo-cdn.sigstore.dev/targets/`:

```sh
jq '.tlogs[].baseUrl' ~/.sigstore/root/tuf-repo-cdn.sigstore.dev/targets/trusted_root.json
jq '.rekorTlogUrls' ~/.sigstore/root/tuf-repo-cdn.sigstore.dev/targets/signing_config.v0.2.json
```

## Migration steps

1. In each of the four workflows, add this step after `sigstore/cosign-installer`:

   ```yaml
         # shortcut: pins one Rekor v2 shard; drop once Sigstore's default signing config lists v2.
         - name: Use Rekor v2 for the transparency log
           run: |
             cosign signing-config create --with-default-services --no-default-rekor \
               --rekor="url=https://log2025-1.rekor.sigstore.dev,api-version=2,start-time=2025-09-23T00:00:00Z,operator=sigstore.dev" \
               --out "$RUNNER_TEMP/signing-config.json"
             echo "SIGNING_CONFIG=$RUNNER_TEMP/signing-config.json" >> "$GITHUB_ENV"
   ```

   The step keeps the default Fulcio and the default timestamp authority. It replaces only Rekor.
   If the step has an `if:` condition, give the new step the same condition.

2. Add `--signing-config "$SIGNING_CONFIG"` to each `cosign sign` and `cosign sign-blob` command.
   Keep the `retry` function.

3. Push the change to a branch. In a caller repository, point one workflow at the commit SHA of
   that branch, and run it. Make sure that the job passes, including the sign step and the step after it.

4. Make sure that the verifiers in the next section accept the new signatures. Then release the
   change and record it in `CHANGELOG.md`.

To go back to Rekor v1, remove the step and the `--signing-config` flag.

## Tradeoffs and pitfalls

* Shard rotation. The URL names one shard. Sigstore freezes a shard and starts a new one from time
  to time. After the freeze, every sign step fails, not only some. When Sigstore adds Rekor v2 to
  its default signing config, remove the override, because the default then follows the new
  shards.
* Timestamp authority. Rekor v2 does not give a signed time for an entry. cosign gets the time from
  the timestamp authority (`timestamp.sigstore.dev`) instead. The signing step then depends on that
  service as well as on Rekor.
* Verifiers. Everybody who verifies these signatures needs a tool that reads the new bundle format
  and Rekor v2 entries. This includes users who follow the `cosign verify` commands in the caller
  READMEs, and admission controllers such as Kyverno or the Sigstore policy-controller. This was
  not tested. Check the tool versions before the migration.
* No search. Rekor v2 has no search index. You cannot find an entry by digest or by identity with
  `rekor-cli search`. The signature is still in the bundle in the registry or next to the artifact.
* Scope. The workflows are shared. One release moves the signing of every caller repository at the
  same time.
* Not tested. Keyless signing to Rekor v2 with cosign v3.1.x in GitHub Actions was not tested. No
  test entry was written to the public log, because such an entry is permanent.
