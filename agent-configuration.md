## Settings

Agent only supports one flag that is supposed to be used together with `insecure-agents` on the server side:

| Flag | Default value | Description |
| ---- | ------------- | ----------- |
| insecure | `false` | Disable server's certificate verification (insecure!) |

## Examples

To make agent ignore server's certificate:

```sh
$ ./agent -insecure
```