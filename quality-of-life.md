## Automated TUN management

You don't need to worry about lower level networking primitives - the underlying TUN manipulation is taken care of by Ligolo-mp server. So you can focus on the more practical, things like declaratively define routes that will be translated into correct TUN configuration automatically.

## Persistent agent configuration

## Flexible loopback routing

## Proxy support

## At-a-glance visibility and ease of use

Even a simple graphical interface is usually easier to use than fiddling with cli parameters and flags, but what is more important and is the main reason to mess with a GUI - easy way of assessing the current state of affairs: which pivots are up and what networks are available for operators, which are dead and for how long, which routes aren't available anymore because of that and so on. All of it in a single terminal window that you can pin as a dashboard.

![Ligolo-mp Dashboard](https://github.com/ttpreport/ligolo-mp/blob/v2.0.0-wip/doc/dashboard.png)