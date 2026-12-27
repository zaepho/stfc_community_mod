# Release an unofficial build

The `release` branch holds the original mod's `dev` plus this fork's additions. Releases come from it alone.
[Release tags](RELEASING.md) describes the original project's own releases.

1. Merge the changes into `release`.
2. Raise `VERSION_FORK` in `src/mod/version.h` for each release. Restart it at 1 when the original's version changes.
3. Update `docs/UNOFFICIAL_BUILD.md`. It becomes the release's text and the README in the ZIP.
4. Push `release` and wait for its **Build** run to pass.
5. Try that run's `version.dll` in the game.
6. Tag the same commit `vMAJOR.MINOR.REVISION-jhf.FORK` and push the tag:

   ```sh
   git tag v2.0.1-jhf.1 && git push origin v2.0.1-jhf.1
   ```

The **Create Release** workflow packs the DLL of that Build run, without building again, into a **draft** release. Read
the draft on the releases page and publish it there. Nobody else can see it before that.

If the workflow fails because the Build run was not finished, run it again. It never touches a release that exists, so
delete a draft first to make it anew.
