# EXAMEN-PRACTICO
## Primer paso:
### Actualizar el sistema 
` sudo dnf update -y`
### Instalación de herramientas básicas 
`sudo dnf install nano wget git net-tools -y`
### Instalar bind y las utilidades instaladas
`sudo dnf install bind bind-utils httpd postfix dovecot openssh-server -y`
`sudo dnf install bind bind-utils -y`
### Habilitar servicio bind
`sudo systemactl enable named `
`sudo systemactl star named `
`sudo systemactl status named `
## Segundo paso:
### Para detener el firewall `sudo systemctl disable firewalld`
## Configuracion DHCP 
`sudo yum -y install dhcp-server`
`cd /etc/dhcp`
`ls`
`cp /urs/share/doc/dhcp-server/dhcpd.conf.example /etc/dhcp/dhcpd.conf`
`ls`
`nano dhcpd.conf`
### Editamos lo que dice: 
**A slightly different configuration for an internal subnet.**
### Verificamos el estado con `journalctl -xeu dhcpd.service`
### Ponemos el siguiente comando `systemctl start dhcpd` y con `systemctl status dhcpd` verificamos el estado de dhcpd 
