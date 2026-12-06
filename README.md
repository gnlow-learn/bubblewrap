# bubblewrap

```sh
# termux
pkg install root-repo
pkg install bubblewrap
```

## fail
```sh
bwrap \
  --ro-bind /usr /usr \
  --symlink usr/bin /bin \
  --symlink usr/lib /lib \
  --symlink usr/lib64 /lib64 \
  --ro-bind /etc/ld.so.cache /etc/ld.so.cache \
  --ro-bind /etc/passwd /etc/passwd \
  --ro-bind /etc/group /etc/group \
  --bind /srv/llm-work /work \
  --tmpfs /tmp \
  --proc /proc \
  --dev /dev \
  --unshare-all --die-with-parent \
  --chdir /work \
  bash
  
# bwrap: Can't read /proc/sys/kernel/overflowuid: Permission denied
```
