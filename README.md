# LiuYun Windows update channel (`LYupdate`)

This public repository is the unauthenticated update channel for **LiuYun (LY) for Windows**.
It holds no source code and no GitHub Releases. The application source is in the private LiuYun repository.

LY reads one file with plain HTTPS. It needs no Git, GitHub login or token:

```
https://raw.githubusercontent.com/luiyun-code/AutoNovel-Update/LYupdate/Releases/LY-Windows/current.json
```

- `Releases/LY-Windows/current.json`: the update index. It gives the generation, the full base version, the latest version and the patch chain.
- `Releases/LY-Windows/patches/v<from>-to-v<to>.zip` + `.sha256.txt`: incremental patches between two fully built and smoke-tested LY bundles (only the changed files under `Core/`).

In LY, use Help > Check for Updates. LY checks the hashes and backs up the files it replaces. It then applies the patch, runs a frozen self-test and restarts. If anything fails, LY rolls back to the old version.

Current generation: **WIN-C**, full base **0.9.0**, installed once from USB (thin `LY.exe` + `Core/` + `License/`). LiuYun 0.8.6 and older (WIN-A, WIN-B) receive no updates.
Linux (instrument PC) patches are not published here.
