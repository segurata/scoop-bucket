# segurata Scoop bucket

```powershell
scoop bucket add segurata https://github.com/segurata/scoop-bucket
scoop install segurata
scoop update segurata   # later releases
```

The manifest in `bucket/` is written by the release workflow of
[segurata/segurata](https://github.com/segurata/segurata) for each tagged release; Scoop checks the
archive's SHA-256 against it. To verify a release's signature as well, see
[Verifying a release](https://github.com/segurata/segurata/blob/main/docs/releasing.md#verifying-a-release).
