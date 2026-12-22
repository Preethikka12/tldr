# loginctl lock-session

> Lock one or more login sessions.
> More information: https://www.freedesktop.org/software/systemd/man/latest/loginctl.html.

- Lock the current session:

`loginctl lock-session`

- Lock a specific session:

`loginctl lock-session {{session_id}}`

- Lock multiple sessions:

`loginctl lock-session {{session_id_1}} {{session_id_2}}`
