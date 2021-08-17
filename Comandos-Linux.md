# Centos 8

**Para configuração de Rede**

### dnf install net-tools

     ## yum install cockpit

     systemctl enable --now cockpit.socket
     firewall-cmd --add-service=cockpit --permanent
     firewall-cmd --reload
     Acesse: https://(endereço IP ou hostname):9090
     ou
     Acesse pelo comando: nmtui

### Pode ser realizado via arquivo de configuração: /etc/sysconfig/network-scripts/ifcfg-enp0s3
     NAME=eth0
     DEVICE=eth0
     ONBOOT=yes
     BOOTPROTO=none
     NM_CONTROLLED=yes
     TYPE=Ethernet
     PROXY_METHOD=none
     BROWSER_ONLY=no
     IPADDR=192.168.0.10
     PREFIX=24
     GATEWAY=192.168.0.1
     DNS1=8.8.8.8
     DNS2=8.8.4.4
     DEFROUTE=yes
     IPV4_FAILURE_FATAL=no
     IPV6INIT=yes
     IPV6_AUTOCONF=yes
     IPV6_DEFROUTE=yes
     IPV6_FAILURE_FATAL=no
     IPV6_ADDR_GEN_MODE=stable-privacy

**systemctl restart NetworkManager**











