# Proof of Concept environment

***

The intent of this PoC is to prove that, DPI (Deep Packet Inspection) can be deployed as a service in north-bound applications, simply residing in SDN controller's perspective. 

Hence, in-order to prove this concept, I have taken the following environment.

![Daas Topology](https://cloud.githubusercontent.com/assets/7476271/14816540/26026b72-0bcf-11e6-9a89-a56d1ceed6ef.png)

As you can see in above figure, I'm running `VirtualBox` in `Windows 7` host with one phsyical NIC `eth0`. I had deployed `Ubuntu 14` as Guest OS by including 2 NAT interfaces `eth0` & `eth1` respectively. These NAT interfaces would get their public IPs from `DHCP` service, that is packaged along with `VirtualBox`. Inorder to enable DHCP in `VirtualBox`, you have to goto `File -> Preferences -> Network -> Nat Network -> Click + symbol -> Click edit symbol -> Check the Enable DHCP`.

One of the important pre-requisite for this PoC is to make mininet hosts, access internet. This achieved by using the redundant NAT interface `eth1`.

Please perform the following steps, to enable the mininet hosts to talk to internet.

* Start a emulated network `sudo mn`
* Goto the switch's terminal by `s1 xterm`
* Add the `eth1` NAT interface into the switch's bridge `ovs-vsctl add-port s1 eth1`
* Check whether the new port is listed as per your configuration using `ovs-vsctl show`
* Now, hop-on to any of the host's terminal by `h1 xterm`
* Override the IP configuration of the host by `ifconfig h1-eth0 0` & `dhclient h1-eth0`. Viola, now your host can contact outside world.