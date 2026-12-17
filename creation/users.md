# Guía para nuevos usuarios.


## Servidor

1. Crear usuario, al correr esta línea te pedirá contraseña, coloca una y lo demás en default.

```
sudo adduser <usuario_nuevo>
```

2. Después colócate dentro del usuario para colocar su llave:

```
sudo su <usuario_nuevo>
```

```
cd
mkdir .ssh
cd .ssh
nano authorized_keys
exit
```

Donde copias y pegas la llave.

2. Cada usuario tiene que estar dentro de un grupo (o varios) asignados. Llevar el registro de todos los usuario en el siguiente googlesheets. 

```
sudo usermod -a -G  <grupo> <usuario>
````

#### Comando adicionales de administración de usuarios 

- Para ver todos los grupos y usuarios asignados:
```
getent group
```
- Para ver grupos de usuario
```
cat /etc/group | grep <groupname>
# o
cat /etc/group | grep <username>

```
- Para ver información de todos los usuarios

```
cat /etc/passwd
```


- Para eliminar usuarios
```
sudo deluser <username>
```

- Para quitar usuarios de grupos
```
sudo deluser <username> <groupname>
```

- Para eliminar usuarios 
```
sudo rm -rf <user>
```

- Para crear nuevos grupos 
```
sudo addgroup <grupo>
```

- Para cambiar nombre de grupo
```
sudo groupmod -n <new-name> <current-name>
```


- Para eliminar grupo
```
sudo groupdel <name-group>
```

- Para que sudo cambie contraseña del usuario:
```
sudo passwd <curbina>
```

- Para que el usuario cambie de contraseña, debe de estar dentro de su bastión:
```
passwd
```


## Base de datos

1. Crear usuario:

```
create user <usuario> with password '<contrasenia>';
```

2. Asignar roles:

```
grant <rol> to <usuario>;
```

### Comandos adicionales para administración de base

- Eliminar rol
```
drop role <usuario>; 
```

- Eliminar privilegios
```
revoke all privileges on database sne from atorres
```


- Poner rol
```
set role evillalobos;
```
- Conceder permisos:
```
grant <nombre> to evillalobos;
```

- CUIDADO CON ESTA:
```
#NOOOOO
drop NOOOO database <nombre>;
```

### AWS

