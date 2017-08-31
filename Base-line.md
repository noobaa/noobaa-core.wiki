# Base line:

* server: noobaa server base on centos 7 
* agents: 4 agents redhat6, redhat7, ubuntu14, win2008

all the machines are a2-v2 on azure

## results:

### ipref:
```
[root@noobaa-7 ~]# iperf -s
------------------------------------------------------------
Server listening on TCP port 5001
TCP window size: 85.3 KByte (default)
------------------------------------------------------------
[  4] local 10.1.5.12 port 5001 connected with 52.183.87.144 port 56170
[ ID] Interval       Transfer     Bandwidth
[  4]  0.0-10.1 sec   597 MBytes   498 Mbits/sec
[  5] local 10.1.5.12 port 5001 connected with 10.1.5.13 port 41368
[  5]  0.0-10.0 sec   598 MBytes   500 Mbits/sec
```