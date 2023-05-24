> Use this mode if you want to connect from Machine A to B, and you have permissions configure port forwarding on Machine B's network.

### Machine B (Connection Target, SSH Server)

Start by configuring your router to forward a public port to port 22 on Machine B. This process will look very different depending on your router and is beyond the scope of this document. The following examples will use port 443 (see [Public Port Selection](https://github.com/micahmo/RDPoverSSH/wiki/Misc#public-port-selection)), but any public port may be used.

Configure both the Connection and Tunnel to point to the local computer. Wait for the tunnel status to become good, as indicated by a green checkmark. (If there is any error with the tunnel, it will be indicated by a red X. Hover to see the error details.)

![image](https://user-images.githubusercontent.com/7417301/240734757-08ca77a8-f495-47de-8c71-e1d65efb3f9b.png)

After configuring Machine B, we will need to obtain two values to use on Machine A.
 - The SSH server private key, which can be obtained by pressing this icon: ![image](https://user-images.githubusercontent.com/7417301/146196089-29bf92b0-f653-4db2-a211-be6c3f1ee833.png)
 - The machine's public IP address. If you don't already know the public IP (or have a domain name), use this icon to copy the public IP to the clipboard: ![image](https://user-images.githubusercontent.com/7417301/146196126-e12faafd-435c-4336-a6ed-f3bd31eac1ec.png)

### Machine A (Connection Source, SSH Client)

On Machine A, configure both the Connection and Tunnel to point to the remote computer.
* In the "Destination Port" field, choose the port that you want to connect to on Machine B. There are a few default ports, but any port may be selected. We will use 3389 for RDP.
* In the "Tunnel IP address or name" field, enter the public IP address or name of Machine B as obtained previously.
* In the "Tunnel Port" field, enter the public port that was previously mapped to Machine B's port 22.
* Finally, click the following icon and enter the SSH server private key from Machine B as obtained previously. ![image](https://user-images.githubusercontent.com/7417301/146196089-29bf92b0-f653-4db2-a211-be6c3f1ee833.png)

![image](https://user-images.githubusercontent.com/7417301/240734643-6e7f7f96-6514-4183-8bce-f02f6a339db3.png)

Now you are ready to connect! Press the Connect button to initiate an RDP session.

If there are any tunnel errors, they will be indicated by a red X. Click the X to obtain further details about the tunnel error. These will be standard SSH errors, so searching for the error text should give a good clue as to the cause.