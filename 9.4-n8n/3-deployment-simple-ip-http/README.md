
```sh
openssl rand -hex 32


# Don't change it later, or saved credentials can no longer be decrypted
vim .env
---
N8N_ENCRYPTION_KEY=change_me_to_a_long_random_string

----

```

podman compose  up -d