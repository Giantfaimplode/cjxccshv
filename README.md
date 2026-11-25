# apk-signature-check

Answers three questions about an APK without touching a device: which signature schemes it carries, who signed it, and whether the certificate matches a known fingerprint.

## Usage

```
apk-signature-check app.apk
apk-signature-check app.apk --expect SHA256:3f:9a:...
apk-signature-check *.apk --json
```

## Output

```
file        app.apk
schemes     v2, v3
cert sha256 3f:9a:21:...:0c
cert dn     CN=Example, O=Example Ltd
v1 present  no
```

## Notes

- Parses the APK zip directly; no `apksigner` and no JDK needed.
- Exit codes: `0` ok, `1` fingerprint mismatch, `2` no v2/v3 signature.
- Split APKs are checked one file at a time; `--json` prints an array.

## License

MIT
