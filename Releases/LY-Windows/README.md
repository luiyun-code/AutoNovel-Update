# LY-Windows update files

- `current.json`: the update index read by LiuYun (Help > Check for Updates).
- `patches/v<from>-to-v<to>.zip`: frozen-file delta between two full LY bundles of generation WIN-C (normally only changed `.pyc` files under `Core/`). Each ZIP has a `.sha256.txt` file beside it.

Patches are built and published by the manual workflow `build-ly-windows-patch.yml` of the LiuYun repository (runner desktop), only on the user's request.
A patch of 75 MiB or more, or 25 % or more of the full base, is not published (NEW_FULL_BASE_REQUIRED). A new full USB generation is built instead.
