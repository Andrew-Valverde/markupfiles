# Guía de Estudio — Sistemas Operativos II

Resumen de los temas del curso, basado en los materiales (*Tema 2*, *Tema 3*, *Tema 4*).

---

## 1. RAID (Redundant Array of Inexpensive Disks)

**Definición:** Disco lógico creado uniendo dos o más discos físicos, generalmente para tolerancia a fallos.

**Beneficios posibles:** mayor integridad, tolerancia a fallos, throughput (rendimiento) y capacidad.

### Niveles RAID más comunes

| Nivel | Nombre | Discos mín. | Capacidad útil (n discos) | Tolerancia a fallos | Uso principal |
|-------|--------|-------------|---------------------------|---------------------|---------------|
| **RAID 0** | Conjunto dividido (striping) | 2 | 100% (suma de discos) | **Ninguna** (no redundante) | Alto rendimiento de lectura |
| **RAID 1** | Espejo (mirroring) | 2 | 50% (tamaño del disco más pequeño) | Alta (1 disco puede fallar) | Máxima seguridad, desperdicia capacidad |
| **RAID 5** | Paridad distribuida | 3 | (n − 1) × tamaño disco | 1 disco | **Equilibrio** entre tolerancia y capacidad |
| **RAID 6** | Doble paridad | 4 | (n − 2) × tamaño disco | 2 discos | Mayor tolerancia que RAID 5 |
| **RAID 10** | Espejo + stripe (1+0) | 4 | ~50% | 1 disco por sub-espejo | **Bases de datos críticas** — mejor escritura (sin paridad) |

### Niveles poco usados (conocer el concepto)

- **RAID 2:** División a nivel de bits, paridad dedicada, código Hamming. Muy lento, casi no se usa.
- **RAID 3:** División a nivel de bytes, discos sincronizados. No se usa actualmente.
- **RAID 4:** División a nivel de bloques, un disco de paridad dedicado. Cuello de botella en escrituras.

### Hot spare (disco de reserva)

- Disco preparado para entrar **automáticamente** cuando otro falla.
- Puede estar **hot spare** (conectado y listo) o **standby spare** (en espera).
- No forma parte del arreglo hasta que ocurre una falla y comienza la reconstrucción.
- Variantes: RAID 5E y RAID 6E incluyen discos de reserva.

### RAID vs respaldos

> **RAID NO sustituye los respaldos.**

- RAID protege contra **fallo de hardware** (disco dañado).
- **No protege** contra eliminación accidental, corrupción lógica o desastres.
- Linux **no tiene undelete** — los datos borrados se pierden definitivamente si no hay respaldo.

### Herramienta para RAID por software en Linux

**`mdadm`** — no confundir con `pvcreate`, `setfacl` ni `mount`.

---

## 2. mdadm — RAID por software

### Instalación

```bash
apt-get install mdadm
```

Durante la configuración:
- ¿RAID en raíz del sistema? → `none` (si solo es para datos).
- ¿Inicializar arrays automáticamente al arrancar? → **Sí** (automático).

### Crear un RAID

**Sintaxis general:**

```bash
mdadm --create /dev/md0 --level=X --raid-devices=N /dev/sdb /dev/sdc ...
# Forma abreviada:
mdadm --create /dev/md0 -l X -n N /dev/sdb /dev/sdc ...
```

**Ejemplos:**

```bash
# RAID 0 (3 discos)
mdadm --create --verbose /dev/md0 --level=0 --raid-devices=3 /dev/sda /dev/sdb /dev/sdc

# RAID 1 (2 discos)
mdadm --create /dev/md0 -l 1 -n 2 /dev/sdb /dev/sdc

# RAID 5 (3 discos)
mdadm --create --verbose /dev/md0 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd
```

### Después de crear el RAID

1. Formatear: `mkfs.ext4 /dev/md0`
2. Montar: `mount /dev/md0 /mnt/datos`
3. Montaje persistente en `/etc/fstab`:
   ```
   /dev/md0 /mnt/datos ext4 defaults 0 1
   ```

### Monitoreo y estado

| Comando | Propósito |
|---------|-----------|
| `cat /proc/mdstat` | Ver estado de todos los arreglos RAID |
| `lsblk` | Ver dispositivos de almacenamiento detectados |
| `mdadm --detail --verbose /dev/md0` | Detalle de un arreglo específico |
| `mdadm --detail --verbose --scan` | Info de todos los arrays activos |
| `mdadm --examine /dev/sdb` | Estado de un disco miembro |

### Gestión del arreglo

```bash
# Detener (desmontar primero)
umount /dev/md0
mdadm --stop /dev/md0

# Reensamblar manualmente
mdadm --assemble /dev/md0 /dev/sdb /dev/sdc /dev/sdd

# Agregar disco (reemplazo o hot spare)
mdadm /dev/md0 --add /dev/sdc

# Marcar disco como fallido y remover
mdadm /dev/md0 --fail /dev/sdd
mdadm /dev/md0 --remove /dev/sdd

# Ampliar el RAID (agregar capacidad, no hot spare)
mdadm /dev/md0 --add /dev/sde
mdadm --grow /dev/md0 --raid-devices=4
umount /dev/md0
e2fsck -f /dev/md0
resize2fs /dev/md0
mount /dev/md0 /mnt/datos
```

### Monitoreo con alertas

```bash
mdadm --monitor --pid-file /run/mdadm/monitor.pid --daemonise --scan --syslog
mdadm --monitor ... --mail admin@uaca.edu
```

### Recuperación de falla

1. **Detectar:** `cat /proc/mdstat` (estado *degraded*), `mdadm --detail /dev/md0`
2. **Marcar fallido:** `mdadm /dev/md0 --fail /dev/sdX`
3. **Remover:** `mdadm /dev/md0 --remove /dev/sdX`
4. **Insertar disco nuevo y agregar:** `mdadm /dev/md0 --add /dev/sdX`
5. **Verificar reconstrucción:** `cat /proc/mdstat` hasta ver `[UUU]` y *resync* completo

---

## 3. LVM — Logical Volume Management

**Siglas:** Logical Volume Management (Gestión de volúmenes lógicos)

**Propósito:** Asignar y redimensionar espacio de forma flexible, **sin reformatear**, incluso con el sistema en funcionamiento.

### Estructura: PV → VG → LV

```
PV (Physical Volume)  →  VG (Volume Group)  →  LV (Logical Volume)
Volumen físico            Grupo de volúmenes     Volumen lógico
```

| Componente | Descripción |
|------------|-------------|
| **PV** | Partición o disco con sistema de archivos LVM (`pvcreate`) |
| **VG** | "Caja" que agrupa PVs y LVs (`vgcreate`, `vgextend`) |
| **LV** | Equivalente a una partición tradicional; visible como dispositivo de bloques (`lvcreate`, `lvextend`) |

> LVM **no implementa RAID**. Se recomienda configurar RAID **debajo** de LVM.

### Comandos esenciales

```bash
# Crear volumen físico
pvcreate /dev/sdb1

# Crear grupo de volúmenes
vgcreate DATOS /dev/sdb1

# Crear volumen lógico
lvcreate -L1G -n lv_datos DATOS
lvcreate -l 100%FREE VolDatos -n Datos00

# Formatear y montar
mkfs.ext4 /dev/DATOS/lv_datos
mount /dev/DATOS/lv_datos /datos

# Ver información
pvscan / pvdisplay
vgscan / vgdisplay
lvscan / lvdisplay
df -h
```

### Ampliar almacenamiento sin apagar

```bash
# 1. Crear partición LVM en disco nuevo
parted /dev/sdb mklabel msdos
parted /dev/sdb mkpart primary ext4 1 10240
parted /dev/sdb set 1 lvm on
partprobe /dev/sdb1

# 2. Agregar al grupo de volúmenes
pvcreate /dev/sdb1
vgextend DATOS /dev/sdb1

# 3. Extender volumen lógico
lvextend -l +100%FREE /dev/DATOS/lv_datos

# 4. Redimensionar sistema de archivos
resize2fs /dev/DATOS/lv_datos

# 5. Verificar
df -h
```

### Reducir / quitar unidad física (precauciones)

- **Siempre hacer respaldo** antes.
- Desmontar el LV si es posible.
- Reducir primero el filesystem (`resize2fs`), luego el LV (`lvresize`), luego `vgreduce`.

### Beneficios clave

- Ampliar particiones **en caliente** (sin apagar).
- Combinar discos de distintos tamaños.
- Mover datos entre discos con `pvmove`.
- No requiere reformatear ni reinstalar.

---

## 4. ACL — Listas de control de acceso

**Problema que resuelve:** El modelo UGO (User, Group, Other) solo tiene 3 categorías fijas. ACL permite permisos **granulares** por usuario o grupo específico.

**Cuándo usar ACL vs grupos:**

| Situación | Mejor opción |
|-----------|-------------|
| Acceso temporal a usuarios específicos | **ACL** |
| Acceso adicional sin modificar grupos existentes | **ACL** |
| Permisos permanentes para muchos usuarios | **Grupos** |
| Acceso masivo y estructurado por departamento | **Grupos** (o ambos) |

### Requisitos

- Filesystem montado con opción `acl`.
- Paquete `acl` instalado.

### Comandos

```bash
# Ver ACL de un archivo/directorio
getfacl /datos

# Otorgar lectura a un usuario
setfacl -m u:estudiante1:r /datos

# Otorgar lectura y acceso a directorios
setfacl -m u:estudiante1:rX /datos

# Otorgar lectura y escritura
setfacl -m u:estudiante1:rwX /datos

# Notación octal
setfacl -m u:estudiante1:5 /datos

# Permisos predeterminados para nuevos archivos
setfacl -d -m u:estudiante1:rX /datos

# Aplicar recursivamente
setfacl -R -m u:estudiante1:rX /datos

# Eliminar permisos de un usuario
setfacl -x estudiante1 /datos

# Eliminar todas las ACL
setfacl -b /datos

# Copiar ACL de un archivo a otro
getfacl archivo1 | setfacl --set-file=- archivo2
```

### Formato de entrada ACL

```
[u,g,o]:[usuario,grupo]:[r,w,x]
```

- `u:usuario:r` → lectura para usuario
- `g:grupo:rw` → lectura y escritura para grupo
- `X` (mayúscula) → bit de ejecución solo en directorios

---

## 5. SELinux

**Definición:** Implementación de **Control de Acceso Obligatorio (MAC)** para Linux. Opera **por encima** de los permisos DAC (chmod/chown).

### Tres modos de ejecución

| Modo | Comportamiento |
|------|----------------|
| **Enforcing** | Aplica políticas y **bloquea** violaciones |
| **Permissive** | Aplica políticas pero **no bloquea**; solo registra y alerta → **ideal para diagnóstico** |
| **Disabled** | SELinux completamente deshabilitado |

> **No existe** un modo llamado "Audit". Para diagnosticar usar **Permissive**.

### Configuración

- Permanente: `/etc/selinux/config`
- En tiempo de ejecución:
  ```bash
  sestatus
  getenforce
  setenforce 0    # Permissive
  setenforce 1    # Enforcing
  ```

### Contextos de seguridad

Formato de etiqueta: `user:role:type:level`

```bash
ls -Z /var/www          # contextos de archivos
ps -Z                   # contextos de procesos
id -Z                   # contexto del usuario
```

### Booleanos (cambiar políticas sin reiniciar)

```bash
getsebool -a
setsebool allow_ftpd_anon_write on
setsebool -P httpd_can_network_connect on   # -P = permanente
```

### Tipos de política

- **Targeted** (por defecto): solo demonios seleccionados (Apache, DNS, Squid, etc.)
- **MLS/MCS**: control avanzado multinivel (organizaciones con seguridad crítica)

### Diagnóstico cuando una aplicación web falla

1. **No desactivar SELinux** permanentemente.
2. Cambiar a modo **Permissive** (`setenforce 0`).
3. Reproducir el fallo y revisar logs AVC.
4. Corregir contexto o booleano según el log.
5. Volver a **Enforcing** (`setenforce 1`).

**Herramientas:** `sestatus`, `getenforce`, `setenforce`, `getsebool`, `setsebool`, `ls -Z`, logs de auditoría.

---

## 6. Firewall e iptables

### ¿Por qué firewall host-based?

- El firewall de perímetro no protege amenazas **internas**.
- Más simple de configurar que un firewall corporativo.
- Se puede ajustar a un único conjunto de servicios.

### iptables

- Integrado en el **kernel** de Linux (no es un servicio que se cae).
- Tres tipos de reglas: **MANGLE**, **NAT**, **FILTER**.
- Cadenas FILTER: **INPUT**, **OUTPUT**, **FORWARD**.

### Medida ante intentos SSH no autorizados

**Configurar firewall** (iptables) — no eliminar SSH, no borrar usuarios, no desactivar SELinux.

```bash
# Ejemplo: bloquear puerto 22 excepto IPs autorizadas
iptables -A INPUT -p tcp --dport 22 -j DROP
iptables -A INPUT -s IP_AUTORIZADA -p tcp --dport 22 -j ACCEPT
```

### Herramientas de depuración

- **IPTRAF** — tráfico en tiempo real
- **NMAP** — escaneo de puertos desde otra máquina

---

## 7. Sistema de archivos y montaje

### Ciclo de vida de un disco nuevo

1. Crear particiones → `fdisk` / `parted`
2. Crear filesystem → `mkfs.ext4`
3. Montar → `mount`
4. Persistencia → `/etc/fstab`

### /etc/fstab — montaje automático al iniciar

Formato de cada línea:
```
dispositivo  punto_montaje  tipo  opciones  dump  pass
```

Ejemplo:
```
/dev/md0  /mnt/datos  ext4  defaults  0  1
/dev/hda9 /home       ext3  defaults  0  2
```

**Opciones comunes:** `rw`, `ro`, `auto`/`noauto`, `defaults`, `user`, `usrquota`, `grpquota`

- Campo **pass**: `0` = no chequear; `1` = raíz; `2` = resto (fsck al arrancar)

### Comandos útiles

```bash
mount /home              # monta entrada de fstab
mount -a                 # monta todo lo de fstab
umount /mnt/datos
df -h                    # espacio usado/disponible
du -sh /ruta             # espacio por directorio
fsck -f /dev/sda1        # verificar/reparar filesystem
lsblk                    # dispositivos de almacenamiento
```

### Swap (memoria de intercambio)

- Memoria virtual en disco (más lenta que RAM).
- Crear: `mkswap /dev/sdb12` → activar: `swapon /dev/sdb12` → persistir en `/etc/fstab`.
- Ampliar con LVM: `swapoff` → `lvextend` → `swapon`.

---

## 8. Administración de usuarios y sudo

### Superusuario (root)

- UID **0** — puede realizar cualquier operación.
- Evitar login directo como root (especialmente por SSH).
- Forma segura: ingresar como usuario común → `su` o `sudo` → `exit`.

### sudo

- Archivo de configuración: `/etc/sudoers` (editar con **`visudo`**).
- Comandos con **ruta completa** para evitar suplantación.
- Comandos ejecutados vía sudo se registran en **syslog**.

**Ventajas de sudo:**
- Mejor contabilidad y registro
- Operadores sin privilegios ilimitados
- Pocas personas conocen la contraseña de root
- Se pueden revocar privilegios sin cambiar password de root
- Lista restringida de usuarios con privilegios

**Riesgos:**
- `sudo csh` o `sudo su` evitan el registro — **no habilitar**.

### Política de seguridad para administradores (resumen)

| Área | Práctica recomendada |
|------|---------------------|
| sudo | Privilegios mínimos por usuario/comando en sudoers |
| root | Acceso directo deshabilitado; uso puntual |
| Accesos | UGO + ACL + SELinux Enforcing |
| Firewall | iptables filtrando SSH y servicios |
| Monitoreo | Logs syslog, mdadm --monitor, auditoría sudo |
| Respaldos | Independientes del RAID, verificados periódicamente |

---

*Fuente: Sistemas Operativos II — Tema 2, Tema 3, Tema 4 (UACA)*
