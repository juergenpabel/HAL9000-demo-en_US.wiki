# No connection to host

## Context
This error is reported by the  microcontroller (with the display) when it can't establish a data connection to the host (Linux). The firmware on the microcontroller waits until after its boot-up process (showing the animations) is completed and than it shows this error message if no serial connection has been established (or lost if it was established during startup).

## Possible causes
Most likely the 'frontend' component isn't running on the host (Linux); or, it is running but can't access the Linux device `/dev/ttyHAL9000`, which represents the data connection via USB to the microcontroller.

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

If the podman status matches the provided output (all "Up"...except for maybe hal9000-console, which is started on-demand) then it's most likely an issue with the `/dev/ttyHAL9000` device. Make sure it exists and the user 'hal9000' has read+write permissions (usually via group 'dialout').

If the podman status doesn't show any/most of these containers (or maybe all but 'hal9000-frontend') then there's an issue with the startup of the systemd user instance (of user 'hal9000'). If none are shown then most likely the 'linger' flag for the user 'hal9000' isn't activated.