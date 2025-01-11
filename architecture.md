## General idea

An operator connects to Ligolo-ng server using the client binary. Next, on a compromised machine, operator runs an **agent** - generated binary implant, which establishes a **session** with the server. This is immediately visible on the dashboard. Then you want to configure **routes** that will be the way operators address the target network or machine. Finally, to enable the pivot, operator starts a **relay** - a network connection between Ligolo-mp server and an agent. Operator can also create **redirectors** to, for example, chain connections through agents in cases where target machine can't directly reach the server.

## Singleplayer setup

You still need both server and client. You run both on the same machine, achieving an effect of singleplayer environment. As already mentioned, all the additional features of Ligolo-mp lead to a more complex setup, which is most likely not worth it for a small engagement and/or single-person team.

## Multiplayer setup

While you can just run everything on your laptop, the focus of this solution is multiplayer. So, it's expected that the engagement is operated via attack infrastructure (i.e. C2 servers, phishing infrastructure, etc) and operators share all the pivots via a specialized attack machine. The way operators tunnel their traffic to this attack machine is out of scope of Ligolo-mp - you can use your wireguard, openvpn or even just sshuttle tunnel, whatever your team sees fit. This type of setup is depicted on the diagram below:

![Architecture Diagram](https://github.com/ttpreport/ligolo-mp/blob/v2.0.0-wip/doc/diagram.png)

In this example, all the operators end up with effectively flat target network: they can address both 192.168.15.0/26 and 10.10.10.0/24 as if they are on the same network as all of them. Furthermore, additional loopback route allows to address machine 192.168.15.100 as if they are on that machine itself (e.g. accessing services that listen on 127.0.0.1).

## Next steps

To get an idea of why you might want all this complexity, please continue to [Quality of Life features overview](https://github.com/ttpreport/ligolo-mp/wiki/quality-of-life). Or jump straight into [server setup](https://github.com/ttpreport/ligolo-mp/wiki/server-quick-install) or [client setup](https://github.com/ttpreport/ligolo-mp/wiki/client-quick-install).