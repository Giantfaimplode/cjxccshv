## Exit codes

| Code | Meaning |
|---|---|
| 0 | signature valid, fingerprint matches if given |
| 1 | fingerprint mismatch |
| 2 | no v2/v3 signature block |
| 3 | not a valid APK |

## Notes

Split APKs (`base.apk`, `split_config.*.apk`) are checked individually; only `base.apk` carries the signing block.
