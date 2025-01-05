This is the main window of Ligolo-mp. It gives both at-a-glance understanding of the current state of things and ways to manage all of the moving parts like sessions, routes and redirectors:

![Dashboard Page](https://github.com/ttpreport/ligolo-mp/blob/v2.0.0-wip/doc/dashboard-1.png)

There are 6 panes, 4 of which are interactive. You can navigate between panes by pressing `Tab`.

## Server

This is a purely informational pane that shows currently connected user and the server. More importantly, it shows the interface that the server is listening for agent connections on. It may be helpful when generating additional agent binaries.

## Sessions

This is probably the most important pane that lists all the sessions, their metadata and state. The selection highlight is synchronized among sessions, routes and redirectors so you can quickly analyze the connectivity dependencies when required.

This pane's context menu also provides means to start and stop the relay, change sessions' alias, create additional routes and redirectors:

![Session Menu](https://github.com/ttpreport/ligolo-mp/blob/v2.0.0-wip/doc/dashboard-3.png)

## Interfaces

## Routes

## Redirectors

## Log