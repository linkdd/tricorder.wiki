**tricorder** is distributed as a static command line tool. It is agent-less and connects to remote hosts via SSH (authentication is done via `ssh-agent` on the local host).

It requires an [[Inventory]] and a selection of hosts to perform a task:

| Global flag | Description |
| --- | --- |
| `-i, --inventory <PATH>` | Path to a TOML inventory file or an executable producing a JSON inventory |
| `-H, --host_id <STR>` | Specific host on which to perform the task |
| `-t, --host_tags <STR>` | Comma-separated list of tags to select the hosts |

> **NB:**
>   - If `-H` is provided, `-t` will be ignored.
>   - If `-i` is omitted, we assume an inventory with only `root@localhost:22`
>   - The host needs only one tag from the list to match in order to be selected (boolean OR)

The following subcommands are available:

| Subcommand | Example | Description |
| --- | --- | --- |
| `do` | `tricorder [opts] do -- echo "hello {host.id}"` | Execute command on multiple remote hosts. |
| `info` | `tricorder [opts] info` | Print information about selected hosts. |
| `***` | `tricorder [opts] foo` | Call external subcommand. |

The `do` command is a template with the current host as context. Consider the following inventory:

```toml
[[hosts]]

id = "host-0"
address = "host-0.example.com:22"
user = "root"
tags = []
vars = { msg = "hello" }

[[hosts]]

id = "host-1"
address = "host-1.example.com:22"
user = "root"
tags = []
vars = { msg = "hi" }
```

The following command will produce the following JSON output:

```
$ tricorder -i /path/to/inventory.toml do -- echo "{host.id} says {host.vars.msg}"
```

```json
[
  {
    "host": "host-0",
    "success": true,
    "info": {
      "exit_code": 0,
      "output": "host-0 says hello\n"
    }
  },
  {
    "host": "host-1",
    "success": true,
    "info": {
      "exit_code": 0,
      "output": "host-1 says hi\n"
    }
  }
]
```

External subcommands are called with the following environment variables:

| Variable | Description |
| --- | --- |
| `TRICORDER_INVENTORY` | Value of the `-i, --inventory` flag | 
| `TRICORDER_HOST_ID` | Value of the `-H, --host_id` flag |
| `TRICORDER_HOST_TAGS` | Value of the `-t, --host_tags` flag |

Internally, calling `tricorder [global-options...] SUBCOMMAND [options...]` would be similar to:

```
$ export TRICORDER_INVENTORY="..."
$ export TRICORDER_HOST_ID="..."
$ export TRICORDER_HOST_TAGS="..."
$ tricorder-SUBCOMMAND [options...]
```