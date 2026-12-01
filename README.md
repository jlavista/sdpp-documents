# sdpp.net documents

Files added to [documents/](documents/) are signed automatically by **sdpp.net** with the
[Simple Domain Provenance Protocol](https://sdpp.net/) (selector `demo1`).

When you push a new or changed file to `documents/` on `main`, the
[Sign documents](.github/workflows/sign-documents.yml) workflow writes a `<file>.sdpp` signature next to it
and commits it. Anyone can then check a copy at <https://sdpp.net/verify-file.html>, or with
`sdpp verify <file>`. A valid result reads **Verified (DNS + HTTPS)** for `sdpp.net`.

Setup and security notes: <https://sdpp.net/publishers.html#github-actions>.