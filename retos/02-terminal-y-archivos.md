# Reto 2: terminal, archivos y enlaces

## Objetivo
Practicar creación de directorios, redirecciones, búsqueda de texto,
compresión y enlaces, usando rutas completas.

## Entorno
- Máquina: server1 (Rocky Linux 10)
- Usuario: adminserver1
- Directorio de trabajo: /home/adminserver1/reto2

## 1. Crear directorios con un solo comando
```bash
mkdir -pv /home/adminserver1/reto2/{logs,respaldo}
ls -R /home/adminserver1/reto2
```
La expansión de llaves de Bash genera las dos rutas. `-p` crea también
los directorios intermedios. No debe haber espacios dentro de las llaves.

## 2. Guardar errores del sistema
```bash
journalctl -b -p err > /home/adminserver1/reto2/logs/errores.txt
```
Resultado: `-- No entries --`, es decir, sin errores desde el arranque.
```

## 3. Buscar "Permit" en /etc/ssh
```bash
sudo grep -rin --exclude='*_key' '^[^#]*permit' /etc/ssh
```
- Sin `sudo`, `grep` da `Permission denied`: esos archivos solo los lee root.
- `--exclude='*_key'` evita leer las claves privadas del servidor.
- `^[^#]*` descarta las líneas comentadas.

## 4. Comprimir /etc
```bash
sudo tar -czf /home/adminserver1/reto2/respaldo/etc.tar.gz /etc \
  2> /home/adminserver1/reto2/logs/tar-errores.txt
tar -tzf /home/adminserver1/reto2/respaldo/etc.tar.gz | head
```
`2>` redirige solo los errores. El último comando lista el contenido
para comprobar que el archivo quedó bien.

## 5. Enlaces duro y simbólico
```bash
ln /home/adminserver1/reto2/logs/avisos.txt \
   /home/adminserver1/reto2/respaldo/avisos-duro.txt
ln -s /home/adminserver1/reto2/logs/avisos.txt \
   /home/adminserver1/reto2/respaldo/avisos-simbolico.txt
ls -li /home/adminserver1/reto2/logs/avisos.txt \
       /home/adminserver1/reto2/respaldo/avisos-*.txt
```
Tras borrar el original con `rm /home/adminserver1/reto2/logs/avisos.txt`:
- El enlace duro sigue funcionando: comparte el mismo contenido (mismo inodo).
- El enlace simbólico queda roto: solo guardaba la ruta.

## Problemas y lecciones
| Problema | Causa | Solución |
|---|---|---|
| `tar`: "Cannot open: No such file or directory" | Ruta relativa desde otra carpeta | Usar rutas absolutas |
| `grep`: "Permission denied" | Archivos legibles solo por root | Usar `sudo` |
| `cat` no mostraba el enlace simbólico | Se creó con ruta relativa y quedó roto | Crear el enlace con ruta absoluta |
| Directorio `losg` en lugar de `logs` | Error de escritura | Usar Tab para autocompletar |

## Conceptos aprendidos
- Ruta relativa vs absoluta.
- Enlace duro vs simbólico.
- Cuándo hace falta `sudo`.
- Redirección de salida (`>`) y de errores (`2>`).
