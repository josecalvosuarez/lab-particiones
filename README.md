# Laboratorio: Gestión de Particiones en Linux

## Descripción

En este laboratorio aprenderás a gestionar discos en un sistema Linux: crear tablas de particiones, formatear con distintos sistemas de archivos y montar las particiones en el árbol de directorios. Trabajarás con dos discos de práctica adicionales que no contienen ningún dato del sistema, por lo que puedes experimentar libremente.

---

## Objetivos de aprendizaje

Al finalizar este laboratorio serás capaz de:

- Identificar discos y particiones usando herramientas del sistema (`lsblk`, `fdisk`, `blkid`).
- Crear tablas de particiones **MBR** (dos particiones primarias + una lógica) con `fdisk`.
- Crear tablas de particiones **GPT** con `parted`.
- Formatear particiones con los sistemas de archivos **ext4** y **XFS**.
- Montar y desmontar particiones de forma manual con `mount` / `umount`.
- Configurar montajes **persistentes** editando `/etc/fstab`.
- Verificar el uso del espacio con `df` y `lsblk`.

---

## Prerrequisitos

Instala las siguientes herramientas en tu máquina anfitriona **antes** de empezar:

| Herramienta | Versión mínima | Descarga |
|---|---|---|
| VirtualBox | 7.0 | https://www.virtualbox.org/wiki/Downloads |
| Vagrant | 2.3 | https://developer.hashicorp.com/vagrant/downloads |

> **Mac con Apple Silicon (M1 / M2 / M3):** VirtualBox 7.0 incluye soporte experimental para ARM. Si tienes problemas, consulta la sección [Solución de problemas](#solución-de-problemas) al final de este documento.

---

## Arquitectura del laboratorio

```
┌─────────────────────────────────────────────┐
│         VM: lab-particiones (Ubuntu 22.04)  │
│                                             │
│  /dev/sda  ── Sistema raíz (gestionado)    │
│  /dev/sdb  ── Disco de práctica 1 (10 GB)  │
│  /dev/sdc  ── Disco de práctica 2 (10 GB)  │
└─────────────────────────────────────────────┘
```

Los discos `/dev/sdb` y `/dev/sdc` están vacíos (sin tabla de particiones ni formato). Son tu área de trabajo.

---

## Puesta en marcha del entorno

### 1. Clonar el repositorio

```bash
git clone <URL-del-repositorio>
cd lab-particiones
```

### 2. Levantar la máquina virtual

```bash
vagrant up
```

La primera vez descargará la imagen base (~500 MB) e instalará las herramientas necesarias. Puede tardar varios minutos.

### 3. Conectarse a la VM

```bash
vagrant ssh
```

A partir de aquí, todos los comandos se ejecutan **dentro de la VM**.

### 4. Verificar que los tres discos están disponibles

```bash
lsblk
```

Debes ver algo similar a:

```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   64G  0 disk
├─sda1   8:1    0   63G  0 part /
└─sda2   8:2    0    1G  0 part [SWAP]
sdb      8:16   0   10G  0 disk          ← disco de práctica 1
sdc      8:32   0   10G  0 disk          ← disco de práctica 2
```

Si `sdb` y `sdc` aparecen en la lista, el entorno está listo.

---

## Ejercicio 0: Reconocimiento inicial del sistema

Antes de crear nada, familiarízate con las herramientas de inspección.

### `lsblk` — árbol de dispositivos de bloque

```bash
# Vista básica
lsblk

# Con información de sistema de archivos y puntos de montaje
lsblk -f

# Con tamaños en formato legible
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT,UUID
```

### `fdisk -l` — listar tablas de particiones

```bash
sudo fdisk -l
```

Observa que `sdb` y `sdc` no tienen tabla de particiones todavía ("does not contain a valid partition table").

### `blkid` — identificadores de dispositivos

```bash
sudo blkid
```

Por ahora solo verás los dispositivos del sistema. Cuando crees particiones y les des formato, aparecerán aquí con su UUID.

---

## Ejercicio 1: Particionamiento con `fdisk` (Tabla MBR / DOS)

En este ejercicio crearás tres particiones en `/dev/sdb` usando una tabla de particiones **MBR** (también llamada DOS):

| Partición | Tipo | Tamaño | Sistema de archivos |
|---|---|---|---|
| `/dev/sdb1` | Primaria | 3 GB | ext4 |
| `/dev/sdb2` | Primaria | 3 GB | XFS |
| `/dev/sdb5` | Lógica (dentro de extendida) | ~4 GB | ext4 |

> **Nota:** Las tablas MBR permiten hasta 4 particiones primarias. Si necesitas más, una de ellas debe ser "extendida" y dentro de ella se crean particiones "lógicas" (numeradas desde la 5).

### 1.1 — Abrir `fdisk` sobre `/dev/sdb`

```bash
sudo fdisk /dev/sdb
```

Verás el prompt `Command (m for help):`. Escribe `m` y pulsa Enter para ver la ayuda. Los comandos más usados son:

| Comando | Acción |
|---|---|
| `n` | Nueva partición |
| `d` | Eliminar partición |
| `p` | Mostrar tabla actual |
| `t` | Cambiar tipo de partición |
| `w` | Guardar y salir |
| `q` | Salir sin guardar |

### 1.2 — Crear la primera partición primaria (3 GB)

Dentro de `fdisk`:

```
Command (m for help): n
Partition type:
   p   primary
   e   extended
Select (default p): p
Partition number (1-4, default 1): 1
First sector (2048-20971519, default 2048): [Enter]
Last sector ...: +3G
```

Pulsa Enter en "First sector" para aceptar el valor por defecto (inicio del disco). Escribe `+3G` para el último sector.

Verifica con `p`:

```
Command (m for help): p
```

### 1.3 — Crear la segunda partición primaria (3 GB)

```
Command (m for help): n
Select: p
Partition number: 2
First sector: [Enter]
Last sector: +3G
```

### 1.4 — Crear la partición extendida (resto del disco)

```
Command (m for help): n
Select: e
Partition number: 3
First sector: [Enter]
Last sector: [Enter]    ← ocupa todo el espacio restante
```

### 1.5 — Crear una partición lógica dentro de la extendida

```
Command (m for help): n
            ← fdisk sabe que ya no quedan primarias, creará lógica automáticamente
First sector: [Enter]
Last sector: [Enter]    ← ocupa toda la partición extendida
```

La partición lógica se numerará como `sdb5`.

### 1.6 — Guardar los cambios

```
Command (m for help): w
```

`fdisk` escribe la tabla y sale. Verifica el resultado:

```bash
lsblk /dev/sdb
```

Debes ver `sdb1`, `sdb2`, `sdb3` (extendida) y `sdb5` (lógica).

---

## Ejercicio 2: Crear sistemas de archivos en `/dev/sdb`

Ahora que las particiones existen, hay que darles formato.

### 2.1 — Formatear `sdb1` con ext4

```bash
sudo mkfs.ext4 -L "datos-ext4" /dev/sdb1
```

La opción `-L` asigna una etiqueta legible al volumen.

### 2.2 — Formatear `sdb2` con XFS

```bash
sudo mkfs.xfs -L "datos-xfs" /dev/sdb2
```

> XFS es un sistema de archivos de alto rendimiento, muy usado en servidores. Requiere el paquete `xfsprogs`, que ya está instalado en la VM.

### 2.3 — Formatear `sdb5` con ext4

```bash
sudo mkfs.ext4 -L "datos-logica" /dev/sdb5
```

### 2.4 — Verificar los sistemas de archivos creados

```bash
lsblk -f /dev/sdb
```

Deberías ver `ext4` en `sdb1` y `sdb5`, y `xfs` en `sdb2`.

```bash
sudo blkid /dev/sdb1 /dev/sdb2 /dev/sdb5
```

Anota los UUID: los necesitarás en el Ejercicio 4.

---

## Ejercicio 3: Montar y desmontar particiones

### 3.1 — Crear los puntos de montaje

Los puntos de montaje son directorios vacíos donde "conectas" una partición.

```bash
sudo mkdir -p /mnt/disco1-ext4
sudo mkdir -p /mnt/disco1-xfs
sudo mkdir -p /mnt/disco1-logica
```

### 3.2 — Montar las particiones

```bash
sudo mount /dev/sdb1 /mnt/disco1-ext4
sudo mount /dev/sdb2 /mnt/disco1-xfs
sudo mount /dev/sdb5 /mnt/disco1-logica
```

### 3.3 — Verificar los montajes

```bash
df -h | grep sdb
```

O con más detalle:

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT /dev/sdb
```

### 3.4 — Escribir archivos de prueba

```bash
echo "Hola desde ext4" | sudo tee /mnt/disco1-ext4/prueba.txt
echo "Hola desde XFS"  | sudo tee /mnt/disco1-xfs/prueba.txt
echo "Hola desde lógica" | sudo tee /mnt/disco1-logica/prueba.txt

cat /mnt/disco1-ext4/prueba.txt
cat /mnt/disco1-xfs/prueba.txt
```

### 3.5 — Desmontar una partición

```bash
sudo umount /mnt/disco1-ext4
```

Intenta acceder después de desmontar:

```bash
ls /mnt/disco1-ext4    # directorio vacío — el contenido no es accesible
```

Vuelve a montarla:

```bash
sudo mount /dev/sdb1 /mnt/disco1-ext4
cat /mnt/disco1-ext4/prueba.txt   # el contenido sigue ahí
```

> Los datos no desaparecen al desmontar; solo dejan de estar accesibles desde ese punto del árbol de directorios.

---

## Ejercicio 4: Particionamiento con `parted` (Tabla GPT)

`parted` es una herramienta más moderna que admite tablas **GPT** (GUID Partition Table), recomendadas para discos mayores de 2 TB y necesarias en sistemas UEFI. Trabajarás con `/dev/sdc`.

### 4.1 — Crear la tabla GPT

```bash
sudo parted /dev/sdc --script mklabel gpt
```

### 4.2 — Ver el estado actual

```bash
sudo parted /dev/sdc print
```

### 4.3 — Crear dos particiones

```bash
# Partición 1: del inicio al 50% del disco
sudo parted /dev/sdc --script mkpart primaria ext4 0% 50%

# Partición 2: del 50% al 100% del disco
sudo parted /dev/sdc --script mkpart primaria xfs  50% 100%
```

> Con `parted` el "tipo" en GPT es solo informativo. Lo que define el sistema de archivos real es el formato que apliques con `mkfs`.

### 4.4 — Verificar las particiones

```bash
sudo parted /dev/sdc print
lsblk /dev/sdc
```

### 4.5 — Formatear las particiones de `/dev/sdc`

```bash
sudo mkfs.ext4 -L "sdc-parte1" /dev/sdc1
sudo mkfs.xfs  -L "sdc-parte2" /dev/sdc2
```

### 4.6 — Montar las particiones

```bash
sudo mkdir -p /mnt/disco2-parte1
sudo mkdir -p /mnt/disco2-parte2

sudo mount /dev/sdc1 /mnt/disco2-parte1
sudo mount /dev/sdc2 /mnt/disco2-parte2

df -h | grep sdc
```

---

## Ejercicio 5: Montajes persistentes con `/etc/fstab`

Los montajes realizados con `mount` son **temporales**: desaparecen al reiniciar. Para que sean permanentes hay que registrarlos en `/etc/fstab`.

### 5.1 — Obtener los UUID de las particiones

Usa siempre el **UUID** en lugar del nombre de dispositivo (`/dev/sdb1`), porque el nombre puede cambiar si añades o quitas discos.

```bash
sudo blkid /dev/sdb1 /dev/sdb2 /dev/sdb5 /dev/sdc1 /dev/sdc2
```

Ejemplo de salida:

```
/dev/sdb1: LABEL="datos-ext4"  UUID="a1b2c3d4-..." TYPE="ext4"
/dev/sdb2: LABEL="datos-xfs"   UUID="e5f6a7b8-..." TYPE="xfs"
/dev/sdb5: LABEL="datos-logica" UUID="c9d0e1f2-..." TYPE="ext4"
/dev/sdc1: LABEL="sdc-parte1"  UUID="11223344-..." TYPE="ext4"
/dev/sdc2: LABEL="sdc-parte2"  UUID="55667788-..." TYPE="xfs"
```

### 5.2 — Hacer una copia de seguridad de `/etc/fstab`

```bash
sudo cp /etc/fstab /etc/fstab.bak
```

> **Importante:** Un error en `/etc/fstab` puede impedir que el sistema arranque. Siempre haz una copia antes de editar.

### 5.3 — Editar `/etc/fstab`

```bash
sudo nano /etc/fstab
```

Añade las siguientes líneas al final del archivo, **sustituyendo los UUID** por los que obtuviste en el paso 5.1:

```
# Laboratorio de particiones
UUID=a1b2c3d4-xxxx-xxxx-xxxx-xxxxxxxxxxxx  /mnt/disco1-ext4    ext4  defaults  0  2
UUID=e5f6a7b8-xxxx-xxxx-xxxx-xxxxxxxxxxxx  /mnt/disco1-xfs     xfs   defaults  0  2
UUID=c9d0e1f2-xxxx-xxxx-xxxx-xxxxxxxxxxxx  /mnt/disco1-logica  ext4  defaults  0  2
UUID=11223344-xxxx-xxxx-xxxx-xxxxxxxxxxxx  /mnt/disco2-parte1  ext4  defaults  0  2
UUID=55667788-xxxx-xxxx-xxxx-xxxxxxxxxxxx  /mnt/disco2-parte2  xfs   defaults  0  2
```

Guarda con `Ctrl+O`, Enter y cierra con `Ctrl+X`.

**Explicación de las columnas de `/etc/fstab`:**

| Columna | Descripción |
|---|---|
| Dispositivo | UUID o ruta (`/dev/sdXN`) |
| Punto de montaje | Directorio donde se montará |
| Tipo de FS | `ext4`, `xfs`, `vfat`, etc. |
| Opciones | `defaults` = rw, suid, dev, exec, auto, nouser, async |
| `dump` | 0 = no backup con dump |
| `pass` | Orden de comprobación `fsck` al arrancar (0 = no, 1 = raíz, 2 = resto) |

### 5.4 — Probar sin reiniciar

Primero desmonta todo:

```bash
sudo umount /mnt/disco1-ext4 /mnt/disco1-xfs /mnt/disco1-logica
sudo umount /mnt/disco2-parte1 /mnt/disco2-parte2
```

Luego pide al sistema que monte todo lo que está en `fstab`:

```bash
sudo mount -a
```

Si no hay errores, todos los montajes se habrán aplicado. Verifica:

```bash
df -h | grep -E "sdb|sdc"
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT
```

### 5.5 — Verificar tras reinicio

```bash
sudo reboot
```

Espera a que la VM reinicie y vuelve a conectarte:

```bash
# En tu máquina anfitriona:
vagrant ssh
```

Dentro de la VM:

```bash
df -h | grep -E "sdb|sdc"
```

Todas las particiones deben seguir montadas automáticamente.

---

## Ejercicio 6 (Opcional): Retos adicionales

Estos ejercicios no tienen guía paso a paso. Usa las páginas del manual (`man fdisk`, `man parted`, `man mkfs.ext4`) para resolverlos.

1. **Swap manual:** Crea una partición de 512 MB en `/dev/sdb`, fórmateala como área de intercambio con `mkswap` y actívala con `swapon`. Verifica con `swapon --show` y `free -h`.

2. **Etiqueta de sistema de archivos:** Cambia la etiqueta de `/dev/sdb1` de `datos-ext4` a `practica-01` usando `e2label`. Verifica con `lsblk -f`.

3. **Uso de disco:** Crea varios archivos de distintos tamaños dentro de `/mnt/disco1-ext4` usando `dd` o `fallocate`. Usa `du -sh /mnt/disco1-ext4` para ver cuánto espacio ocupan realmente.

4. **Atributos de montaje:** Monta `/dev/sdc1` con la opción `noexec` y comprueba que no puedes ejecutar un script desde ese punto de montaje. Desmóntala y vuelve a montarla sin esa restricción.

5. **Redimensionar una partición ext4** *(avanzado)*: Con `resize2fs` es posible ampliar o reducir un sistema de archivos ext4 sin perder datos (requiere que el FS esté desmontado para reducir). Investiga cómo hacerlo.

---

## Preguntas de reflexión

Responde estas preguntas en tu informe o cuaderno de prácticas:

1. ¿Cuál es la diferencia principal entre una partición primaria, una extendida y una lógica en una tabla MBR?
2. ¿Por qué se recomienda usar GPT en lugar de MBR para discos modernos?
3. ¿Qué ocurriría si escribes un UUID incorrecto en `/etc/fstab` y reinicias?
4. ¿En qué situación usarías XFS en lugar de ext4? ¿Y al revés?
5. ¿Qué diferencia hay entre `umount /dev/sdb1` y `umount /mnt/disco1-ext4`?
6. ¿Qué significan los valores 0 y 2 en las últimas dos columnas de `/etc/fstab`?
7. ¿Cómo recuperarías el sistema si cometieras un error en `/etc/fstab` y el sistema no arranca?

---

## Limpieza del entorno

Cuando hayas terminado el laboratorio, apaga y destruye la VM:

```bash
# En tu máquina anfitriona:
vagrant halt      # apaga la VM (conserva los discos virtuales)
vagrant destroy   # elimina la VM y libera los recursos
```

Los archivos `.vdi` de los discos de práctica se eliminarán junto con la VM porque están en la carpeta `.vagrant/`, que está en el `.gitignore`.

---

## Referencia rápida de comandos

| Comando | Descripción |
|---|---|
| `lsblk` | Árbol de dispositivos de bloque |
| `lsblk -f` | Incluye sistema de archivos y UUID |
| `sudo fdisk -l` | Lista todas las tablas de particiones |
| `sudo fdisk /dev/sdX` | Editar tabla de particiones MBR |
| `sudo parted /dev/sdX` | Editar tabla de particiones (MBR/GPT) |
| `sudo mkfs.ext4 /dev/sdXN` | Crear sistema de archivos ext4 |
| `sudo mkfs.xfs /dev/sdXN` | Crear sistema de archivos XFS |
| `sudo mount /dev/sdXN /punto` | Montar una partición |
| `sudo umount /punto` | Desmontar una partición |
| `sudo blkid` | Mostrar UUIDs y tipos de FS |
| `df -h` | Uso de disco por partición |
| `sudo mount -a` | Montar todo lo definido en fstab |

---

## Solución de problemas

### Error: "No medium found" o la VM no arranca con los discos adicionales

El nombre del controlador de almacenamiento (`SATA Controller`) puede variar según la versión de VirtualBox. Para verificarlo:

```bash
# En tu máquina anfitriona, con la VM apagada:
VBoxManage showvminfo lab-particiones | grep "Storage Controller Name"
```

Si el nombre es distinto (por ejemplo, `IDE Controller` o `SCSI`), edita el `Vagrantfile` y reemplaza `'SATA Controller'` por el nombre correcto en las dos llamadas a `storageattach`.

### Error en Apple Silicon (M1 / M2 / M3)

VirtualBox 7.0+ incluye soporte experimental para ARM. Si la VM no arranca:

**Opción A — VirtualBox ARM (experimental):**
1. Descarga VirtualBox 7.0+ para macOS/ARM desde https://www.virtualbox.org/wiki/Downloads
2. En el `Vagrantfile`, cambia el box a `bento/ubuntu-22.04-arm64`:
   ```ruby
   config.vm.box = "bento/ubuntu-22.04-arm64"
   ```
3. Ejecuta `vagrant up` de nuevo.

**Opción B — VMware Fusion + vagrant-parallels (más estable):**
1. Instala VMware Fusion (gratuito para uso personal).
2. Instala el plugin: `vagrant plugin install vagrant-vmware-desktop`
3. Cambia el provider en el `Vagrantfile`:
   ```ruby
   config.vm.provider "vmware_desktop" do |v|
     v.memory = 2048
     v.cpus   = 2
   end
   ```
4. La gestión de discos adicionales con VMware requiere un script de aprovisionamiento distinto; consulta al instructor.

### Los discos `/dev/sdb` y `/dev/sdc` no aparecen

Ejecuta dentro de la VM:

```bash
sudo dmesg | grep -i "sd[b-z]"
```

Si no aparecen, prueba a recargar la VM:

```bash
vagrant reload
```

### No se puede desmontar ("target is busy")

Significa que algún proceso tiene abierto un archivo en ese punto de montaje. Identifícalo con:

```bash
sudo lsof +D /mnt/disco1-ext4
```

Cierra el proceso correspondiente y vuelve a intentar `umount`.
