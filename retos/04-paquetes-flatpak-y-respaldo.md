# Reto 4: paquetes con dnf, Flatpak y script de respaldo

> Laboratorio de administración de Rocky Linux 10 con KVM/libvirt.
> Ruta de preparación para la certificación RHCSA (EX200).

## Objetivo

Gestionar software con `dnf` (búsqueda, instalación, historial y repositorios),
probar Flatpak midiendo su impacto en disco, y escribir un script de respaldo
seguro de `/etc/ssh`.

## Entorno

| Elemento | Valor |
|---|---|
| Máquina | `server1` (192.168.122.202) |
| Sistema | Rocky Linux 10 |
| Usuario | `adminserver1` |
| Disco raíz | `/dev/mapper/rlm-root`, 16 GB (LVM) |

## Resumen de resultados

| # | Tarea | Resultado |
|---|---|---|
| 1 | Instalar y deshacer `tree` con el historial de `dnf` | Correcto |
| 2 | Activar el repositorio `crb` | Correcto |
| 3 | Flatpak: remoto, instalación, eliminación y limpieza | Correcto, recuperando 2.4 GB |
| 4 | Script de respaldo de `/etc/ssh` | Correcto |

---

## 1. Buscar, instalar y deshacer un paquete

**Ejecutar en:** `server1`, como `adminserver1`.

```bash
sudo dnf provides /usr/bin/tree
sudo dnf install tree
sudo dnf history
sudo dnf history undo 8
```

`dnf provides` indica qué paquete contiene un archivo, aunque no esté instalado:

```text
tree-2.1.0-8.el10.x86_64 : File system tree viewer
Repo        : baseos
Matched from:
Filename    : /usr/bin/tree
```

La instalación quedó registrada con el ID 8:

```text
ID     | Command line                                        | Date and time    | Action(s)      | Altered
     8 | install tree                                        | 2026-12-16 17:40 | Install        |    1
```

`dnf history undo 8` revirtió esa transacción y eliminó el paquete. Deshacer
también queda registrado como una transacción nueva en el historial.

## 2. Repositorios y `crb`

```bash
sudo dnf repolist --all
sudo dnf config-manager --set-enabled crb
sudo dnf repolist --all | grep crb
```

Antes, `crb` aparecía como `disabled`. Después:

```text
crb                        Rocky Linux 10 - CRB                                                   enabled
```

`crb` (CodeReady Builder) contiene bibliotecas y archivos de desarrollo que no
van en los repositorios principales. Es un requisito habitual para instalar
paquetes de repositorios externos como EPEL.

`dnf repolist` (sin `--all`) muestra solo los repositorios activos.

## 3. Flatpak y su impacto en disco

### 3.1 Instalación y remoto

```bash
sudo dnf install flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install neovim
```

El aviso sobre `XDG_DATA_DIRS` solo afecta a aplicaciones de escritorio y es
inofensivo en un servidor sin entorno gráfico.

La instalación de `io.neovim.nvim` descargó también sus *runtimes*:

```text
flatpak list --columns=application,installation
io.neovim.nvim                                     system
org.freedesktop.Platform.GL.default                system
org.freedesktop.Platform.GL.default                system
org.freedesktop.Platform.codecs-extra              system
org.freedesktop.Sdk                                system
```

### 3.2 Eliminación y limpieza

```bash
flatpak uninstall io.neovim.nvim
flatpak uninstall --unused
```

`uninstall` solo quita la aplicación. Los *runtimes* quedan huérfanos hasta que
se ejecuta `uninstall --unused`.

### 3.3 Medición de espacio

| Momento | `/` usado | `/var/lib/flatpak` |
|---|---|---|
| Con neovim y sus runtimes | 4.6 GB | 2.5 GB |
| Tras `uninstall` y `uninstall --unused` | 2.2 GB | 115 MB |

Se recuperaron unos 2.4 GB. Una aplicación pequeña puede arrastrar varios
gigabytes de dependencias, algo importante en discos de servidor limitados.

## 4. Script de respaldo de `/etc/ssh`

**Archivo:** `/home/adminserver1/scripts/respaldo.sh`

```bash
#!/bin/bash
set -euo pipefail
IFS=$'\n\t'

# Respaldo comprimido de /etc/ssh con fecha en el nombre.
# Ejecutar con: sudo /home/adminserver1/scripts/respaldo.sh

DESTINO="/home/adminserver1/reto04/respaldo"
FECHA="$(date +%F)"
ARCHIVO="${DESTINO}/ssh-${FECHA}.tar.gz"

if [[ $EUID -ne 0 ]]; then
  echo "Error: ejecuta este script con sudo (root lee las claves de /etc/ssh)." >&2
  exit 1
fi

mkdir -p "$DESTINO"
( umask 077; tar -czf "$ARCHIVO" -C /etc ssh )
tar -tzf "$ARCHIVO" > /dev/null    # comprueba que el archivo se puede leer
ls -l "$ARCHIVO"
echo "Respaldo creado: $ARCHIVO"
```

Permiso de ejecución:

```bash
chmod +x /home/adminserver1/scripts/respaldo.sh
```

### 4.1 Decisiones de diseño

| Decisión | Motivo |
|---|---|
| `set -euo pipefail` | El script se detiene ante cualquier error, variable sin definir o fallo dentro de una tubería |
| Variables para ruta y fecha | Un solo punto de cambio, y la fecha se calcula una vez (evita nombres distintos si cruza la medianoche) |
| Comprobación de `$EUID` | Falla con un mensaje claro en vez de a mitad de la copia |
| `( umask 077; tar ... )` | El archivo nace con permisos `600`, sin ventana en la que sea legible por otros |
| `-C /etc ssh` | Las rutas dentro del archivo empiezan en `ssh/`, lo que facilita restaurar |
| `tar -tzf` de verificación | Confirma que el archivo se puede leer antes de dar el respaldo por bueno |
| Rutas absolutas | Con `sudo`, `$HOME` apunta a `/root`, no al usuario |

### 4.2 Pruebas

**Sin `sudo`:** el script se detiene con un mensaje claro.

```text
[adminserver1@server1 ~]$ /home/adminserver1/scripts/respaldo.sh
Error: ejecuta este script con sudo (root lee las claves de /etc/ssh).
```

**Con `sudo`:**

```text
[adminserver1@server1 ~]$ sudo /home/adminserver1/scripts/respaldo.sh
-rw-------. 1 root root 24610 Dec 16 19:25 /home/adminserver1/reto04/respaldo/ssh-2026-12-16.tar.gz
Respaldo creado: /home/adminserver1/reto04/respaldo/ssh-2026-12-16.tar.gz
```

**Contenido del archivo** (las rutas empiezan en `ssh/`):

```text
[adminserver1@server1 ~]$ sudo tar -tzf /home/adminserver1/reto04/respaldo/ssh-2026-12-16.tar.gz | head
ssh/
ssh/moduli
ssh/ssh_config.d/
ssh/ssh_config.d/50-redhat.conf
ssh/ssh_config
ssh/sshd_config.d/
ssh/sshd_config.d/40-redhat-crypto-policies.conf
ssh/sshd_config.d/50-redhat.conf
ssh/sshd_config
ssh/ssh_host_ecdsa_key
```

Se confirma que el respaldo incluye **claves privadas del servidor**
(`ssh_host_ecdsa_key`). Por eso el archivo debe ser `600` y propiedad de `root`.

### 4.3 Limitación conocida

Una segunda ejecución el mismo día **sobrescribe** el respaldo anterior: la hora
del archivo pasó de 19:25 a 19:27 con el mismo nombre. Mejora posible:

```bash
FECHA="$(date +%F_%H%M)"
```

---

## Problemas y lecciones

| Problema | Causa | Solución |
|---|---|---|
| El script fallaba al leer `/etc/ssh` | Las claves privadas solo las lee `root` | Ejecutarlo con `sudo` y comprobarlo al inicio |
| El archivo de respaldo era legible un instante | `chmod` se aplicaba después de crearlo | `umask 077` en un subshell antes de `tar` |
| `$HOME` apuntaba a `/root` con `sudo` | `sudo` cambia el entorno del usuario | Usar rutas absolutas en el script |
| Flatpak ocupó 2.5 GB | Una aplicación pequeña arrastra sus runtimes | `flatpak uninstall --unused` y medir con `df -h` y `du -sh` |
| Dos ejecuciones el mismo día se pisan | El nombre solo incluye la fecha | Añadir la hora al nombre |

## Conceptos aprendidos

| Concepto | Comando |
|---|---|
| Qué paquete contiene un archivo | `dnf provides RUTA` |
| Historial y reversión de transacciones | `dnf history`, `dnf history undo ID` |
| Repositorios | `dnf repolist --all`, `dnf config-manager --set-enabled ID` |
| Limpieza de Flatpak | `flatpak uninstall`, `flatpak uninstall --unused` |
| Subshell para limitar un `umask` | `( umask 077; comando )` |
| `tar` con rutas relativas | `tar -czf ARCHIVO -C DIRECTORIO CARPETA` |
