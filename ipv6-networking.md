# Redes IPv6 - Guía Rápida

> Apuntes del curso de Telemática sobre configuración y verificación de IPv6 en routers Cisco.

---

## 1. Habilitar enrutamiento IPv6

Antes de configurar protocolos dinámicos, activar el enrutamiento IPv6 global:

```
Router(config)# ipv6 unicast-routing
```

---

## 2. Verificación de Estados

| Comando | Uso |
|---------|-----|
| `show ipv6 interface brief` | Estado Up/Down de interfaces IPv6 y direcciones asignadas. |
| `show ipv6 route` | Tabla de enrutamiento IPv6 (conectadas, estáticas y dinámicas). |
| `show ipv6 route rip` | Solo rutas aprendidas por RIPng. |
| `show ipv6 route eigrp` | Solo rutas aprendidas por EIGRP. |
| `show ipv6 protocols` | Protocolos activos, interfaces participantes y redistribución. |
| `show ipv6 rip` | Estado y configuración del proceso RIPng. |
| `show ipv6 eigrp neighbors` | Vecinos EIGRP para IPv6. |
| `show ipv6 eigrp interface` | Interfaces que participan en EIGRP y cantidad de vecinos. |
| `show ipv6 ospf neighbor` | Vecinos OSPFv3. |
| `show ipv6 ospf interface` | Interfaces que participan en OSPFv3 y su área. |
| `show running-config` | Configuración actual del dispositivo. |

> En modo `config` o `config-if`, anteponer `do` para ejecutar comandos `show`: `do show ipv6 route`.

**Códigos en la tabla de rutas:** `C` = Connected · `L` = Local · `S` = Static · `R` = RIPng · `D` = EIGRP · `EX` = EIGRP external (redistribuida) · `O` = OSPFv3

---

## 3. Asignar Dirección IPv6 a una Interfaz

```
Router(config)# interface <tipo>/<num>
Router(config-if)# ipv6 address <prefijo>/<longitud>
Router(config-if)# no shutdown
Router(config-if)# do wr
```

> El comando correcto es `ipv6 address` (abreviado `ipv6 add`). Invertir el orden (`add ipv6`) da error.

**Ejemplo:**

```
Router(config)# interface FastEthernet0/0
Router(config-if)# ipv6 add 2004:CAFE:ABCD::1/64
Router(config-if)# no shutdown

Router(config)# int s0/0/0
Router(config-if)# ipv6 add 2003:CAFE:ABCD::2/64
Router(config-if)# no shutdown
```

**Eliminar una dirección IPv6 de una interfaz:**

```
Router(config)# int <tipo>/<num>
Router(config-if)# no ipv6 address <prefijo>/<longitud>
```

> Para eliminar **todas** las direcciones IPv6 de una interfaz: `no ipv6 enable` seguido de `no ipv6 address` (sin parámetros).

**Interfaz serial (enlace punto a punto):**

```
Router(config)# interface Serial0/1/0
Router(config-if)# ipv6 address <prefijo>::<n>/64
Router(config-if)# no shutdown
Router(config-if)# clock rate 2000000
```

> `clock rate` solo en el lado **DCE** del cable serial (el que tiene el ícono de reloj en Packet Tracer).

---

## 4. Router-on-a-Stick (subinterfaces y VLANs)

Cuando un router atiende varias VLANs por un solo puerto físico, **no se asigna IP en la interfaz física**. Las direcciones van en las **subinterfaces** con `encapsulation dot1Q`.

```
Router(config)# interface FastEthernet0/0
Router(config-if)# no ip address
Router(config-if)# no shutdown

Router(config)# interface FastEthernet0/0.2
Router(config-if)# encapsulation dot1Q 2
Router(config-if)# ipv6 address <prefijo-vlan2>::1/64
Router(config-if)# no shutdown

Router(config)# interface FastEthernet0/0.3
Router(config-if)# encapsulation dot1Q 3
Router(config-if)# ipv6 address <prefijo-vlan3>::1/64
Router(config-if)# no shutdown
```

| Interfaz | ¿Necesita IP? | Función |
|----------|---------------|---------|
| `Fa0/0` (física) | **No** | Enlace físico/trunk; transporta tráfico etiquetado |
| `Fa0/0.X` (subinterfaz) | **Sí** | Gateway de cada VLAN |

> Los protocolos dinámicos (EIGRP, OSPF, RIP) se habilitan en las **subinterfaces**, no en la interfaz física.

---

## 5. Configuración de Switch (VLANs y trunk)

**Puerto de acceso (PC o router en una VLAN):**

```
Switch(config)# interface FastEthernet0/2
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 2
Switch(config-if)# no shutdown
```

**Puerto trunk (hacia router con subinterfaces):**

```
Switch(config)# interface FastEthernet0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# no shutdown
```

**Verificación en switch:**

```
Switch# show vlan brief
Switch# show interfaces trunk
```

---

## 6. Configuración de PCs (Packet Tracer)

En **Desktop → IP Configuration → IPv6 → Static**:

| Campo | Valor |
|-------|-------|
| IPv6 Address | `<prefijo>::<host>/64` |
| Default Gateway | IP del router en esa subred (normalmente `::1`) |

**Prueba de conectividad desde PC:**

```
ping <ipv6-del-destino>
```

---

## 7. Habilitar RIPng (RIP para IPv6)

A diferencia de RIPv2, en RIPng **no se usa `network`**: se habilita directamente en cada interfaz.

```
Router(config)# int <tipo>/<num>
Router(config-if)# ipv6 rip <nombre-proceso> enable
```

**Ejemplo:**

```
Router(config)# int f0/0
Router(config-if)# ipv6 rip 1 enable

Router(config)# int s0/0/0
Router(config-if)# ipv6 rip 1 enable
```

**Eliminar el proceso RIP:**

```
Router(config)# no ipv6 router rip <nombre-proceso>
```

---

## 8. Habilitar EIGRP para IPv6

EIGRP for IPv6 requiere **tres pasos**: crear el proceso, activarlo con `no shutdown` y habilitarlo en cada interfaz.

```
Router(config)# ipv6 router eigrp <AS>
Router(config-rtr)# eigrp router-id <X.X.X.X>
Router(config-rtr)# no shutdown

Router(config)# int <tipo>/<num>
Router(config-if)# ipv6 eigrp <AS>
```

> El `router-id` debe ser **único por router** (formato IPv4, ej. `1.1.1.1`, `2.2.2.2`).
> El número de AS debe ser **el mismo en todos los routers** que formarán vecindad.

**Ejemplo:**

```
Router(config)# ipv6 router eigrp 100
Router(config-rtr)# eigrp router-id 1.1.1.1
Router(config-rtr)# no shutdown

Router(config)# int fa0/0.2
Router(config-if)# ipv6 eigrp 100
Router(config)# int fa0/1
Router(config-if)# ipv6 eigrp 100
Router(config)# int s0/1/1
Router(config-if)# ipv6 eigrp 100
```

**Confirmación de vecindad establecida:**

```
%DUAL-5-NBRCHANGE: IPv6-EIGRP 100: Neighbor FE80::... (Serial0/1/1) is up: new adjacency
```

**Ver router-id configurado:**

```
Router# show ipv6 protocols
Router# show running-config | section eigrp
```

**Eliminar el proceso EIGRP:**

```
Router(config)# no ipv6 router eigrp <AS>
```

---

## 9. Habilitar OSPFv3 (OSPF para IPv6)

OSPFv3 requiere **tres pasos**: crear el proceso, asignar `router-id`, y habilitarlo en cada interfaz indicando el área.

```
Router(config)# ipv6 router ospf <process-id>
Router(config-rtr)# router-id <X.X.X.X>

Router(config)# int <tipo>/<num>
Router(config-if)# ipv6 ospf <process-id> area <area>
```

> **`router-id` obligatorio** si el router no tiene IPv4 configuradas:
>
> ```
> %OSPFv3-4-NORTRID: OSPFv3 process 10 could not pick a router-id, please configure manually
> ```
>
> El área **no se declara en el modo router** (`ipv6 router ospf 10 area 1` → ❌). Se asigna en cada **interfaz**.

**Ejemplo:**

```
Router(config)# ipv6 router ospf 10
Router(config-rtr)# router-id 1.1.1.1

Router(config)# int fastEthernet0/1
Router(config-if)# ipv6 ospf 10 area 1

Router(config)# int s0/1/0
Router(config-if)# ipv6 ospf 10 area 1
```

**Sacar una interfaz de OSPFv3 sin eliminar el proceso:**

```
Router(config-if)# no ipv6 ospf <process-id> area <area>
```

**Eliminar el proceso OSPF:**

```
Router(config)# no ipv6 router ospf <process-id>
```

### Diferencias entre los 3 protocolos (resumen)

| Protocolo | Identificador | ¿Necesita `router-id`? | ¿Dónde se declara el área/AS? |
|-----------|---------------|------------------------|-------------------------------|
| RIPng     | Nombre de proceso (ej. `1`) | No | En la interfaz: `ipv6 rip <id> enable` |
| EIGRPv6   | AS (igual en todos los vecinos) | Sí (`eigrp router-id`) + `no shutdown` | En la interfaz: `ipv6 eigrp <AS>` |
| OSPFv3    | Process-id (local al router) | Sí (`router-id`, obligatorio sin IPv4) | En la interfaz: `ipv6 ospf <id> area <num>` |

---

## 10. Rutas estáticas IPv6

Cuando la redistribución no propaga rutas (común en Packet Tracer) o se necesita un camino fijo:

```
Router(config)# ipv6 route <prefijo>/<longitud> <next-hop-ipv6>
```

**Ejemplo — ruta a una red remota vía gateway:**

```
Router(config)# ipv6 route 2001:ABCD:AAAA::/64 2001:ABCD:3333::1
```

**Ejemplo — ruta por interfaz de salida:**

```
Router(config)# ipv6 route 2001:ABCD:AAAA::/64 Serial0/1/1
```

**Ruta por defecto IPv6:**

```
Router(config)# ipv6 route ::/0 <next-hop-ipv6>
```

**Ver rutas estáticas:**

```
Router# show ipv6 route static
```

---

## 11. Redistribución entre protocolos

La redistribución se configura en el **router frontera** (border router) que participa en ambos protocolos. Cada protocolo redistribuye al otro en su modo `ipv6 router <protocolo>`.

### RIP ↔ EIGRP

```
Router(config)# ipv6 unicast-routing

! Interfaces hacia cada dominio
Router(config)# interface Serial0/1/0
Router(config-if)# ipv6 address <prefijo-rip>::2/64
Router(config-if)# ipv6 rip 1 enable
Router(config-if)# no shutdown

Router(config)# interface Serial0/1/1
Router(config-if)# ipv6 address <prefijo-eigrp>::1/64
Router(config-if)# ipv6 eigrp 100
Router(config-if)# no shutdown

! Proceso EIGRP — redistribuye rutas RIP
Router(config)# ipv6 router eigrp 100
Router(config-rtr)# eigrp router-id 3.3.3.3
Router(config-rtr)# no shutdown
Router(config-rtr)# redistribute rip 1
Router(config-rtr)# redistribute rip 1 metric 10000 100 255 0 1500

! Proceso RIP — redistribuye rutas EIGRP
Router(config)# ipv6 router rip 1
Router(config-rtr)# redistribute eigrp 100
```

> Si las rutas no aparecen en los routers de borde, agregar **métrica explícita** en `redistribute` o usar **rutas estáticas** (sección 10).

**Verificación:**

```
Router# show ipv6 protocols
Router# show ipv6 route
Router# show ipv6 eigrp neighbors
```

En `show ipv6 protocols` debe verse `Redistributing:` en ambos protocolos. En la tabla de rutas: `EX` (EIGRP external) y `R` (RIP).

---

### OSPF ↔ EIGRP

```
Router(config)# ipv6 unicast-routing

! Interfaces hacia cada dominio
Router(config)# interface Serial0/1/0
Router(config-if)# ipv6 address <prefijo-ospf>::1/64
Router(config-if)# ipv6 ospf 10 area 1
Router(config-if)# no shutdown

Router(config)# interface Serial0/1/1
Router(config-if)# ipv6 address <prefijo-eigrp>::1/64
Router(config-if)# ipv6 eigrp 100
Router(config-if)# no shutdown

! Proceso EIGRP — redistribuye rutas OSPF
Router(config)# ipv6 router eigrp 100
Router(config-rtr)# eigrp router-id 3.3.3.3
Router(config-rtr)# no shutdown
Router(config-rtr)# redistribute ospf 10
Router(config-rtr)# redistribute ospf 10 metric 10000 100 255 0 1500

! Proceso OSPF — redistribuye rutas EIGRP
Router(config)# ipv6 router ospf 10
Router(config-rtr)# router-id 3.3.3.3
Router(config-rtr)# redistribute eigrp 100
```

---

### OSPF ↔ RIP

```
Router(config)# ipv6 unicast-routing

! Interfaces hacia cada dominio
Router(config)# interface Serial0/1/0
Router(config-if)# ipv6 address <prefijo-rip>::2/64
Router(config-if)# ipv6 rip 1 enable
Router(config-if)# no shutdown

Router(config)# interface Serial0/1/1
Router(config-if)# ipv6 address <prefijo-ospf>::1/64
Router(config-if)# ipv6 ospf 10 area 1
Router(config-if)# no shutdown

! Proceso OSPF — redistribuye rutas RIP
Router(config)# ipv6 router ospf 10
Router(config-rtr)# router-id 3.3.3.3
Router(config-rtr)# redistribute rip 1

! Proceso RIP — redistribuye rutas OSPF
Router(config)# ipv6 router rip 1
Router(config-rtr)# redistribute ospf 10
```

---

### Tabla resumen de redistribución

| Desde → Hacia | Comando en el proceso destino |
|---------------|-------------------------------|
| RIP → EIGRP | `ipv6 router eigrp <AS>` → `redistribute rip <id>` |
| EIGRP → RIP | `ipv6 router rip <id>` → `redistribute eigrp <AS>` |
| OSPF → EIGRP | `ipv6 router eigrp <AS>` → `redistribute ospf <id>` |
| EIGRP → OSPF | `ipv6 router ospf <id>` → `redistribute eigrp <AS>` |
| RIP → OSPF | `ipv6 router ospf <id>` → `redistribute rip <id>` |
| OSPF → RIP | `ipv6 router rip <id>` → `redistribute ospf <id>` |

---

## 12. Resetear routers y switches

### Packet Tracer (interfaz gráfica)

1. Apagar el dispositivo (pestaña **Physical**).
2. Pestaña **Config → Settings** → **Delete** en **Startup Config**.
3. Encender de nuevo.

### CLI (router o switch)

```
Router# enable
Router# erase startup-config
Router# reload
```

Confirmar con `yes`. Al reiniciar, responder `no` al asistente de configuración inicial.

**Equivalente:**

```
Router# write erase
Router# reload
```

---

## 13. Comandos útiles

| Comando | Uso |
|---------|-----|
| `enable` | Entrar en modo privilegiado. |
| `configure terminal` | Entrar en modo configuración global. |
| `int <tipo>/<num>` | Entrar en modo configuración de interfaz. |
| `no shutdown` | Activar interfaz. |
| `end` | Salir al modo privilegiado. |
| `write memory` / `do wr` | Guardar configuración en NVRAM. |
| `show running-config` | Ver configuración activa. |
| `ping <ipv6>` | Probar conectividad. |

---

## 14. Diagnóstico rápido de fallos

| Síntoma | Causa probable | Qué revisar |
|---------|----------------|-------------|
| PC no llega al gateway (`::1`) | IP, gateway o VLAN mal configurados | IP del PC, `show vlan brief`, subinterfaces del router |
| Router no forma vecindad EIGRP | AS distinto, falta `no shutdown`, interfaz down | `show ipv6 eigrp neighbors`, `show ipv6 interface brief` |
| EIGRP en subinterfaces no anuncia redes | EIGRP en interfaz física en vez de subinterfaz | `show ipv6 protocols` — mover `ipv6 eigrp` a `.2`, `.3` |
| Router frontera ve rutas pero otros no | Redistribución incompleta | `show ipv6 route` en routers de borde; agregar métrica o rutas estáticas |
| Enlace serial down | Falta `no shutdown` o `clock rate` | `show ipv6 interface brief` |
| Switch con VLANs incorrectas | Puertos access/trunk invertidos | `show vlan brief`, `show interfaces trunk` |

**Orden de prueba recomendado:**

1. `ping` al gateway local desde el PC.
2. `ping` entre routers vecinos directos.
3. `show ipv6 route` en el router frontera.
4. `ping` entre PCs de distintos dominios.

---

> Esta guía cubre configuración básica, VLANs, protocolos dinámicos, redistribución y diagnóstico IPv6 en Cisco IOS / Packet Tracer.
