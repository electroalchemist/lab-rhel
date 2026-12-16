# Reto 3: usuarios, grupos, permisos, ACL y sudo

> Laboratorio de administración de Rocky Linux 10 con KVM/libvirt.
> Ruta de preparación para la certificación RHCSA (EX200).

## Objetivo

Administrar usuarios y grupos, controlar el acceso a un directorio compartido
con permisos, setgid y ACL, delegar un comando con `sudo` y definir una política
de caducidad de contraseña.

## Entorno

| Elemento | Valor |
|---|---|
| Máquina | `server1` (192.168.122.202) |
| Sistema | Rocky Linux 10 |
| Usuario administrador | `adminserver1` |
| Usuarios de prueba | `ana` (grupo `devs`), `luis` (grupo `ops`) |
| Directorio de trabajo | `/srv/proyecto` |

## Resumen de resultados

| # | Tarea | Resultado |
|---|---|---|
| 1 | Grupos y usuarios | Correcto |
| 2 | Directorio accesible solo para `devs` | Correcto |
| 3 | Herencia de grupo (setgid) y escritura del grupo | Correcto, con ACL por defecto |
| 4 | Lectura para `luis` mediante ACL | Correcto, con corrección posterior |
| 5 | `sudo` limitado a `systemctl restart sshd` | Correcto |
| 6 | Caducidad de contraseña de `ana` a 30 días | Correcto |

---

## 1. Grupos y usuarios

**Ejecutar en:** `server1`, como `adminserver1`.

```bash
sudo groupadd devs
sudo groupadd ops
sudo useradd -m -G devs ana
sudo useradd -m -G ops luis
sudo passwd ana
sudo passwd luis
```

**Verificación:**

```bash
id ana
id luis
```

```text
uid=1001(ana) gid=1003(ana) groups=1003(ana),1001(devs)
uid=1002(luis) gid=1004(luis) groups=1004(luis),1002(ops)
```

- `-m` crea el directorio personal.
- `-G` asigna grupos **secundarios**. Sin `-G`, el usuario solo pertenecería a su grupo propio.

## 2. Directorio exclusivo del grupo `devs`

**Ejecutar en:** `server1`, como `adminserver1`.

```bash
sudo mkdir /srv/proyecto
sudo chown root:devs /srv/proyecto
sudo chmod 770 /srv/proyecto
ls -ld /srv/proyecto
```

El modo `770` da lectura, escritura y acceso al propietario y al grupo, y ningún
permiso a los demás.

**Prueba:**

```text
[luis@server1 ~]$ cd /srv/proyecto
-bash: cd: /srv/proyecto: Permission denied

[ana@server1 ~]$ cd /srv/proyecto
[ana@server1 proyecto]$
```

## 3. Herencia del grupo con setgid y ACL por defecto

### 3.1 Setgid

```bash
sudo chmod g+s /srv/proyecto
```

Con el bit setgid, los archivos nuevos del directorio pertenecen al grupo `devs`
en vez de al grupo principal de quien los crea.

**Prueba (como `ana`):**

```bash
touch /srv/proyecto/prueba.txt
ls -l /srv/proyecto/prueba.txt
```

```text
-rw-r--r--. 1 ana devs 0 Dec 15 00:45 /srv/proyecto/prueba.txt
```

El grupo es el correcto, pero **el grupo solo puede leer**, no escribir.

### 3.2 Diagnóstico con `umask`

```bash
umask -S
```

```text
u=rwx,g=rx,o=rx
```

El `umask` `022` quita el permiso de escritura al grupo y a otros. Un archivo
nuevo se pide con `666`, y el resultado es `644` (`rw-r--r--`).

### 3.3 Solución: ACL por defecto en el directorio

```bash
sudo setfacl -d -m g:devs:rwx /srv/proyecto
getfacl /srv/proyecto
```

Los archivos creados **después** de aplicar la ACL por defecto heredan sus
permisos, y el `umask` deja de aplicarse. El valor de `umask` de la sesión no
cambia, y es normal.

```bash
touch /srv/proyecto/prueba2.txt
ls -l /srv/proyecto/prueba2.txt
```

El símbolo `+` al final de los permisos indica que el archivo tiene una ACL.

> **Nota:** `prueba.txt` se creó antes de la ACL por defecto, así que no la
> heredó. Se corrige a mano con `chmod g+w /srv/proyecto/prueba.txt`.

## 4. Lectura para `luis` sin añadirlo a `devs`

```bash
sudo setfacl -m u:luis:rx /srv/proyecto
getfacl /srv/proyecto
```

```text
# file: srv/proyecto/
# owner: root
# group: devs
# flags: -s-
user::rwx
user:luis:r-x
group::rwx
mask::rwx
other::---
default:user::rwx
default:group::rwx
default:group:devs:rwx
default:mask::rwx
default:other::---
```

**Prueba (como `luis`):**

```text
[luis@server1 ~]$ cd /srv/proyecto
[luis@server1 proyecto]$
[luis@server1 ~]$ touch /srv/proyecto/x.txt
touch: cannot touch '/srv/proyecto/x.txt': Permission denied
```

`luis` entra y lee, pero no puede escribir.

### 4.1 Corrección: archivos nuevos y existentes

La ACL anterior no tenía entrada por defecto para `luis`, así que los archivos
nuevos creados por `ana` **no** eran legibles para él.

```bash
sudo setfacl -d -m u:luis:rx /srv/proyecto
sudo setfacl -R -m u:luis:rX /srv/proyecto
```

- `-d` hereda el permiso a los archivos futuros.
- `-R` lo aplica a lo que ya existe.
- `X` mayúscula da ejecución solo a directorios (y a archivos que ya sean ejecutables).

**Verificación:**

```bash
# Como ana
touch /srv/proyecto/prueba3.txt

# Como luis
cat /srv/proyecto/prueba3.txt
```

## 5. `sudo` limitado para el grupo `ops`

**Ejecutar en:** `server1`, como `adminserver1`.

```bash
command -v systemctl
sudo visudo -f /etc/sudoers.d/ops-sshd
```

Contenido del archivo:

```text
%ops ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart sshd
```

- `%ops` indica un grupo.
- `visudo -f` valida la sintaxis antes de guardar. Un error en `sudoers` puede dejarte sin `sudo`.
- El comando debe escribirse con su ruta completa.

**Pruebas (como `luis`):**

```text
[luis@server1 ~]$ sudo systemctl restart sshd
(no pide contraseña y se ejecuta)

[luis@server1 ~]$ sudo dnf upgrade
[sudo] password for luis:
```

`dnf upgrade` no está cubierto por la regla, así que `sudo` pide contraseña y,
al no estar autorizado, rechaza el comando.

**Comprobación (como `adminserver1`):**

```bash
sudo -l -U luis
ls -l /etc/sudoers.d/ops-sshd
systemctl status sshd
```

> **Limitación:** `sudoers` compara el comando con sus argumentos exactos.
> `sudo systemctl restart sshd.service` no estaría permitido con esta regla.

## 6. Caducidad de contraseña

```bash
sudo chage -M 30 ana
sudo chage -l ana
```

```text
Last password change                                    : Dec 15, 2026
Password expires                                        : Jan 14, 2027
Password inactive                                       : never
Account expires                                         : never
Minimum number of days between password change          : 0
Maximum number of days between password change          : 30
Number of days of warning before password expires       : 7
```

`-M` fija el máximo de días de vigencia. `-W` cambia el aviso previo y `-m` el
mínimo entre cambios.

---

## Problemas y lecciones

| Problema | Causa | Solución |
|---|---|---|
| El grupo no podía escribir en archivos nuevos | `umask 022` quita la escritura al grupo | ACL por defecto: `setfacl -d -m g:devs:rwx` |
| El `umask` no cambió tras aplicar la ACL | La ACL por defecto es por directorio y salta el `umask` | Es el comportamiento esperado |
| `prueba.txt` no heredó la ACL | Se creó antes de aplicarla | `chmod g+w` o recrear el archivo |
| `luis` no leía archivos nuevos de `ana` | La ACL por defecto no lo incluía | `setfacl -d -m u:luis:rx` |
| `sudo systemctl restart sshd.service` no pasaría | `sudoers` compara argumentos exactos | Añadir cada variante necesaria |

## Conceptos aprendidos

| Mecanismo | Alcance | Cuándo usarlo |
|---|---|---|
| `umask` | Toda la sesión del usuario | Cambiar los permisos por defecto de todo lo que crea |
| setgid en directorio | Un directorio | Que los archivos nuevos hereden el grupo |
| ACL por defecto (`setfacl -d`) | Un directorio | Compartir una carpeta entre un grupo con permisos concretos |
| `sudoers.d` | Un grupo o usuario | Delegar comandos concretos sin dar acceso total |
| `chage` | Una cuenta | Política de caducidad de contraseña |

## Comandos de repaso

```bash
id USUARIO
ls -ld RUTA
getfacl RUTA
setfacl -m u:USUARIO:rx RUTA
setfacl -d -m g:GRUPO:rwx RUTA
sudo -l -U USUARIO
sudo chage -l USUARIO
```
