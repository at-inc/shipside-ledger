# Shipside production ledger

The Shipside ledger ([`spec/FORMAT.md`](https://github.com/at-inc/shipside/blob/main/spec/FORMAT.md) §9 in [at-inc/shipside](https://github.com/at-inc/shipside)) for the **production** channel of every Aside product under Shipside: `cave`, `daemon`, `agent-manager`, `password-manager` and `browser`.

- `trust/root/<N>.payload.json`, `<N>.json`, `<N>.rekor.json`: root metadata, its signed envelope and its Rekor inclusion proof. Root 1's payload is the trusted root that production clients and enclaves compile in.
- `trust/targets/<N>…`: targets metadata (product role, approved builders).
- `trust/*/sigs/<N>/<key id>.json`: one signature file per signer key.
- `keys/`: the key objects enrolled at the ceremony (`<holder>-<device>.key.json`), and the Rekor public key pinned in root 1.
- `builders/`: builder entries approved in targets metadata.
- `policies/`: product signer policies written into targets metadata (FORMAT §5.4), such as CAVE's rebuild-and-compare rule.
- `ceremonies/<date>.md`: the record of each key ceremony.
- `releases/<product>/production/<sequence>/`: each release's statement, signatures and bundle, tagged `shipside/<product>/production/<sequence>`, once production releases start.

Nothing here is secret: every file is public key material, signed metadata or a transparency-log proof. Signer tools never take trust from this repository: each signer pins root 1 from the ceremony record.

## Checking it yourself

Every envelope here is logged in the public Rekor log (`rekor.sigstore.dev`). To verify a release, check its signers in the log, or watch for releases nobody published, follow [docs/VERIFY.md](https://github.com/at-inc/shipside/blob/main/docs/VERIFY.md) in at-inc/shipside. Get the trusted root from the product's source and compare it with `trust/root/1.payload.json` here before you rely on either.

Please report security issues to **security@asidehq.com**, not in a public issue.
