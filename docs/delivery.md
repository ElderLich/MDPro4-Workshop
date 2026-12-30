# Update delivery

The [stable catalog](../channels/v2/stable/update-manifest.json) offers one direct update from **1.0.9 to 1.1.0** for Windows, Linux, macOS and Android. Use the [player guide](../README.md) for a fresh installation or to move from an older version.

## Which files belong together?

Keep every segment in the order recorded by the catalog. Each platform has its own files. Android also needs the application update for the same version. The updater verifies the downloaded files before installing them.

The [legacy catalog](../update-manifest.json) points players to the full installation guide. It contains no archive downloads. Older clients cannot read the segmented format. If the game uses a custom test channel, close it and remove only the `MDPro4UpdateManifestUrl` override from `Data/config.conf` to return to the default channel.

## Before publishing another update

1. Use a complete target snapshot and the exact installed indexes from each supported version. Keep downloads for installed optional packs separate when the installed updater supports them.
2. Check hashes, object metadata and public HEAD responses for every segment and Android application update. Preserve all active routes until their replacements have been verified.
3. Publish the channel manifest and check the URL that players actually use. Allow caches to refresh. Retire only approved files that no live catalog still references.

Run the update tests from the game checkout.

```powershell
python -B -m unittest discover -s Workbench/Release/Tests -p test_client_update_download.py -v
python -B -m unittest discover -s Workbench/Release/Tests -p test_multi_release_updates.py -v
```

These tests cover ordered downloads, interruptions, cache reuse, installation and rollback. Also test installation and relaunch on each platform.
