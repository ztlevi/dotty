# shell/mutagen

Enable Mutagen at login

```sh
mutagen daemon register
```

## `rm` wrapper

`config/misc/mutagen/bin/rm` is on `PATH` ahead of `/bin` (topic `bin` dirs are prepended in
`zinit-post-hook.zsh`). It runs the real `rm` with your exact arguments, then, for every path that
is really gone and lies under the local root of an active mutagen session, runs `rm -rf` on the same
relative path on the remote side over ssh. This avoids mutagen leaving a subtree stuck on the other
side when the directory holds ignored content.

- Only acts when `rm` is called straight from an interactive shell, so build tools and scripts that
  run `rm -rf build` do not wipe the remote copy of paths mutagen does not sync. `MUTAGEN_RM=1`
  skips that check (e.g. `fd ... | xargs rm`), `MUTAGEN_RM=0` disables the wrapper.
- On a host without `mutagen` or without an active session (the remote dev box), it is a plain
  passthrough to the real `rm`.
- Ignored paths are not synced, so `rm -rf node_modules` locally also removes the remote
  `node_modules`.
