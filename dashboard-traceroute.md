You can run a traceroute-like routine from within Ligolo-MP. Given the IP address, it will tell you how the traffic will be routed: through Ligolo-MP (and relevant session in such case) or externally, outside of Ligolo-MP.

> [!NOTE]
> If you have more complicated network setup, including multiple routing tables, multi-hop routes and so on - it will still be correctly traced as the trace is calculated based on system's netlink data, not only internal Ligolo-MP data

## Tracing route

While on dashboard page, press `Ctrl+T` and type IP address you want to trace:

![Traceroute menu](https://github.com/ttpreport/ligolo-mp/blob/main/doc/dashboard-6.png)

The result for IP address routed through Ligolo-MP will look like this:

![Internal trace](https://github.com/ttpreport/ligolo-mp/blob/main/doc/dashboard-7.png)

And for the route that doesn't go through Ligolo-MP it will look like this:

![External trace](https://github.com/ttpreport/ligolo-mp/blob/main/doc/dashboard-8.png)
