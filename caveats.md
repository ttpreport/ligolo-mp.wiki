## Scanning

Because the agent is running without privileges, it's not possible to forward raw packets. When you perform a NMAP SYN-SCAN, a TCP connect() is performed on the agent.

When using nmap, you should use `--unprivileged` or `-PE` to avoid false positives.

## Privileges required

While both client and agent do not require any special privileges, on the Ligolo-mp server side you need to be able to create/modify tun interfaces - which is probably just root in most cases.

## OS support

An agent is currently has an option to be built for Windows, Linux and MacOS - there's no technical reason for that, just the machines I encounter the most in my work. If you need something else added, please let me know via an issue.

A client is more or less the same story as agent - let me know as well.

The server is currently Linux-only, which can also be expanded, but I personally didn't feel the need - let me know in the issues if you think otherwise. 