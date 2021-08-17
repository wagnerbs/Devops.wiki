# Comandos para servidores e serviços em Solaris 10 e 11

**CRIAÇÃO DA ZONE**

### verificar status da zone
    zoneadm list -cv
    **Clonar a template**
    ./zone.sh clone-s10 zone1 IP/MASK VLANIPv4 VLANIPv6 GW_IPv6 s10-dhcp-bcc6.uar
    zlogin zone1
    
    Parar os Serviços e mover os .safe /home
    /etc/init.d/ipcmdrd.safe stop
    /etc/init.d/cfmcmdrd.safe stop
    /etc/init.d/cfmproxycmdrd.safe stop

    Verificar se os serviços estão rodando
    ps -ef | grep dhcp

### Comandos para criar uma template
    archiveadm create -r -z zone1 /rpool/s10-dhcp.uar
    ou
    archiveadm create -z zone1 s11-dns.uar
    
### Para criação da Zone2
    zfs create rpool/zone2
    dladm create-vnic -l bond0 vnet2 -v VLANIPv4
    dladm create-vnic -l bond0 vnet2001 -v VLANIPv6
    dladm show-vnic
    cp /rpool/zone_files/zone_config /rpool/zone_files/zone2_config
    /usr/gnu/bin/sed -i 's/zone1/zone2/g' /rpool/zone_files/zone2_config
    /usr/gnu/bin/sed -i 's/vnet1/vnet2/g' /rpool/zone_files/zone2_config
    Obs: se for a zone2 nessa hora é necessário ajustar o arquivo manualmente para vnet2 na primeira interface. Correspondente ao IPV4.
    /usr/gnu/bin/sed -i 's/vnet2/vnet2001/g' /rpool/zone_files/zone2_config
    /usr/gnu/bin/sed -i 's/solaris/solaris10/g' /rpool/zone_files/zone2_config

### Solaris11
    /usr/gnu/bin/sed -i 's/solaris/solaris/g' /rpool/zone_files/zone2_config
   
###  Verifique o arquivo gerado
    vi zone_files/zone2_config
       set physical=vnet2
       set physical=vnet2001
    zonecfg -z zone2 -f /rpool/zone_files/zone2_config
    Instalando o Solaris a partir de uma template (CLONE):
       Solaris10
       zoneadm -z zone2 install -a /rpool/s10-dhcp.uar
       zoneadm -z zone2 boot
       Solaris11
         ./zone.sh clone zone2 IPv4 VLANIPv4 VLANIPv6 GWIPv4 s11-dns.uar
      zlogin zone2 
         ifconfig vnet2 plumb up
         ifconfig vnet2001 inet6 plumb up

### outros comandos dladm
     dladm show-vnic vnet2
     dladm modify-vnic vnet2 -v 2

### Configuração de rede da zone Solaris 10 (Ajustar o GW e IP:
    zlogin zone2
       ifconfig vnet2 IPv4/MASK up
       route -p add default GWIPv4
       route -p delete default GW (GW antigo)
       echo "IPv4" > /etc/hostname.vnet2
       echo "addif IPv6/64 up" > /etc/hostname6.vnet2001
       rm /etc/hostname.vnet1
       rm /etc/hostname6.vnet1001
       echo "GW" > /etc/defaultrouter
       echo "hostnamex" > /etc/nodename
       echo "redeIPv4 255.255.255.0" > /etc/netmasks
       echo "domain dominio.com.br" > /etc/resolv.conf
       echo "search dominio.com.br" >> /etc/resolv.conf
       echo "nameserver serverdns" >> /etc/resolv.conf
       echo "nameserver serverdns2" >> /etc/resolv.conf

       reboot
       ou
       zoneadm -z zone1 reboot

       route -p add -inet6 default GWIPv6

### Configuração de rede da zone Solaris 11
     ipadm delete-addr vnet3/v4
     ipadm create-addr -T static -a local=IPv4/Mask vnet1/v4
     route -p add default GWIPv4
     ipadm create-addr -T static -a local=IPv6/64 vnet1001
     route -p add -inet6 default GWIPv6
     hostname nomedohost

       
    



    


