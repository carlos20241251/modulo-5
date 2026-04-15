PRACTICA I 
# ===== EN LA VM PRINCIPAL =====
mkdir -p /home/lavoe/Desktop/prueba1
touch /home/lavoe/Desktop/prueba1/archivo{1..100}.txt

# ===== EN EL CLON =====
mkdir -p /home/lavoe/Desktop/prueba2

# ===== DESDE LA PRINCIPAL (sincronización manual) =====
rsync -avz /home/lavoe/Desktop/prueba1/ lavoe@192.168.100.34:/home/lavoe/Desktop/prueba2/

# ===== CREAR SCRIPT EN LA PRINCIPAL =====
echo '#!/bin/bash
rsync -avz /home/lavoe/Desktop/prueba1/ lavoe@192.168.100.34:/home/lavoe/Desktop/prueba2/' > /home/lavoe/sincronizar.sh

chmod +x /home/lavoe/sincronizar.sh

# ===== PROGRAMAR CADA MINUTO =====
(crontab -l 2>/dev/null; echo "* * * * * /home/lavoe/sincronizar.sh") | crontab -

# ===== PRUEBA =====
touch /home/lavoe/Desktop/prueba1/goku{1..7}.txt
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
PRACTICA II
sudo apt install pcs pacemaker corosync crmsh -y  en ambos nodo

sudo nano /etc/corosync/corosync.conf copiar en ambos nodos 
agregar de segundo
secauth:off
y de cuarto 
transport:udp
 
bajando en quorum
agregar two_nodes: 1

and nodelist
ip del nodo ring0_addr: 192.168.100.**  primer nodo
                        name: lavoe
                        nodeid: 1
 ring0_addr 192.168.100.**
                     name: lavoe
                     nodeid:2

ctrl o ctrl x
despues sudo systemctl restart pacemaker.service
             sudo systemctl restart corosync.service
             sudo systemctl status corosync.service
             sudo systemctl status pacemaker.service

despues el comando sudo crm configure 
primitive floationIP ocf:heartbeat:IPaddr2 \
    params ip=192.168.100.100 cidr_netmask=24 nic=ens33 \
    op start timeout=20 \
    op stop timeout=20 \
    op monitor interval=10 timeout=5
commit
exit
segundo comando
property stonith-enabled=false
commit
exit
comando sudo configure property no-qourum-policy=ignore
despues restart  los servicios pacemaker/corosync 
despues ir al cmd y hacer ping a la ip flotante
//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
practica III
EN AMBOS SERVIDORES
sudo apt update 
sudo apt install apache2
sudo systemctl status apache2

en el principal 
echo "<h1>  server 1, MASTER</h1" sudo tee /var/www/html/index.html

EN EL SERVIDOR 2 CLONE
echo "<h1>  server 2, BACKUP</h1" sudo tee /var/www/html/index.html
reinicia apache2 en ambos seguidores 
DESPUES EN AMBOS SERVIDORES  
sudo apt install keepalived -y
sudo systemctl status keepalived


en el server1
sudo nano /etc/keepalived/keepalived.conf

vrrp_instance VI_1 {
    state MASTER
    interface ens33
    virtual_router_id 51
    priority 100
    advert_int 1
 authentication {
        auth_type PASS
        auth_pass 1234
    }
    virtual_ipaddress {
        192.168.100.100 
    }
   
}
EN el server 2 lo mismo 
sudo nano /etc/keepalived/keepalived.conf
salvo que state BACKUP 
y prioty 90
ctrl o ctrl x    sudo systemctl restart keepalived /satus / sudo systemctl restart apache2 en ambas 
sudo systemctl daemon-reload
despues en el browser http:/192.168.100.100 y sudo reboot en el servidor principal
