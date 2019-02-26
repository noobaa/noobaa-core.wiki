# installing openVPN

* Install fedora 29 on azure
* Run "dnf install -y NetworkManager-openvpn NetworkManager-openvpn-gnome"
* For the link below we need to be logged into Red Hat vpn, do it from your computer and scp it to the fedora
* download the latest version from here: http://hdn.corp.redhat.com/rhel7-csb-stage/repoview/redhat-internal-cert-install.html (the file is rpm)
* scp it to the fedora: scp \<file\> \<username\>@\<ip\>:/tmp
* on the fedora install the rpm downloaded using "dnf install <file>"
* download the latest version from here: http://hdn.corp.redhat.com/rhel7-csb-stage/repoview/redhat-internal-NetworkManager-openvpn-profiles.html (the file is rpm)
* scp it to the fedora: scp \<file\> \<username\>@\<ip\>:/tmp
* on the fedora install the rpm downloaded using "dnf install <file>"
* Download https://password.corp.redhat.com/RH-IT-Root-CA.crt and scp it to the fedora
* Run "mv /tmp/2015-RH-IT-Root-CA.pem /etc/pki/tls/certs/2015-RH-IT-Root-CA.pem"
* On the Fedora "vi /etc/NetworkManager/system-connections/TLV.ovpn" and copy the following:
```
[connection]
id=Tel Aviv (TLV)
uuid=e396fe67-4bb0-426a-850c-e8786fae6cea
type=vpn

[vpn]
ca=/etc/pki/tls/certs/2015-RH-IT-Root-CA.pem
cipher=AES-256-CBC
connection-type=password
password-flags=2
port=443
remote=ovpn-tlv.redhat.com
reneg-seconds=0
verify-x509-name=name:ovpn.redhat.com
tunnel-mtu=1360
service-type=org.freedesktop.NetworkManager.openvpn

[ipv4]
dns-search=
method=auto
never-default=true

[ipv6]
addr-gen-mode=stable-privacy
dns-search=
method=auto
never-default=true
```
* Set the right permissions for all files (cert + OpenVPN configs) by running the following commands:
* * restorecon -RvF /etc/pki/tls/certs/
* * restorecon -RvF /etc/NetworkManager/system-connections/
* * chmod 644 /etc/pki/tls/certs/2015-RH-IT-Root-CA.pem
* * chmod 600 /etc/NetworkManager/system-connections/*
* Reload the configs by running: 
* * nmcli connection reload
* Run: 
```
cat > /etc/openvpn/redhat-phx2.conf <<EOF
# Red Hat OpenVPN - Phoenix TCP
client
dev redhat0
dev-type tun
tls-client
verify-x509-name ovpn.redhat.com name
ca /etc/pki/tls/certs/2015-RH-IT-Root-CA.pem
cipher AES-256-CBC
remote ovpn-phx2.redhat.com
port 443
proto tcp-client
topology subnet
persist-key
persist-tun
tun-mtu 1360
auth-user-pass
auth-nocache
reneg-sec 0
ping 30
ping-exit 120
verb 3
EOF
```
* Now you can connect: "openvpn --config /etc/openvpn/redhat-phx2.conf"

# Links:

* For the link below we need to be logged into redhat vpn
* [Configure Network Manager for the Red Hat VPN on Fedora](https://redhat.service-now.com/help?id=kb_article&sysparm_article=KB0005424)
* [openvpn cli only](https://mojo.redhat.com/message/984789-openvpn-cli-only)