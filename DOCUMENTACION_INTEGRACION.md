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


## 2. Instalacion de OpenLDAP y estructura del directorio (DIT)


En la maquina `ldap` instale `slapd` y `ldap-utils`, configurando el dominio `pablo.test` (`dc=pablo,dc=test`) para `Empresa S.A.`. Comprobe que la base del arbol se habia creado bien con `ldapsearch`.


![Comprobacion de la base del arbol LDAP](./img/img5.png)


Despues cree los ficheros dentro de `files/ldif/` y los fui cargando con `ldapadd`:
- `unidades_organizativas.ldif`: crea las OUs `Usuarios` y `Grupos`.
- `grupos.ldif`: crea el grupo `webusers` (`gidNumber: 2000`) con `jdoe` como miembro.


![Carga de unidades organizativas y grupo webusers](./img/img6.png)


Para el usuario de prueba `jdoe` genere el hash de la contraseña usando `/usr/sbin/slappasswd` y lo pegue en `usuarios.ldif`.


![Generacion del hash con slappasswd](./img/img7.png)


Cargue `usuarios.ldif` en el servidor y lance un `ldapsearch -x -b "dc=pablo,dc=test"` para verificar que aparecen las 5 entradas del directorio (raiz, dos OUs, grupo y usuario).


![Carga de usuarios.ldif y consulta del arbol](./img/img8.png)  
![Detalle del grupo webusers y usuario jdoe en ldapsearch](./img/img9.png)
