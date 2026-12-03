https://github.com/kirodotdev/KiroCrew/blob/main/docs/guides/docker.md

# podman run -it --rm --name kirocrew -p 127.0.0.1:5476:5476 -v kirocrew-home:/home/kirocrew ghcr.io/kirodotdev/kirocrew:stable
# podman volume list

# podman exec -it kirocrew kiro-cli login  >> First time login
✔ Select login method · Use with GitHub
To sign in with GitHub, visit:
  https://app.kiro.dev/account/device?user_code=<USER_CODE>&login_provider=Github
And confirm the code: <USER_CODE>
✓ Signed in with GitHub (use "kiro-cli logout" to logout)

# podman exec kirocrew kirocrew token --ttl 2h     >> Access to gateway
http://localhost:5476?token=<TOKEN>

# podman exec -it kirocrew /bin/bash

kirocrew setup        # interactive wizard: data dir, agent, credentials
kirocrew doctor       # verify everything is wired up
kirocrew gateway      # start the server → http://localhost:5476


