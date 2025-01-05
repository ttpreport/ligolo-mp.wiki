Admin interface is accessible by pressing `Ctrl + a` while on dashboard page. Of course, it requires you to have enough privileges to do so.

![Admin Page](https://github.com/ttpreport/ligolo-mp/blob/v2.0.0-wip/doc/admin-1.png)

This page allows you to manage operators and certificates. To go back to the dashboard, press `Ctrl + a` again.

## Operator management

Most of the management is done via context menu, which is accessible by navigating to an operator you want to manage and pressing `Enter`:

![Admin Menu](https://github.com/ttpreport/ligolo-mp/blob/v2.0.0-wip/doc/admin-2.png)

There you can export an operator (to share credentials with your operator), remove it, promote it to an administrator role or demote it to an operator role.

To add new operator, access new operator form by pressing `Ctrl + n`:

![New Operator Form](https://github.com/ttpreport/ligolo-mp/blob/v2.0.0-wip/doc/admin-3.png)

You can specify operator's name (must be unique), the address of the server that operator can reach with their client and wether you want them to have administrative privileges. After creating an operator, you can export it to a file as described above.

## Certificate management

Certificate management is currently only allows to regenerate root certificates. In the future, it might be possible to revoke certificates of individual agents, but since I haven't yet found a good use for this function, I decided to push it back to the backlog for now. Let me know in the issues if this is something that you need.