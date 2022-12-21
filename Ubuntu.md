## `ulimit` problems

- https://unix.stackexchange.com/questions/690310/how-can-i-set-ulimit-n-permanently-ubuntu-server-20-04-lts
- https://linuxhint.com/increase-open-file-limit-ubuntu/

---

#### `/etc/security/limits.conf`

```
*  soft  cpu  nofile  1048576
*  hard  cpu  nofile  1048576
```

#### `/etc/pam.d/common-session`

```
session required	pam_limits.so
```

#### `/etc/pam.d/common-session-noninteractive`

```
session required	pam_limits.so
```
