# Cluster Proxmox VE — 3× Dell PowerEdge R720

Instructivo paso a paso para montar un cluster de **3 nodos** con Dell PowerEdge R720
y la **última versión estable de Proxmox VE (serie 9.x)**.

> **Resumen del objetivo**: 3 servidores idénticos formando un cluster con quórum
> nativo (3 votos), almacenamiento compartido con **Ceph** (hiperconvergente) y
> **Alta Disponibilidad (HA)** para que las VMs migren solas si cae un nodo.

---

## 0. Antes de empezar — planificación

### 0.1 Inventario recomendado por nodo (R720)

| Componente | Recomendación |
|---|---|
| CPU | 2× Xeon E5-2600 v1/v2 (los 3 nodos, misma familia para live-migration) |
| RAM | 128 GB+ (mínimo 64 GB si vas a usar Ceph) |
| Discos SO | 2× SSD/HDD en espejo (ZFS RAID1) solo para el hipervisor |
| Discos Ceph | 2–6 discos **dedicados** por nodo (idealmente SSD/NVMe u OSD por disco) |
| Red | Dual/Quad 1GbE (mgmt/corosync) + **2× 10GbE dedicados para Ceph** |
| Controladora | PERC H710/H710P (ver nota HBA abajo) |
| iDRAC | iDRAC 7 Enterprise (acceso remoto y consola virtual) |

### 0.2 Plan de red (ejemplo — ajustalo a tu LAN)

Separá el tráfico. Como mínimo dos redes lógicas; lo ideal, tres.

| Red | Uso | Subred ejemplo |
|---|---|---|
| **Management / VMs** | Interfaz web, tráfico de VMs | `192.168.10.0/24` |
| **Corosync** (cluster) | Latido del cluster (baja latencia) | `10.10.10.0/24` |
| **Ceph** (storage) | Replicación de datos, 10GbE | `10.10.20.0/24` |

Direcciones de ejemplo usadas en esta guía:

| Nodo | Hostname | IP Mgmt | IP Corosync | IP Ceph |
|---|---|---|---|---|
| 1 | `pve1` | 192.168.10.11 | 10.10.10.11 | 10.10.20.11 |
| 2 | `pve2` | 192.168.10.12 | 10.10.10.12 | 10.10.20.12 |
| 3 | `pve3` | 192.168.10.13 | 10.10.10.13 | 10.10.20.13 |

> **Importante**: definí hostnames y DNS/`/etc/hosts` ANTES de crear el cluster.
> Cambiar el hostname de un nodo una vez unido al cluster es problemático.

---

## 1. Preparación del hardware (los 3 servidores)

### 1.1 Actualizar firmware (recomendado)
Desde iDRAC o con **Dell Lifecycle Controller** (F10 al arrancar), actualizá:
BIOS, iDRAC, firmware de PERC y de las NICs. Firmware viejo del R720 da problemas
de estabilidad y de rendimiento con NVMe/SSD.

### 1.2 Configuración de BIOS (F2 → System BIOS)
- **Virtualization Technology**: `Enabled` (Intel VT-x).
- **VT for Direct I/O (VT-d / IOMMU)**: `Enabled` (necesario para passthrough PCI).
- **Boot Mode**: `UEFI` (recomendado) — mantené el mismo modo en los 3 nodos.
- **System Profile**: `Performance` (evita throttling de CPU).
- **Power Management**: `Maximum Performance`.

### 1.3 Controladora PERC H710/H710P — clave para Ceph/ZFS
La H710 **no tiene modo HBA/IT nativo** real. Opciones:

- **Para los discos del SO**: creá un **RAID1** virtual con 2 discos → ahí instalás Proxmox.
- **Para discos de Ceph/ZFS**: Ceph y ZFS quieren acceso **directo** al disco (sin RAID).
  Como la H710 no hace passthrough puro, la práctica habitual es crear un
  **RAID0 de un solo disco por cada disco** (Non-RAID / cada disco como VD independiente).
  Deshabilitá la caché de escritura del controlador para esos VD.
  - *Alternativa recomendada si vas en serio con Ceph*: reemplazar/flashear a una
    **HBA330 / H310 en modo IT** para tener passthrough real de discos.

> Regla de oro: **nunca** pongas discos de Ceph/ZFS detrás de un RAID de hardware
> con caché con batería activa — corrompe la lógica de replicación y el scrubbing.

### 1.4 iDRAC
Configurá una IP en el puerto iDRAC dedicado. Te va a servir para:
- Montar la ISO de Proxmox de forma remota (Virtual Media).
- Consola remota (Virtual Console) durante la instalación.
- Encender/apagar/reiniciar nodos para probar HA.

---

## 2. Descargar la última versión de Proxmox VE

1. Entrá a **https://www.proxmox.com/downloads** → *Proxmox VE ISO Installer*.
2. Descargá la última ISO estable (serie **9.x**, basada en Debian 13 “Trixie”).
3. **Verificá el checksum SHA256** que publica Proxmox junto a la ISO.

```bash
sha256sum proxmox-ve_9.x.iso
# Comparar con el valor publicado en la web oficial
```

Formas de bootear la ISO en el R720:
- **iDRAC → Virtual Media** (montar la ISO por red, la más cómoda). O
- Pendrive booteable creado con `dd` o **balenaEtcher / Rufus (modo DD)**.

```bash
# Ejemplo creación de USB en Linux (¡cuidado con el /dev/sdX correcto!)
sudo dd if=proxmox-ve_9.x.iso of=/dev/sdX bs=1M status=progress oflag=direct
sync
```

---

## 3. Instalar Proxmox VE en cada nodo

Repetí esto en `pve1`, `pve2` y `pve3`.

1. Booteá desde la ISO → elegí **Install Proxmox VE (Graphical)**.
2. Aceptá la licencia (EULA).
3. **Target disk**: elegí el disco/VD del SO. Click en **Options** para elegir
   filesystem:
   - **`zfs (RAID1)`** si tenés 2 discos para el SO (recomendado: te da snapshots y
     resiliencia del hipervisor).
   - `ext4`/`xfs` si es un solo disco.
   - **No** uses aquí los discos que vas a dedicar a Ceph.
4. **Location & Time Zone**: país, zona horaria, teclado.
5. **Password + Email**: contraseña de root y un email real (para alertas).
6. **Management network**:
   - Interfaz de administración (ej. la primera NIC 1GbE).
   - **Hostname (FQDN)**: `pve1.midominio.local` (¡distinto en cada nodo!).
   - IP/máscara/gateway/DNS de la red de management (ver tabla 0.2).
7. Revisá el resumen → **Install**. Al terminar, reiniciá y quitá la ISO.

Accedé a la interfaz web de cada nodo:
```
https://192.168.10.11:8006
```
(usuario `root`, realm **Linux PAM**).

---

## 4. Configuración post-instalación (los 3 nodos)

### 4.1 Repositorios: quitar el Enterprise, activar el No-Subscription
Sin suscripción, hay que apuntar al repo *no-subscription* o `apt update` falla.
En Proxmox VE 9 los repos usan el formato **deb822** (`.sources`).

```bash
# Deshabilitar repos enterprise (PVE y Ceph)
# Editá y comentá/eliminá las líneas Enterprise:
nano /etc/apt/sources.list.d/pve-enterprise.sources
nano /etc/apt/sources.list.d/ceph.sources
```

Crear el repo **no-subscription** de PVE:
```bash
cat > /etc/apt/sources.list.d/pve-no-subscription.sources <<'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
```

Y el repo **no-subscription de Ceph** (elegí el release que instale Proxmox, ej. `squid`):
```bash
cat > /etc/apt/sources.list.d/ceph.sources <<'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/ceph-squid
Suites: trixie
Components: no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
```

> Nota: el nombre del *suite* (`trixie`) y del release de Ceph pueden variar según
> la versión exacta que descargues. Verificá los archivos `.sources` que ya crea el
> instalador y respetá esos nombres.

### 4.2 Actualizar el sistema
```bash
apt update && apt full-upgrade -y
reboot
```

### 4.3 Resolución de nombres — `/etc/hosts` en los 3 nodos
Cada nodo tiene que resolver a los otros dos. Editá `/etc/hosts` en cada uno:
```
127.0.0.1       localhost
192.168.10.11   pve1.midominio.local pve1
192.168.10.12   pve2.midominio.local pve2
192.168.10.13   pve3.midominio.local pve3
```
Verificá: `ping pve2`, `ping pve3` desde `pve1`, etc.

### 4.4 Hora sincronizada (crítico para el cluster)
Corosync y Ceph son sensibles al reloj. Proxmox usa `chrony`/`systemd-timesyncd`:
```bash
timedatectl
timedatectl set-ntp true
```

### 4.5 (Opcional) Configurar las redes separadas
En **Datacenter → Nodo → System → Network**, creá los bridges/interfaces para
Corosync (10.10.10.x) y Ceph (10.10.20.x) sobre las NICs correspondientes.
Aplicá los cambios. Idealmente Corosync y Ceph van en NICs físicas distintas.

---

## 5. Crear el cluster

### 5.1 En el nodo 1 (`pve1`) — crear el cluster
Interfaz web: **Datacenter → Cluster → Create Cluster**.
- **Cluster Name**: `cluster-r720` (sin espacios).
- **Link 0**: elegí la IP de la red **Corosync** (`10.10.10.11`).
- (Recomendado) **Link 1**: la IP de management como red de respaldo del latido.

Por CLI sería:
```bash
pvecm create cluster-r720 --link0 10.10.10.11
```

Verificar:
```bash
pvecm status
```

### 5.2 Unir nodo 2 y nodo 3
Necesitás la **Join Information** de `pve1`:
**Datacenter → Cluster → Join Information → Copy**.

En `pve2` y `pve3`: **Datacenter → Cluster → Join Cluster** → pegá la info,
poné la contraseña de root de `pve1` y elegí la IP de Corosync local para Link 0.

Por CLI (desde pve2/pve3):
```bash
pvecm add 10.10.10.11 --link0 10.10.10.12   # en pve2 (usa su propia IP corosync)
```

### 5.3 Verificar el cluster (desde cualquier nodo)
```bash
pvecm status      # debe mostrar 3 nodos y Quorum: OK (3 votos, esperados 3)
pvecm nodes
```
Con 3 nodos tenés quórum tolerante a la caída de **1 nodo** (2 de 3 = mayoría).
No hace falta QDevice con número impar de nodos.

---

## 6. Almacenamiento compartido con Ceph (hiperconvergente)

Ceph replica los datos entre los 3 nodos → habilita HA y live-migration reales.

### 6.1 Instalar Ceph en los 3 nodos
**Datacenter → Nodo → Ceph** → *Install Ceph* (elegí el release ofrecido, ej. `squid`).
Repetí en los 3 nodos. Por CLI:
```bash
pveceph install --repository no-subscription
```

### 6.2 Configuración inicial (una vez, en pve1)
En **Ceph → Configuration**:
- **Public Network**: `10.10.20.0/24` (red Ceph).
- **Cluster Network**: `10.10.20.0/24` (o una red aparte si tenés otra 10GbE).

### 6.3 Crear los Monitors y Managers
- **Ceph → Monitor**: creá un **MON** en cada nodo (3 en total → tolera 1 caída).
- Creá también un **MGR** en cada nodo (al menos 2).

### 6.4 Crear los OSDs (discos de datos)
Por cada disco dedicado a Ceph en cada nodo:
**Ceph → OSD → Create: OSD** → elegí el disco.
- Si tenés SSD/NVMe pequeños, podés usarlos como **DB/WAL** para OSDs de HDD.
- Objetivo mínimo sensato: varios OSDs distribuidos parejo entre los 3 nodos.

Verificá salud:
```bash
ceph -s          # HEALTH_OK cuando terminó el balanceo
ceph osd tree
```

### 6.5 Crear el Pool y la Storage RBD
**Ceph → Pools → Create**:
- **Size = 3**, **Min Size = 2** (3 copias; sigue operando con 2 disponibles).
- **PG Autoscale = on**.
Al crear el pool, Proxmox agrega automáticamente una storage **RBD** al datacenter,
compartida por los 3 nodos → ahí van los discos de las VMs.

> **Alternativas a Ceph**: si no querés hiperconvergencia, podés usar
> **NFS** o **iSCSI** desde una SAN/NAS externa, o **ZFS con replicación**
> (`pvesr`, replicación asíncrona nodo-a-nodo, no es storage compartido real).
> Para HA automática con failover instantáneo, Ceph es la opción más robusta.

### 6.6 (Opcional) CephFS para ISOs / backups compartidos
**Ceph → CephFS → Create** te da un filesystem compartido para plantillas, ISOs y
snippets accesible desde los 3 nodos.

---

## 7. Alta Disponibilidad (HA)

Con el cluster + storage compartido (Ceph), configurá HA para failover automático.

### 7.1 (Recomendado) Grupos HA
**Datacenter → HA → Groups → Create**: agrupá los 3 nodos y opcionalmente asigná
prioridades (dónde preferís que corra cada VM).

### 7.2 Agregar VMs/CTs a HA
**Datacenter → HA → Resources → Add** → elegí la VM/CT y el grupo.
Ante la caída de un nodo, el **HA Manager** reinicia esas VMs en otro nodo con quórum.

### 7.3 Fencing / Watchdog
Proxmox usa un **watchdog por software** por defecto para el fencing (aísla un nodo
colgado). Para producción crítica, considerá el **watchdog por hardware iTCO** del
R720 o fencing vía iDRAC/IPMI. Verificá:
```bash
ha-manager status
```

---

## 8. Verificación final

```bash
pvecm status            # 3 nodos, Quorum OK
ceph -s                 # HEALTH_OK
ha-manager status       # servicio HA activo
```

Pruebas recomendadas:
1. **Live migration**: mové una VM de `pve1` a `pve2` sin apagarla.
2. **Test de HA**: apagá `pve3` desde iDRAC → las VMs HA deben reiniciar en otro nodo.
3. **Test de Ceph**: apagá un nodo → `ceph -s` debe seguir `HEALTH_WARN`/operativo
   (degradado pero funcionando); al volver, se re-balancea solo.

---

## 9. Recomendaciones de producción

- **Backups**: instalá **Proxmox Backup Server** (idealmente en otra máquina/nodo
  físico separado) y programá backups periódicos de las VMs.
- **Monitoreo**: activá alertas por email; integrá métricas (InfluxDB/Graphana) desde
  **Datacenter → Metric Server**.
- **Actualizaciones**: actualizá **un nodo a la vez**, migrando sus VMs antes
  (rolling upgrade). Nunca los 3 a la vez.
- **UPS**: los 3 nodos + switches en UPS; configurá apagado ordenado.
- **Red redundante**: bonding (LACP) en las NICs de management y Ceph si el switch
  lo soporta.
- **No mezcles** discos de RAID de hardware con OSDs de Ceph.
- **Documentá** IPs, credenciales de iDRAC y el mapa de discos/OSDs.

---

## Referencias oficiales

- Proxmox VE Administration Guide: https://pve.proxmox.com/pve-docs/
- Cluster Manager (pvecm): https://pve.proxmox.com/wiki/Cluster_Manager
- Deploy Hyper-Converged Ceph: https://pve.proxmox.com/wiki/Deploy_Hyper-Converged_Ceph_Cluster
- High Availability: https://pve.proxmox.com/wiki/High_Availability
- Descargas + checksums: https://www.proxmox.com/downloads
