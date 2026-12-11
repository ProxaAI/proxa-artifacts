# Proxa artifacts

Finished Proxa artifact pages, for Claude to download whole.

Proxa's instruction for building an artifact names a page here by its SHA-256.
Claude clones this repository, checks the sum and publishes the file as it is.
A clone arrives whole; fetching the page in parts through a page reader sometimes does not.

## What may be here

Only pages that Proxa's public link serves, filled with invented sample companies such as Acme.
Anyone can read this repository.
A customer's page, or any page built from a customer's data, must never be added.

## How pages get here

`npm run artifact-pages` in the Proxa frontend repository reads the public link and writes `pages/<sha256>.html`.
Commit and push what it writes.
A changed template gets a new file name, so an old page can stay: nothing points at it.
