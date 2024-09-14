# System offline

## Context
This error is reported by the service 'brain' when it determines that the service 'frontend' isn't available (either during startup or after startup when it stops). 

## Possible causes
The 'frontend' component isn't running on the host (Linux).

## Analysis
1. Login (SSH?) to the Linux system: `ssh <IP-ADDRESS>`
2. Switch to the "application" user (hal9000): `sudo -i -u hal9000`
3. Check if the application containers are running: `podman ps --all --format "table {{.ID}} {{.Names}} {{.Status}}"`

The output should look something like this:
> `CONTAINER ID  NAMES              STATUS`  
> `fd01fd665a47  hal9000-infra      Up About an hour ago`  
> `a23f4ce870b8  hal9000-mosquitto  Up About an hour ago`  
> `929bf3e2a5a6  hal9000-kalliope   Up About an hour ago`  
> `0886ffa9fe3e  hal9000-frontend   Up About an hour ago`  
> `1c1c8e27c9fe  hal9000-brain      Up About an hour ago`  
> `71f202d11b7b  hal9000-console    Created`  

If the podman status doesn't show any/most of these containers (or maybe all but 'hal9000-frontend') then there's an issue with the startup of the systemd user instance (of user 'hal9000'). If none are shown then most likely the 'linger' flag for the user 'hal9000' isn't activated.