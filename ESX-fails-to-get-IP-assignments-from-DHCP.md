- Symptoms:
    ESX fails to get an IP address from DHCP
    tcpdump shows checksum errors on DHCP replies

- Cause:
This situation caused by the TCO/UCO (TCP/UDP Checksum Offloading) in Windows / Linux hosts. The checksum is calculated in the physical NIC rather than in the OS. This sometimes causes conflicts as the OS receives a "bad" checksum by the burdened NIC.

- Workaround:
Disabling checksum offloading.

    Linux: 
https://sokratisg.net/2012/04/01/udp-tcp-checksum-errors-from-tcpdump-nic-hardware-offloading/
    Windows: 
http://www.rackspace.com/knowledge_center/article/disabling-tcp-offloading-in-windows-server-2012