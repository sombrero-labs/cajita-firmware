# La Cajita: firmware releases

Signed firmware updates for La Cajita boxes. This repository holds release files only.

Each release has two files:

- `manifest.txt`: an Ed25519 signature followed by the release description.
- `cajita-X.Y.Z.bin.z`: the compressed firmware image.

A box downloads `releases/latest/download/manifest.txt` once a day at night and checks the signature against the public keys built into its firmware. It installs only a newer, correctly signed image. Requests carry no identifier of the box or its family.
