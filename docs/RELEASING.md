# Releasing

A release is a pushed `vX.Y.Z` tag, where `X.Y.Z` is `mod_version` in `gradle.properties` (for example `v1.1.0`). It
ships every Minecraft version in `stonecutter.json` (see [VERSIONS.md](VERSIONS.md)).
`.github/workflows/release.yml` builds that commit for each of them, runs the game tests (Hibiscus Teams' and Hibiscus
Lib's) and then:

1. publishes a GitHub Release, "Hibiscus Teams X.Y.Z", with each Minecraft version's mod jar and the version's section
   of `CHANGELOG.md` as its notes;
2. in its `curseforge` jobs, one per Minecraft version, uploads that version's jar and the same notes to CurseForge.

`build.yml` runs the same build and game tests on every push, so a release shouldn't be the first place a failure
shows up.

## Minecraft versions

Every supported Minecraft version is built from `main` (one `src/` tree, with Stonecutter comments where the versions
differ; see [VERSIONS.md](VERSIONS.md)), so each release ships the same changes on all of them: 1.1.0 for 26.3 has
what 1.1.0 for 26.4 has. Each jar carries its Minecraft version: `hibiscusteams-1.1.0+26.3.jar`,
`hibiscusteams-1.1.0+26.4.jar`.

Releases up to 1.0.1 were tagged per Minecraft version (`v1.0.1+26.3`), from a branch per version.

## Hibiscus Lib

Each Minecraft version is built against Hibiscus Lib's build for it: `hibiscuslib_version` in `gradle.properties` plus
the Minecraft version (`1.5.0+26.4`). The jars require at least the version in `neoforge.mods.toml` (`versionRange` of
the `hibiscuslib` dependency), which can be lower than `hibiscuslib_version` when Teams uses nothing newer: there is no
Lib older than 1.5.0 for 26.4, so the range only matters on 26.3. When Teams starts using something from a newer Lib,
release Lib first, then raise both together. The release workflow downloads Lib from GitHub Packages with the
`HIBISCUS_PACKAGES_TOKEN` organisation secret (a classic token with `read:packages`), falling back to its own token; a
`401` or `403` from `maven.pkg.github.com` means the secret is missing or expired (see Hibiscus Lib's
`docs/DEPENDING.md`).

Release builds must use the published Lib: don't pass `-Phibiscuslib_dir` or keep a local Lib in `mavenLocal` when
building a jar to ship by hand.

## Cutting a release

Do this on `main`, with the vcs version (26.3) active.

1. Pick the version from the rules at the top of `CHANGELOG.md` (the Unreleased section suggests one).
2. In `CHANGELOG.md`:
   - rename `## [Unreleased]` to `## [X.Y.Z] - YYYY-MM-DD` and delete its "Suggested version" line;
   - add a new, empty `## [Unreleased]` above it;
   - at the bottom, point `[Unreleased]` at `https://github.com/hibiscus-software/hibiscus-teams/compare/vX.Y.Z...HEAD`,
     and add `[X.Y.Z]: https://github.com/hibiscus-software/hibiscus-teams/compare/vPREVIOUS...vX.Y.Z`, where
     `vPREVIOUS` is the previous release's tag (`v1.0.1+26.3` for 1.1.0, the first release after 1.0.1).
3. Set `mod_version=X.Y.Z` in `gradle.properties`.
4. Check it all before tagging:

   ```sh
   bash .github/scripts/release-notes.sh X.Y.Z   # the same checks release.yml runs; writes release-notes.md
   ./gradlew build runGameTestServer           # every Minecraft version
   ./gradlew runScreenshotClient               # look over the GUI at every scale, on each version; refresh docs/images if it changed
   ```

   Each `versions/<MC>/build/libs` should then have `hibiscusteams-X.Y.Z+MC.jar`.

5. Commit ("Release X.Y.Z"), then tag and push `main` and the tag:

   ```sh
   git tag -a vX.Y.Z -m "Hibiscus Teams X.Y.Z"
   git push origin main vX.Y.Z
   ```

6. Watch the Release run on the Actions tab. When it's green, the release is on the Releases page with every jar, and
   (once CurseForge has approved them) on CurseForge.

A tag with a pre-release part (`v1.1.0-beta.1`, with `mod_version=1.1.0-beta.1`) is published as a pre-release (and
beta files on CurseForge). Full releases are marked "Latest" on GitHub.

## CurseForge

The upload is `.github/scripts/curseforge_upload.py`, run once per Minecraft version. It sends that version's jar and
the version's changelog section, the display name "Hibiscus Teams X.Y.Z+MC", the game versions (the jar's Minecraft
version, NeoForge, Java 25, Client and Server), Hibiscus Lib as a required dependency, and the file type: release, or
beta / alpha for a pre-release.

It needs:

- the project's numeric id in the `CURSEFORGE_PROJECT_ID` repository **variable** (Settings → Secrets and variables →
  Actions → Variables). Until it's set the `curseforge` jobs are skipped, so releases work before the CurseForge
  project exists;
- Hibiscus Lib's CurseForge project slug in the `CURSEFORGE_REQUIRED` repository **variable**, so the files list it as
  a required dependency (CurseForge refuses the upload if the slug doesn't exist; while the variable is empty, no
  dependency is listed);
- a CurseForge upload API token in the `CURSEFORGE_TOKEN` repository **secret**. Make the token at
  authors.curseforge.com (account settings, API tokens), then run
  `gh secret set CURSEFORGE_TOKEN -R hibiscus-software/hibiscus-teams` and paste it in. Don't commit it or put it
  anywhere else.

To check the metadata without uploading, run the script with `--dry-run` and the token in `CURSEFORGE_TOKEN` (the
arguments are in release.yml and at the top of the script).

## If the release run fails

If only a `curseforge` job failed (a bad token, a wrong slug, CurseForge down, an unknown game version), the GitHub
Release is already out: fix the cause and use **Re-run failed jobs** on the run, which retries only the Minecraft
versions that failed.

If the run failed before **Publish GitHub Release**, the tag is pushed but nothing is published. Fix the problem,
commit, then move the tag:

```sh
git push origin :refs/tags/vX.Y.Z
git tag -f -a vX.Y.Z -m "Hibiscus Teams X.Y.Z"
git push origin vX.Y.Z
```

If it failed after the GitHub Release was made, delete the release (and its tag) on GitHub and push the tag again, or
publish the fix as a new version.
