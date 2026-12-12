# Practica: Autenticacion centralizada con LDAP y Apache


En esta practica he desplegado una infraestructura con Vagrant y VirtualBox para centralizar la autenticacion de una ruta web en Apache usando un servidor OpenLDAP.


## 1. Despliegue de la infraestructura con Vagrant


Inicialice el proyecto con `debian/bookworm64` y configure el `Vagrantfile` definiendo tres maquinas en red privada (`192.168.57.0/24`):
- `dns.pablo.test` (`192.168.57.5`)
- `negocio.pablo.test` (`192.168.57.7`), con provisionamiento automatico para instalar `apache2`
- `ldap.pablo.test` (`192.168.57.8`)


![Inicializacion con vagrant init](./img/img1.png)  
![Configuracion del Vagrantfile](./img/img2.png)


Levante las maquinas con `vagrant up` y entre por SSH al servidor LDAP (`vagrant ssh ldap`).


![Arranque de las maquinas](./img/img3.png)  
![Acceso por SSH a la maquina ldap](./img/img4.png)
