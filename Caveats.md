## Scanning

Because the agent is running without privileges, it's not possible to forward raw packets. When you perform a NMAP SYN-SCAN, a TCP connect() is performed on the agent.

When using nmap, you should use `--unprivileged` or `-PE` to avoid false positives.

## Privileges required

While both client and agent do not require any special privileges, on the Ligolo-mp server side you need to be able to create/modify tun interfaces - which is probably just root in most cases.