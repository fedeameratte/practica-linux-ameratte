README – Trabajo Práctico Final

Arquitectura y Sistemas Operativos
Alumno: Federico Ameratte

Este documento describe paso a paso todas las tareas realizadas en el Trabajo Práctico Final, siguiendo los requisitos establecidos. Incluye los comandos ejecutados, la estructura del proyecto y la verificación correspondiente.

0. Descubrimiento de la IP de la VM

Obtención de la IP:

echo "========== IP DE LA VM - AMERATTE ==========" >> informacion/ip_vm.txt
ip addr show | grep "inet " | grep -v "127.0.0.1" >> informacion/ip_vm.txt
echo "" >> informacion/ip_vm.txt


Verificación:

ping -c 4 8.8.8.8

1. Configuración Inicial y Repositorio

Se creó la estructura inicial:

proyecto/
├── informacion/
├── permisos/
├── lvm/
├── archivos/
└── contenedores/

2. Fastfetch Colaborativo

En caso de contar con fastfetch instalado:

fastfetch > /vagrant/informacion/temp_fastfetch_A.txt
fastfetch > /vagrant/informacion/temp_fastfetch_B.txt
fastfetch > /vagrant/informacion/temp_fastfetch_C.txt


En caso de no contar con fastfetch:

echo "fastfetch no disponible, usando fallback" > /vagrant/informacion/temp_fastfetch_A.txt
uname -a >> /vagrant/informacion/temp_fastfetch_A.txt


Unión de archivos:

echo "========== FASTFETCH DE FEDERICO A ==========" > /vagrant/informacion/system_info.txt
cat /vagrant/informacion/temp_fastfetch_A.txt >> /vagrant/informacion/system_info.txt

echo "========== FASTFETCH DE FEDERICO B ==========" >> /vagrant/informacion/system_info.txt
cat /vagrant/informacion/temp_fastfetch_B.txt >> /vagrant/informacion/system_info.txt

echo "========== FASTFETCH DE FEDERICO C ==========" >> /vagrant/informacion/system_info.txt
cat /vagrant/informacion/temp_fastfetch_C.txt >> /vagrant/informacion/system_info.txt

3. Gestión de Permisos

Directorio personal:

mkdir -p /home/vagrant/ameratte_espacio/


Archivo privado:

echo "archivo privado" > /home/vagrant/ameratte_espacio/privado.txt
chmod 600 /home/vagrant/ameratte_espacio/privado.txt


Archivo público:

echo "archivo publico" > /home/vagrant/ameratte_espacio/publico.txt
chmod 644 /home/vagrant/ameratte_espacio/publico.txt


Creación de usuarios locales:

sudo useradd -m estudiante1
sudo useradd -m estudiante2
sudo useradd -m estudiante3
cat /etc/passwd | grep estudiante


Creación de grupo colaborativo:

sudo groupadd equipotrabajo
sudo usermod -a -G equipotrabajo estudiante1
sudo usermod -a -G equipotrabajo estudiante2
sudo usermod -a -G equipotrabajo estudiante3
sudo usermod -a -G equipotrabajo vagrant


Directorio colaborativo:

sudo mkdir /tmp/colaborativo
sudo chgrp equipotrabajo /tmp/colaborativo
sudo chmod 770 /tmp/colaborativo


Archivo de información personal:

echo "========== INFORMACION DE USUARIOS Y GRUPOS - AMERATTE ==========" > permisos/usuarios_ameratte.txt
echo "Usuario actual:" >> permisos/usuarios_ameratte.txt
whoami >> permisos/usuarios_ameratte.txt
echo "Grupos del usuario:" >> permisos/usuarios_ameratte.txt
groups >> permisos/usuarios_ameratte.txt
echo "ID del usuario:" >> permisos/usuarios_ameratte.txt
id >> permisos/usuarios_ameratte.txt
echo "Usuarios del sistema:" >> permisos/usuarios_ameratte.txt
cat /etc/passwd | grep estudiante >> permisos/usuarios_ameratte.txt


Verificación:

echo "========== VERIFICACION DE PERMISOS - AMERATTE ==========" > permisos/verificacion_permisos.txt
echo "Archivos en mi directorio personal:" >> permisos/verificacion_permisos.txt
ls -la /home/vagrant/ameratte_espacio/ >> permisos/verificacion_permisos.txt
echo "Archivos en directorio colaborativo:" >> permisos/verificacion_permisos.txt
ls -la /tmp/colaborativo >> permisos/verificacion_permisos.txt
echo "Informacion del grupo equipotrabajo:" >> permisos/verificacion_permisos.txt
getent group equipotrabajo >> permisos/verificacion_permisos.txt

4. LVM – Logical Volume Manager

Creación del LVM:

sudo pvcreate /dev/sdc
sudo vgcreate vg_datos_ameratte /dev/sdc
sudo lvcreate -L 1.5G -n lv_storage_ameratte vg_datos_ameratte


Formateo y montaje:

sudo mkfs.ext4 /dev/vg_datos_ameratte/lv_storage_ameratte
sudo mkdir /mnt/lvm_storage_ameratte
sudo mount /dev/vg_datos_ameratte/lv_storage_ameratte /mnt/lvm_storage_ameratte


Entrada en fstab:

echo "/dev/vg_datos_ameratte/lv_storage_ameratte /mnt/lvm_storage_ameratte ext4 defaults 0 0" | sudo tee -a /etc/fstab


Verificación:

echo "========== VERIFICACION DE LVM - AMERATTE ==========" > lvm/lvm-ameratte.txt
echo "=== ESPACIO EN DISCO SIN LVM MONTADO ===" >> lvm/lvm-ameratte.txt
sudo umount /mnt/lvm_storage_ameratte
df -h >> lvm/lvm-ameratte.txt

echo "=== ESPACIO EN DISCO CON LVM MONTADO ===" >> lvm/lvm-ameratte.txt
sudo mount /dev/vg_datos_ameratte/lv_storage_ameratte /mnt/lvm_storage_ameratte
df -h >> lvm/lvm-ameratte.txt

echo "=== ESCANEO DE LOGICAL VOLUMES ===" >> lvm/lvm-ameratte.txt
sudo lvscan >> lvm/lvm-ameratte.txt

echo "=== ESCANEO DE PHYSICAL VOLUMES ===" >> lvm/lvm-ameratte.txt
sudo pvscan >> lvm/lvm-ameratte.txt

echo "=== ESCANEO DE VOLUME GROUPS ===" >> lvm/lvm-ameratte.txt
sudo vgscan >> lvm/lvm-ameratte.txt

5. Gestión de Archivos y Directorios

Estructura:

cd /mnt/lvm_storage_ameratte
mkdir -p proyectos/activos proyectos/archivados respaldos temporal


Archivos:

for i in {01..10}; do
    echo "Contenido $i" > temporal/documento_$i.txt
done


Copia y movimiento:

cp temporal/documento_0{1..5}.txt proyectos/activos/
mv temporal/documento_0{6..8}.txt proyectos/archivados/
cp temporal/documento_09.txt temporal/documento_10.txt respaldos/
rm temporal/documento_09.txt temporal/documento_10.txt


Verificación:

echo "========== VERIFICACION DE ARCHIVOS - AMERATTE ==========" > archivos/verificacion_archivos.txt
find /mnt/lvm_storage_ameratte -type d >> archivos/verificacion_archivos.txt
find /mnt/lvm_storage_ameratte -type f -exec ls -la {} \; >> archivos/verificacion_archivos.txt

6. Contenedores y Monitoreo con Docker Compose

Reinicio y depuración:

docker-compose down
docker-compose config
docker-compose up -d
docker ps
docker ps -a | grep -i exit
docker-compose logs > logs_completos.txt


Verificación:

echo "========== VERIFICACION CONTENEDORES - AMERATTE ==========" > contenedores/verificacion_contenedores.txt
hostname -I >> contenedores/verificacion_contenedores.txt
docker ps >> contenedores/verificacion_contenedores.txt
docker-compose ps >> contenedores/verificacion_contenedores.txt
docker network ls >> contenedores/verificacion_contenedores.txt
docker volume ls >> contenedores/verificacion_contenedores.txt

7. Bonus – Servidor LAMP

Instalación:

sudo apt update
sudo apt install -y apache2 mysql-server php libapache2-mod-php php-mysql


Configuración MySQL:

sudo mysql_secure_installation
sudo mysql -e "CREATE DATABASE tp_final_db;"
sudo mysql -e "CREATE USER 'alumno'@'localhost' IDENTIFIED BY 'practica123';"
sudo mysql -e "GRANT ALL PRIVILEGES ON tp_final_db.* TO 'alumno'@'localhost';"
sudo mysql -e "FLUSH PRIVILEGES;"


Archivos Web:

index.html
info.php
test_db.php

Permisos:

sudo chown -R www-data:www-data /var/www/html/
sudo chmod -R 755 /var/www/html/


Verificación:

echo "========== VERIFICACION SERVIDOR LAMP - AMERATTE ==========" > lamp/verificacion_lamp.txt
apache2 -v >> lamp/verificacion_lamp.txt
mysql --version >> lamp/verificacion_lamp.txt
php -v >> lamp/verificacion_lamp.txt
sudo systemctl status apache2 --no-pager >> lamp/verificacion_lamp.txt
sudo systemctl status mysql --no-pager >> lamp/verificacion_lamp.txt
sudo netstat -tlnp | grep -E '(apache2|mysqld)' >> lamp/verificacion_lamp.txt
ls -la /var/www/html/ >> lamp/verificacion_lamp.txt

Conclusiones

Este trabajo permitió aplicar conceptos de administración de sistemas Linux, gestión de volúmenes lógicos, permisos, manejo de contenedores y despliegue de servicios. La documentación incluye todos los comandos ejecutados y verificaciones requeridas por el trabajo práctico final.
