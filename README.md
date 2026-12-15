# XCON Releases

Signed installers of XCON products, published automatically by CI.

- Releases are tagged `<product>-v<version>`, e.g. `echo-tapi-v0.9.214`.
- Each release contains the Authenticode-signed MSIs (signer: xcon GmbH) and a `SHA256SUMS.txt`.
- Update manifests read by the products live under `channels/<product>/<stable|beta>.json`.

Do not edit the manifests by hand; they are written by the release workflows.
