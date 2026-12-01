# sdpp.net documents

Files added to [documents/](documents/) are signed and externally timestamped automatically by
**sdpp.net** with the [Simple Domain Provenance Protocol](https://sdpp.net/) (selector `demo1`).

When you push a new or changed file to `documents/` on `main`, the
[Sign documents](.github/workflows/sign-documents.yml) workflow:

1. **Signs offline** with `demo1._sdpp.sdpp.net` and deletes the temporary key file.
   - **16 formats get the signature embedded directly inside the file** (no separate `.sdpp` file):
     - **Documents:** PDF, DOCX, XLSX, PPTX
     - **Images:** PNG, JPEG/JPG, WebP, GIF
     - **Video & Audio:** MP4, MOV, WebM, MP3
     - **Web & Data:** HTML, JavaScript (`.js`), CSS, JSON
   - **Other file types** (such as `.txt`), or files outside a binding's strict profile (for example, encrypted PDFs or JSON arrays), get a detached `<file>.sdpp` sidecar next to the file.
2. **Attaches an external RFC 3161 timestamp** from `https://timestamp.sectigo.com`, sending only a
   SHA-256 hash of the Ed25519 signature and a nonce (never the document or key), and verifying the
   response against the pinned root CA in [tsa-roots.pem](tsa-roots.pem)
   (`USERTrust RSA Certification Authority`, SHA-256 `E7:93:C9:B0:2F:D8:AA:13:E2:1C:31:22:8A:CC:B0:81:19:64:3B:74:9C:89:89:64:B1:74:6D:46:C3:D4:CB:D2`).
3. **Commits the signed, timestamped result** back to `main`.

## Verifying files

Anyone can check a downloaded file at <https://sdpp.net/verify-file.html> — drop any embedded signed file by itself (PDF, DOCX, XLSX, PPTX, PNG, JPEG, WebP, GIF, MP4, MOV, WebM, MP3, HTML, JS, CSS, or JSON), or drop any other file together with its `.sdpp` sidecar. The browser verifier checks Sectigo timestamps automatically using its built-in public TSA roots (or you can supply [tsa-roots.pem](tsa-roots.pem) under *Options*). You can also verify with the CLI:

```sh
sdpp verify documents/sdpptest.pdf --tsa-ca tsa-roots.pem
sdpp verify "documents/sdpp_This is a word test.docx" --tsa-ca tsa-roots.pem
sdpp verify documents/signing-test.txt --tsa-ca tsa-roots.pem
```

A valid result reads **Verified (DNS + HTTPS)** for `sdpp.net` with a trusted RFC 3161 timestamp.

Setup and security notes: <https://sdpp.net/publishers.html#github-actions>.