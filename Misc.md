Once you have finished configuring your connections, you can do some of the following:
 - Enter connection names. This allows you to use the filtering feature to see a subset of your connections.
 - Collapse the settings section. This condenses the UI and shows only the most important connection information at a glance.
 - Create RDP profiles. The Connect button will show a dropdown from which you can create custom profiles for the connection.
 - There is also the option to open the port mapping in a browser. For all other uses, you may copy the mapped address (`localhost:port`).

![image](https://github.com/micahmo/RDPoverSSH/assets/7417301/e1cb8c0d-ab2b-427d-9303-da884aafa3d3)

> Note that the app does not need to stay open in order to maintain the connections.

### Public Port Selection

In the examples above, public port 443 was forwarded to the SSH server machine's port 22. This is a useful practice for a few reasons.
1. Many port scanners hammer port 22. While using 443 as the public SSH port doesn't make your SSH server more secure per se (that's what the public/private keys are for), using a non-standard public port will reduce the amount of unwanted traffic.
2. Using a reverse tunnel to initiate an SSH connection from inside a corporate firewall is often not sufficient. Corporate firewalls may also block traffic on port 22, even outgoing. But, without deep packet inspection, they cannot block a standard HTTP port like 443. Using that as the SSH endpoint raises the chances that it will be able to get out of a corporate firewall.

That said, you may already be hosting other web services on your public port 443, which you may already be forwarding to an nginx reverse proxy, for example. In that case, how can you also use it for SSH? In comes a useful tool called [sslh](https://www.rutschle.net/tech/sslh/README.html). Their log line describes this exact scenario.

> A typical use case is to allow serving several services on port 443 (e.g. to connect to SSH from inside a corporate firewall, which almost never block port 443) while still serving HTTPS on that port.
You can configure it to handle all requests on 443. It will do packet inspection and route HTTP packets to port 443 your web service while routing SSH packets to port 22 of your SSH server.

It sits behind your port 443 and receives all traffic on that port. It then routes based on packet type. For HTTP(S) packets, it can route to your web server (e.g., nginx) and for SSH packets, it can route to your SSH server. Configuring sslh is beyond the scope of this document.

### Hub Model

A tunnel works great when connecting from one machine to another. But what about when you have muliple local machines that you want to connect to a remote machine over a reverse tunnel? Since there is only one local entrypoint, you can use that machine as a sort of hub. Other local machines can connect directly to the port opened by the reverse tunnel on the "hub", just how the hub would connect to "itself" via the same port on its `localhost`.

Similarly, you may have multiple remote machines on their own network that you want to connect to. Rather than having each one establish a reverse tunnel to your local hub, you can use one remote machine as a hub of its own. For each additional remote machine, the remote hub can establish one direct connection and one reverse tunnel (back to the local hub) on the port used by the direct connection.

Combining these principles, we can set up a nice topology that allows any number of local machines to connect to any number of remotes over a reverse tunnel.

> This diagram ignores tunnel ports and only references connection ports; the ports other than 3389 represent auto-generated ones.

``` mermaid
graph LR
    RMA["Remote Machine A (RMA)\n← 3389"]
    RMB["Remote Machine B (RMB)\n← 3389"]
    LMA["Local Machine A (LMA)\n→ LMH:2000 (RMH)\n→ LMH:2001 (RMA)\n→ LMH:2002 (RMB)"]
    LMB["Local Machine B (LMB)\n→ LMH:2000 (RMH)\n→ LMH:2001 (RMA)\n→ LMH:2002 (RMB)"]
    LMH["Local Machine (Hub) (LMH)\n← 2000 → RMH:3389\n← 2001 → RMH:1001 (RMA)\n← 2002 → RMH:1002 (RMB)"]
    RMH["Remote Machine (Hub) (RMH)\n→ 1001 → RMA\n→ 1002 → RMB\n← 3389 (self) → 2000\n← localhost:1001 → 2001\n← localhost:1002 → 2002"]

    LMA --> LMH
    LMB --> LMH
    LMH --> RMH
    RMH --> RMA
    RMH --> RMB
```