# Reto 1: IP fija, resolución de nombres y SSH con claves

## Objetivo
Que las maquinas con rockylinux control, server1 y server2 se encuentren por nombre, y que
control entre a los servidores sin la contraseña de la cuenta.

## Entorno
Host Arch Linux con KVM/libvirt. VMs con Rocky Linux 10.

| Equipo  | IP              |
|---------|-----------------|
| control | 192.168.122.201 |
| server1 | 192.168.122.202 |
| server2 | 192.168.122.203 |

## Pasos
1. Reduje el rango DHCP hasta .199 con `virsh net-edit default`.
    <network>
  <name>default</name>
  <uuid>041efac8-35d6-4680-937c-5679858ad09f</uuid>
  <forward mode='nat'/>
  <bridge name='virbr0' stp='on' delay='0'/>
  <mac address='52:54:00:94:62:ea'/>
  <ip address='192.168.122.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.122.2' end='192.168.122.199'/>
    </dhcp>
  </ip>
</network>


2. Configuré las IP fijas con `nmcli con mod` y `nmcli con up`.
3. Agregué los nombres en `/etc/hosts` de cada VM.
4. En control: `ssh-keygen`, y `ssh-copy-id usuario@server1`
   (igual para server2).

## Verificación
`ping -c 2 server1` y `ssh server1 hostname`

## Problemas y soluciones
- `virsh net-edit` no encontraba `vi`: usé `EDITOR=nano`.
