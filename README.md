# sdpp.net documents

Files added to [documents/](documents/) are signed and timestamped automatically for **sdpp.net** with the
[Simple Domain Provenance Protocol](https://sdpp.net/) (SDPP), using a post-quantum ML-DSA-87 key
published under the selector `pq1`, the same key that signs the samples on sdpp.net.

When you push a new or changed file to `documents/` on `main`, the
[Sign documents](.github/workflows/sign-documents.yml) workflow:

1. **Downloads the `sdpp` command-line tool** (version 0.3.0) from <https://sdpp.net/downloads.html#cli>
   and checks its SHA-256 checksum before running it.
2. **Signs** each new or changed file with the `pq1._sdpp.sdpp.net` key and deletes the temporary key file.
   - **16 formats get the signature embedded directly inside the file** (no separate `.sdpp` file):
     - **Documents:** PDF, DOCX, XLSX, PPTX
     - **Images:** PNG, JPEG/JPG, WebP, GIF
     - **Video & Audio:** MP4, MOV, WebM, MP3
     - **Web & Data:** HTML, JavaScript (`.js`), CSS, JSON
   - **Other file types** (such as `.txt`), or files outside a binding's strict profile (for example, encrypted PDFs or JSON arrays), get a detached `<file>.sdpp` sidecar next to the file.
3. **Adds an RFC 3161 timestamp** to each new signature from DigiCert (`http://timestamp.digicert.com`),
   or from Sectigo (`https://timestamp.sectigo.com`) if DigiCert does not answer. Only a SHA-512 hash of
   the signature and a nonce are sent, never the document or key. Each response is validated against the
   two roots pinned in [tsa-roots.pem](tsa-roots.pem):
   - `DigiCert Trusted Root G4`, SHA-256 `55:2F:7B:DC:F1:A7:AF:9E:6C:E6:72:01:7F:4F:12:AB:F7:72:40:C7:8E:76:1A:C2:03:D1:D9:D2:0A:C8:99:88`
   - `USERTrust RSA Certification Authority`, SHA-256 `E7:93:C9:B0:2F:D8:AA:13:E2:1C:31:22:8A:CC:B0:81:19:64:3B:74:9C:89:89:64:B1:74:6D:46:C3:D4:CB:D2`
4. **Commits the signed, timestamped result** back to `main`.

## Verifying files

Anyone can check a downloaded file at <https://sdpp.net/verify-file.html>: drop any embedded signed file by itself (PDF, DOCX, XLSX, PPTX, PNG, JPEG, WebP, GIF, MP4, MOV, WebM, MP3, HTML, JS, CSS, or JSON), or drop any other file together with its `.sdpp` sidecar. The browser verifier checks the timestamps automatically using its built-in public TSA roots (or you can supply [tsa-roots.pem](tsa-roots.pem) under *Options*). You can also verify with the [`sdpp` command-line tool](https://sdpp.net/cli.html):

```sh
sdpp verify documents/sdpptest.pdf --tsa-ca tsa-roots.pem
sdpp verify "documents/sdpp_This is a word test.docx" --tsa-ca tsa-roots.pem
sdpp verify documents/signing-test.txt --tsa-ca tsa-roots.pem
```

A valid result reads **Verified (DNS + HTTPS)** for `sdpp.net`, selector `pq1`, algorithm ML-DSA-87, with a trusted RFC 3161 timestamp.

These documents were first signed in November 2026 with an Ed25519 key (selector `demo1`). That key has been retired, and the documents were re-signed with ML-DSA under `pq1`.

Setup and security notes: <https://sdpp.net/publishers.html#github-actions>.