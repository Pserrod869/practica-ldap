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


## 3. Validacion de credenciales y cuenta de consulta


Comprobe la autenticacion directa contra LDAP mediante `ldapwhoami` usando el DN `uid=jdoe,ou=Usuarios,dc=pablo,dc=test`, verificando tanto el acceso valido como el error `Invalid credentials (49)` al meter una contraseña incorrecta.


![Comprobacion con ldapwhoami](./img/img10.png)


Cree la cuenta de servicio `cn=ldap-reader,dc=pablo,dc=test` (`files/ldif/ldap-reader.ldif`, sin incluir la contraseña en claro en el repositorio) y la cargue con `ldapadd`. Despues probe con `ldapsearch` que esta cuenta puede consultar tanto el usuario `jdoe` en `ou=Usuarios` como la pertenencia al grupo `webusers` en `ou=Grupos`.


![Carga de ldap-reader y busqueda de usuario](./img/img11.png)  
![Comprobacion de busqueda de grupo con ldap-reader](./img/img12.png)


## 4. Integracion de Apache con LDAP


En la maquina `negocio` cree el directorio `/var/www/html/privado` con un `index.html` de prueba y configure `/etc/apache2/conf-available/ldap-auth.conf` activando los modulos `ldap` y `authnz_ldap` junto con la configuracion `ldap-auth`:
- **AuthLDAPURL:** `ldap://192.168.57.8:389/ou=Usuarios,dc=pablo,dc=test?uid?sub?(objectClass=inetOrgPerson)` para buscar usuarios por su `uid` dentro de `ou=Usuarios`.
- **AuthLDAPBindDN:** `cn=ldap-reader,dc=pablo,dc=test`, cuenta utilizada por Apache para hacer la consulta inicial antes de validar la clave del usuario.
- **Autorizacion por grupo:** `Require ldap-group cn=webusers,ou=Grupos,dc=pablo,dc=test` junto con `AuthLDAPGroupAttribute memberUid` y `AuthLDAPGroupAttributeIsDN off` para restringir el acceso unicamente a los miembros de `webusers`.


Finalmente probe el acceso desde terminal con `curl -i -u jdoe http://192.168.57.7/privado/`, obteniendo `HTTP/1.1 200 OK` y el contenido de la pagina con la clave correcta, y `HTTP/1.1 401 Unauthorized` al introducir una contraseña erronea.


![Acceso web autorizado 200 OK con curl](./img/img13.png)  
![Rechazo de acceso 401 Unauthorized con curl](./img/img14.png)
