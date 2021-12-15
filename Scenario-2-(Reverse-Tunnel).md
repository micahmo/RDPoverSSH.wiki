> Use this mode if you want to connect from Machine A to B, but you only have permissions to configure port forwarding on Machine A (for example, if Machine B is behind a corporate firewall).

This mode uses an SSH reverse tunnel, in which Machine B initiates the connection to Machine A, after which connections can travel over a port mapped from Machine A to another port on Machine B.

### Machine A (Connection Source, SSH Server)

Start by configuring your router to forward a public port to port 22 on Machine A. This process will look very different depending on your router and is beyond the scope of this document. The following examples will use port 443 (see [Public Port Selection](https://github.com/micahmo/RDPoverSSH/wiki/Misc#public-port-selection)), but any public port may be used.

On Machine A, configure the Connection to point to the remote computer and the Tunnel to point to the local computer. Again, we will choose 3389 (RDP) as the Destination Port.

> A random, available local port will selected for the reverse tunnel (in this example, 52885). It is not recommended to change this.

> Until we have configured Machine B, it is normal to see a Warning icon. This indicates that the SSH server has been started, but no machine has established a reverse tunnel yet.

![image](https://user-images.githubusercontent.com/7417301/146198095-99aed5ee-d4a7-4061-a450-a3495aa95044.png)

As in scenario 1, we will need two values from Machine A.
 - The SSH server private key, which can be obtained by pressing this icon: ![image](https://user-images.githubusercontent.com/7417301/146196089-29bf92b0-f653-4db2-a211-be6c3f1ee833.png)
 - The machine's public IP address. If you don't already know the public IP (or have a domain name), use this icon to copy the public IP to the clipboard: ![image](https://user-images.githubusercontent.com/7417301/146196126-e12faafd-435c-4336-a6ed-f3bd31eac1ec.png)

### Machine B (Connection Target, SSH Client)

On Machine B, configure the Connection to point to the local computer and the Tunnel to point to the remote computer.
* In the "Destination Port" field, choose the port that you want the remote computer to connect to on the local computer. We will use 3389 (RDP).
* In the "Tunnel IP address or name" field, enter the public IP address of Machine A as obtained previously.
* In the "Tunnel Port" field, enter the public port that was previously mapped to Machine A's port 22.
* In the next field, enter the tunnel local port that was automatically selected on Machine A (in this example, 52885).
* Finally, click the following icon and enter the SSH server private key from Machine A as obtained previously. ![image](https://user-images.githubusercontent.com/7417301/146196089-29bf92b0-f653-4db2-a211-be6c3f1ee833.png)

![image](https://user-images.githubusercontent.com/7417301/146200622-83c29e0f-2ff8-4a31-9f74-3d35e67e6cc4.png)


If the tunnel is established successfully, there should be a green checkmark on Machine B. If so, the tunnel status on Machine A should also have updated from the yellow warning sign to a green checkmark.

![image](https://user-images.githubusercontent.com/7417301/146201134-5055c165-fb09-4b64-9844-8405508c907f.png)

If there are any tunnel errors, they will be indicated by a red X. Click the X to obtain further details about the tunnel error. These will be standard SSH errors, so searching for the error text should give a good clue as to the cause.