# EXAMEN-PRACTICO
## Primer paso:
### Actualizar el sistema 
` sudo dnf update -y`
### Instalación de herramientas básicas 
`sudo dnf install nano wget git net-tools -y`
### Instalar bind y las utilidades instaladas
`sudo dnf install bind bind-utils httpd postfix dovecot openssh-server -y`
`sudo dnf install bind bind-utils -y`
## Segundo paso:
### Para detener el firewall `sudo systemctl disable firewalld`
###
###
