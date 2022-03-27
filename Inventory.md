**tricorder** uses an inventory to configure which hosts it needs to connect to.

The inventory is either a TOML file, or an executable producing a JSON document.

Both needs to respect the following structure:

## Root Document

| Field | Type | Required |
| --- | --- | --- |
| `hosts` | List<[Host](#host)> | :white_check_mark: |

## Host

| Field | Type | Required |
| --- | --- | --- |
| `id` | String | :white_check_mark: |
| `address` | String | :white_check_mark: |
| `user` | String | :x: (defaults to: `"root"`) |
| `tags` | List<String> | :x: (defaults to: `[]` |
| `vars` | Map<String, Any> | :x: (defaults to: `{}` |