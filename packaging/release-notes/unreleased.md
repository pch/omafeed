<!-- User-visible changes since the last release, drafted by each pull request. See packaging/RELEASING.md. -->

## New

- **Feeds over 10 MB.** omafeed still refuses feeds larger than 10 MB by default, but **Settings → Largest feed** now raises the limit to as much as 100 MB, for sites that publish every article in full. The command line follows the same setting, `feed_size_limit_mb` in `settings.toml`.
