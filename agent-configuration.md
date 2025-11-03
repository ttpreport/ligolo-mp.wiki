## Settings

Agent only supports one flag that is supposed to be used together with `insecure-agents` (see [server configuration](https://github.com/ttpreport/ligolo-mp/wiki/server-configuration)) on the server side:

| Flag | Default value | Description |
| ---- | ------------- | ----------- |
| insecure | `false` | Disable server's certificate verification (insecure!) |
| server | `""` | Overrides the list of servers provided at build time. Expects same format: `ip:port` |

## Examples

To make agent ignore server's certificate:

```sh
$ ./agent -insecure -server 127.0.0.1:11601
```