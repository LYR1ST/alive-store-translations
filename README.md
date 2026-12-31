# Alive Store translation catalog

The public GitHub repository contains metadata only. It never contains disc images, PSN packages, licenses, patch binaries, or private credentials.

The app retrieves `patches.json` over verified TLS (public CA roots, host verification and no HTTP redirects). The payload is capped at 2 MiB / 4,000 records, checked against schema 1 and stored in two alternating caches with SHA-256 integrity. Malformed, stale, oversized or non-HTTPS entries are rejected; the previous valid revision survives failed sync.

Each update increments `revision` exactly once. Add a row only after checking the translation author's page and original edition. `platform`: homebrew, vita, psp, ps1; `item`: stable catalog slug; `titleId`: author-documented original title identifier; `languages`: existing Alive Store bitmask (RU=1, EN=2, JA=4, FR=8, DE=16, ES=32). `fullText`: complete text localization, not a claim about voice. `baseIdExact`: a verified matching base digital edition ID; otherwise this is reference-only and the UI links to the source. Never mark a disc patch as verified for PSN just because the name matches. 

Only standalone, author-approved differential patch files may be enabled for direct download: fill `download`, `sha256`, and `file` together, and optionally the second part fields. Use an HTTPS author URL and SHA-256 from the exact published bytes. The app does not apply or execute patches. Authors who permit only links to project pages (e.g. ConsolGames) are source-only. The user must verify original edition and source-file hash before applying a patch.

Revision 2 adds Persona 3 Portable (Kotone Team ULUS10512, source evidence https://rgdb.info/base/rus-06235), Silent Hill Origins 0.9, and Silent Hill (SLES01514) 1.1. All three are source-only pending digital edition compatibility checks; no game or patch binaries redistributed.

The current data set is a small curated seed and not a comprehensive search of all translations.
