# How to publish a source package (for Movensys developers)

Use this procedure whenever we deliver a binary that contains GPL or other
copyleft code to a customer (Linux kernel, kernel modules such as the NIC
driver `.ko`, OS images).

## 1. Prepare the folder

Name the folder `<component>-<version>-source`, for example
`lmx-kernel-5.15.44-rt-source`.

```
lmx-kernel-5.15.44-rt-source/
├── README.md        copy templates/ARCHIVE_README.md and fill it in
├── COPYING          license text (copy LICENSES/GPL-2.0.txt, or keep the upstream COPYING)
├── upstream/        original source, unmodified, exactly the version we built from
├── patches/         our patches and a `series` file with the order
├── config/          kernel .config or other build configuration
└── build.sh         the script we used to build
```

Rules:

- The source must match the delivered binary exactly. Do not substitute a
  different version. If a version cannot be reproduced, tell the CTO.
- Keep every upstream license file and copyright header. Do not remove them.
- Do not include binaries (`.ko`, `.deb`, kernel images).
- Check that the folder contains **no** RTX64 SDK code, internal server
  addresses, credentials, or customer names.

## 2. Create the archive

On Linux or WSL (do not use zip on Windows; kernel sources contain
symbolic links and file names that differ only by case):

```bash
tar czf lmx-kernel-5.15.44-rt-source.tar.gz lmx-kernel-5.15.44-rt-source/
sha256sum lmx-kernel-5.15.44-rt-source.tar.gz
```

Keep the SHA-256 value for step 3.

## 3. Publish as a Release

Do **not** commit the archive into the repository. Attach it to a Release.

Web:

1. Releases → Draft a new release
2. Choose a tag → type a new tag, for example `lmx-kernel-5.15.44-rt`
3. Title: for example `LMX kernel 5.15.44 PREEMPT_RT source`
4. Description: copy `templates/RELEASE_NOTES.md` and fill it in
5. Attach the `.tar.gz` file and wait for the upload to finish
6. Publish release

Command line (GitHub CLI):

```bash
gh release create lmx-kernel-5.15.44-rt \
  lmx-kernel-5.15.44-rt-source.tar.gz \
  --repo movensys/oss-source \
  --title "LMX kernel 5.15.44 PREEMPT_RT source" \
  --notes-file release-notes.md
```

## 4. After publishing

- Open the release link in a private browser window and check that the
  download works without logging in.
- Add one row to the table in the top-level `README.md`.
- Record internally: customer, delivery date, product version, release
  link, SHA-256. Customer names stay in the internal record only.

## Naming

- Tag: `<product>-<component>-<version>`, lower case, no customer names.
  Examples: `lmx-kernel-5.15.44-rt`, `wmx3-3.7-nic-driver-linux`
- Never replace the file of a published release. Create a new release
  (for example with a `-r2` suffix) and explain the change in its notes.
