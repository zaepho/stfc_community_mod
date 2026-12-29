# Release an unofficial build

The `release` branch holds the original mod's `dev` plus this fork's additions. Releases come from it alone.
Never send this branch or its version changes to the original project. Uploads carry the build number in the header
`stfc-mod-build`, from `VERSION_FORK`. [Release tags](RELEASING.md) describes the original project's own releases.

1. Merge the changes into `release`.
2. Raise `VERSION_FORK` in `src/mod/version.h` for each release. Restart it at 1 when the original's version changes.
3. Update `docs/UNOFFICIAL_BUILD.md`. It becomes the release's text and the README in the ZIP.
4. Push `release`. When the **Build** run has passed, it packs its own DLL into a **draft** release named
   `vMAJOR.MINOR.REVISION-jhf.FORK`. Only the repository's owner can see a draft.
5. Try the draft's `version.dll` in the game.
6. Read the draft on the releases page and publish it. That creates the tag on the commit the DLL was built from.

Another push before publishing replaces the draft, along with any changes made to its text. A published release is never
touched; pushes make no new draft until `VERSION_FORK` is raised.
