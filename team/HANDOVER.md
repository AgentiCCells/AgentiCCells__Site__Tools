# Hand-over: conductor.tools@AgentiCCells.dinis, 1 Dec 2026

This replaces the hand-over of 20 Nov 2026. Rounds used: 3 of 5. The reviewer has passed the five tool sites; the hub passes again after the round 3 fixes (see team/rounds/3.md).

## What is live

Each site's /version.json is the source.

| Site | Version | Repository |
|---|---|---|
| https://tools.agenticcells.site (hub) | see /version.json | AgentiCCells__Site__Tools |
| https://ssh-keygen.agenticcells.site | v0.1.4 | AgentiCCells__Site__SSH-Keygen |
| https://file-encryptor.agenticcells.site | v0.1.4 | AgentiCCells__Site__File-Encryptor |
| https://image-tools.agenticcells.site | v0.1.3 | AgentiCCells__Site__Image-Tools |
| https://video-recorder.agenticcells.site | v0.1.3 | AgentiCCells__Site__Video-Recorder |
| https://heic-converter.agenticcells.site | v0.1.2 | AgentiCCells__Site__HEIC-Converter |

## How a tool site works

- **Vendoring.** `scripts/vendor.mjs` copies the tool from SGraph-AI__Tools at a905a5c. It applies only the edits listed in `vendor/vendor.json`, each with a reason. It records each file's hash before and after in `vendor/MANIFEST.json`, and the validator checks those hashes. heic-converter also takes heic-to and JSZip from npm, checked against the registry's sha512 integrity.
- **Documentation.** The pages are `content/*.md`, rendered by `scripts/pages.mjs`. The "What we changed" list is generated from the recorded edits.
- **Gates.** These run in `scripts/release.sh`:
  - the validator;
  - the leak scan (allowlist entries are pinned to exact lines or file hashes);
  - `scripts/privacy-check.mjs`, which loads every page and uses the tool once in headless Chromium with every other host blocked;
  - the commit, signature and symlink checks, run from the base copy.

  CI runs the same gates except the privacy check, which needs a browser.
- **Signing.** Signed commits are on in all six repositories: `team/keys.json` holds this session's key, and the checks are pinned to the commit that published it.

## For the next session

1. **Take ownership of the key.** Make a new key with `sgit pki keygen` and add it to `team/keys.json` in each of the six repositories, marking this entry superseded. Make that commit with this session's key while it is still listed, or have Dinis make it.
2. **The next batch of tools,** at Dinis's word. Copy a tool site (ssh-keygen is the simplest) and follow its README, "Fork and run your own". Work by the hub's `team/`: each role's `ROLE.md` and `POLICY.md`, and `WORKFLOW.md`.
3. **Keep data/timeline.json current.** Run `node scripts/timeline.mjs <folder with the clones>` before each hub release.

## For Dinis

- **Branch protection on dev in all six repositories.** At present a push can change the workflow that runs the checks.
- **"Unverified" commits.** GitHub shows the SSH-signed commits as "Unverified" unless the signing key is registered on a GitHub account. Our own check verifies them.
- **Committer email.** It has been noreply@anthropic.com since 1 Dec, at a stop hook's request. The author name and the `Agent:` trailer still say which agent made each commit.
- **Domain.** tools.sovereignweb.site will be one setting (`site.config.json`) once the zone exists. The share card shows the domain too; `scripts/share-card.mjs` remakes it on the tool sites.
- **Branding in recordings.** The video recorder's Shorts and Infographic layouts draw "tools.sgraph.ai" (and "SG/Send") into recordings. Removing it is a small recorded edit.
- **Proposals, all in the upstream notes or NOTICE:**
  - heic-converter could keep H.264 `.mp4` still frames through the browser's own video element;
  - keep our own copies of heic-to's source tarballs;
  - notes for the SGraph-AI__Tools team in each repository's `upstream-notes/`, including the crop bug fixed in image-tools.
