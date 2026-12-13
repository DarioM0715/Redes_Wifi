# AndesNet — Guía paso a paso para construir la red en Cisco Packet Tracer

**Trabajo final de Redes · Caso: medios inalámbricos, WiFi 4 → WiFi 7, bandas y antenas, radioenlaces de microondas, satélites GEO y LEO.**

Esta guía está escrita para alguien que **nunca ha usado Packet Tracer**. No supone ningún conocimiento previo de la herramienta: cada clic, cada cable y cada comando están indicados. Si sigues las fases en orden y cumples los **puntos de control**, al final tendrás la red completa funcionando y lista para entregar.

---

## Índice

1. [Qué vas a construir](#1-qué-vas-a-construir)
2. [Antes de empezar: lo mínimo de Packet Tracer](#2-antes-de-empezar-lo-mínimo-de-packet-tracer)
3. [Fase 0 — Preparar el archivo](#fase-0--preparar-el-archivo)
4. [Fase 1 — Colocar los 18 equipos](#fase-1--colocar-los-18-equipos)
5. [Fase 2 — Cablear](#fase-2--cablear)
6. [Fase 3 — Configurar los switches](#fase-3--configurar-los-switches)
7. [Fase 4 — Configurar los routers](#fase-4--configurar-los-routers)
8. [Fase 5 — Configurar el servidor SRV-01](#fase-5--configurar-el-servidor-srv-01)
9. [Fase 6 — Configurar el WiFi (APs y clientes)](#fase-6--configurar-el-wifi-aps-y-clientes)
10. [Fase 7 — Configurar los equipos finales](#fase-7--configurar-los-equipos-finales)
11. [Fase 8 — Verificación integral](#fase-8--verificación-integral)
12. [Fase 9 — Guardar y entregar](#fase-9--guardar-y-entregar)
13. [Anexo A — Solución de problemas](#anexo-a--solución-de-problemas)
14. [Anexo B — Controlador WLC (opcional)](#anexo-b--controlador-wlc-opcional)
15. [Anexo C — Comandos de verificación](#anexo-c--comandos-de-verificación)
16. [Anexo D — Resumen de direccionamiento y credenciales](#anexo-d--resumen-de-direccionamiento-y-credenciales)

---

## 1. Qué vas a construir

Una red corporativa llamada **AndesNet** con tres sedes:

| Sede | Cómo se conecta | Equipos principales |
|---|---|---|
| **Sede central** (Quito) | LAN cableada + WiFi + salida a Internet | R-CORE, SW-CORE, SW-A1, SW-A2, AP-N1, AP-AC1, SRV-01 y usuarios |
| **Sucursal** (Guayaquil) | **Radioenlace de microondas** (punto a punto) | R-B, SW-B, PC-B1 |
| **Sitio remoto** (Amazonía) | **Enlace satelital GEO/LEO** | SAT-GEO, R-REM, LAP-REM |

Y una **nube de Internet** (ISP) para probar la salida a Internet y el NAT.

Al terminar, la red debe:

- Tener **18 equipos** y **15 enlaces de cable** (más 2 enlaces inalámbricos).
- Tener **5 VLAN** en la sede central y **2 VLAN** en la sucursal.
- Enrutar entre sedes con **OSPF**.
- Dar salida a Internet con **NAT/PAT**.
- Bloquear a los invitados WiFi hacia la red interna con **ACL**.
- Entregar **IP por DHCP**, resolver **DNS** y servir **HTTP/HTTPS** desde `SRV-01`.
- Tener **WiFi 4 (2.4 GHz)** y **WiFi 5 (5 GHz)** con WPA2-PSK.
- Estar protegida con **port-security** y **SSH**.

> ⚠️ **Aviso importante sobre Packet Tracer:** PT 9.0.1 **no** tiene WiFi 6/7 ni antenas reales ni satélites. Lo máximo que permite es **802.11ac (WiFi 5)**. Por eso WiFi 6/7, las bandas de 6 GHz, las antenas (ganancia, EIRP) y los satélites GEO/LEO se explican en el **informe** y se **representan** en el `.pkt` con los dispositivos equivalentes (AP-AC para WiFi 5 y un switch de tránsito para el tramo satelital). Esto no es un error: es una limitación de la herramienta y está justificada en el documento.

### Tiempo estimado

| Fase | Tiempo |
|---|---|
| 0–2 (preparar, colocar, cablear) | 40–60 min |
| 3–4 (switches y routers) | 60–90 min |
| 5–7 (servidor, WiFi, PCs) | 40–60 min |
| 8 (verificación) | 20–30 min |
| **Total** | **2.5–4 horas** |

Tómalo con calma: la mayoría de los errores vienen de un puerto mal escrito o de un cable en el puerto equivocado, no de la configuración.

### Cómo leer esta guía

| Símbolo | Significado |
|---|---|
| ✅ | **Punto de control.** Si no se cumple, no avances: revisa el Anexo A. |
| ⚠️ | Cuidado, error típico. |
| 💡 | Truco o aclaración. |
| 🖱️ | Acción con el ratón. |
| ⌨️ | Acción en la consola (CLI). |

---

## 2. Antes de empezar: lo mínimo de Packet Tracer

### 2.1 ¿Qué es Packet Tracer?

Es un **simulador** de redes de Cisco. No es la red real: los cables no existen y los equipos son dibujos, pero el comportamiento (VLAN, rutas, DHCP, ping…) es muy parecido al de los equipos Cisco de verdad.

Vas a simular la red, no a configurar tu computador. Nada de lo que hagas aquí afecta tu PC ni tu red doméstica.

### 2.2 Abrir el programa

1. Abre **Cisco Packet Tracer** desde el menú Inicio (versión **9.0.1**).
2. Si aparece una pantalla de bienvenida o de inicio de sesión, ciérrala o elige **Guest / Continue**.
3. Verás una ventana con:
   - **Arriba:** menús (`File`, `Edit`, `Options`, `View`, `Tools`, `Extensions`, `Window`, `Help`).
   - **Debajo de los menús:** barra de herramientas con iconos (nuevo, abrir, guardar, zoom, notas, dibujo…).
   - **Izquierda (o abajo a la izquierda):** la **paleta de dispositivos**, agrupada por categorías (Routers, Switches, Wireless Devices, End Devices, etc.).
   - **Centro:** el **área de trabajo** (el "tablero" blanco punteado).
   - **Abajo a la derecha:** los controles de tiempo: **Realtime** y **Simulation**, y un reloj.
   - **Abajo:** una barra de estado y, si está activada, la lista de sucesos.

> 💡 La interfaz está en **inglés** aunque tu Windows esté en español. En esta guía los nombres de menús y botones se escriben tal cual aparecen (`File`, `Save As`, `Config`, `CLI`…).

### 2.3 Los 4 modos que debes conocer

| Control | Qué hace | Cuándo usarlo |
|---|---|---|
| **Logical** (arriba a la izquierda) | Vista lógica: equipos y cables | Casi todo el tiempo |
| **Physical** | Vista física: racks, ciudades, paredes | Solo si quieres "ver" el rack |
| **Realtime** (abajo a la derecha) | El tiempo corre normal | Configurar y probar |
| **Simulation** | El tiempo se detiene y avanza paso a paso | Ver cómo viaja un paquete (opcional) |

Para este trabajo usa **Logical + Realtime**. No necesitas Simulation.

### 2.4 Los 4 gestos que vas a repetir todo el tiempo

1. **Agregar un equipo:** 🖱️ clic en la categoría (p. ej. `Routers`) → clic en el modelo (p. ej. `2911`) → clic en el área de trabajo.
2. **Abrir un equipo:** 🖱️ clic sobre el equipo. Se abre una ventana con pestañas:
   - **Physical:** el equipo por dentro (para apagar/encender y poner módulos).
   - **Config:** configuración gráfica (nombre, IP, puertos, WiFi…).
   - **CLI:** la consola de comandos (para switches y routers).
   - **Desktop:** herramientas del equipo final (IP, navegador, símbolo del sistema, WiFi).
   - **Attributes:** datos del equipo (no se toca).
3. **Cablear:** 🖱️ clic en el icono de **rayo** (`Connections`, el que parece un enchufe) → eliges el tipo de cable → clic en el primer equipo → clic en el puerto → clic en el segundo equipo → clic en el puerto.
4. **Cerrar la ventana del equipo:** 🖱️ clic en la **X** de la ventana (no cierres el programa).

### 2.5 Renombrar un equipo (importantísimo)

Los equipos se llaman `Router0`, `Switch1`, `PC2`… y eso hace imposible seguir la guía. Renómbralos **antes de configurar**:

1. 🖱️ clic en el equipo.
2. Pestaña **Config**.
3. En **Global Settings → Display Name**, borra el nombre y escribe el nombre nuevo (ej. `R-CORE`).
4. Cierra la ventana. El nombre aparece debajo del icono.

> ⚠️ El **Display Name** es solo la etiqueta. El **hostname** real se cambia por CLI (lo haremos en las fases 3 y 4). Usa el mismo nombre en ambos para no confundirte.

### 2.6 La consola (CLI) en 6 líneas

Para switches y routers:

1. 🖱️ clic en el equipo → pestaña **CLI**.
2. Si dice `Press RETURN to get started`, presiona **Enter**.
3. Verás `Router>` (modo usuario). Escribe `enable` + Enter → `Router#`.
4. `configure terminal` + Enter → `Router(config)#`.
5. Escribe los comandos de la guía, uno por bloque.
6. Para salir: `end` + Enter. Para guardar: `write memory` o `copy running-config startup-config` + Enter.

Reglas de oro de la CLI:

- Los comandos **no distinguen mayúsculas**: `HOSTNAME` = `hostname`.
- Puedes abreviar: `conf t` = `configure terminal`, `int gi0/1` = `interface GigabitEthernet0/1`.
- Si te equivocas, `no` delante del comando lo deshace (ej. `no shutdown`).
- **Pegar:** copia el bloque desde esta guía, haz **clic derecho** dentro de la CLI y elige **Paste** (o `Ctrl+V`). PT pega línea por línea; espera a que termine antes de seguir.
- Si aparece `% Invalid input detected`, el comando está mal escrito o ese equipo no lo soporta. No pasa nada: revisa y sigue.
- Si la CLI se queda "pensando" al escribir mal un comando, es porque intenta resolver un nombre DNS. Se arregla con `no ip domain-lookup`.

### 2.7 Guardar

- **Guardar:** `Ctrl+S` o **File → Save**.
- **Guardar una copia** (muy recomendado): **File → Save As…** y ponle un nombre distinto, por ejemplo `Trabajo de Redes - fase 4.pkt`.
- El archivo que se entrega es **`Trabajo de Redes.pkt`**. Las copias son solo tu red de seguridad.

> 💡 Guarda una copia **al final de cada fase**. Si algo se daña, vuelves a la copia y no repites todo.

### 2.8 Ver la lista de equipos y enlaces (opcional, muy útil)

En la barra de herramientas hay un botón que muestra el área de trabajo como **tabla** (`Workspace List`). Ahí puedes ver todos los equipos con su modelo y su estado, y todos los enlaces. Úsalo para comprobar que tienes los 18 equipos y los 15 cables. Puedes cerrarlo cuando quieras.

---

## Fase 0 — Preparar el archivo

**Objetivo:** abrir el archivo base y guardar una copia de trabajo.

1. Abre Packet Tracer.
2. **File → Open…** y busca:
   `C:\Users\Admin\Documents\Escuela\Redes Trabajo Final\Trabajo de Redes.pkt`
3. El área de trabajo debe estar **vacía** (0 equipos). Es normal: el archivo base está en blanco.
4. Haz **File → Save As…** y guarda una copia como `Trabajo de Redes - respaldo.pkt` en la misma carpeta. **No cierres el original.**
5. A partir de ahora trabaja siempre sobre `Trabajo de Redes.pkt`.

✅ **Punto de control 0:** el título de la ventana dice `Cisco Packet Tracer - ...\Trabajo de Redes.pkt` y el área de trabajo está vacía.

### 2.9 Tabla de referencia rápida (tenla a mano)

| Red | Dirección | Gateway | Para qué |
|---|---|---|---|
| VLAN 10 | 10.10.10.0/24 | 10.10.10.1 | Gestión (PC-ADM, SVIs) |
| VLAN 20 | 10.10.20.0/24 | 10.10.20.1 | Corporativo (usuarios, AP-N1, impresora) |
| VLAN 30 | 10.10.30.0/24 | 10.10.30.1 | Invitados (AP-AC1, PHONE-01) |
| VLAN 40 | 10.10.40.0/24 | 10.10.40.1 | Servidores (SRV-01) |
| VLAN 99 | 10.255.1.0/30 | 10.255.1.1 | Tránsito al sitio remoto |
| Sucursal gestión | 10.20.10.0/24 | 10.20.10.1 | SW-B |
| Sucursal usuarios | 10.20.50.0/24 | 10.20.50.1 | PC-B1 |
| Sitio remoto | 10.30.60.0/24 | 10.30.60.1 | LAP-REM |
| WAN Internet | 200.1.1.0/30 | 200.1.1.1 | R-CORE ↔ ISP |
| WAN microondas | 10.255.0.0/30 | 10.255.0.1 | R-CORE ↔ R-B |

---

## Fase 1 — Colocar los 18 equipos

**Objetivo:** poner los 18 dispositivos en el área de trabajo y renombrarlos.

### 1.1 Tabla de equipos

| # | Nombre | Categoría en la paleta | Modelo exacto | Función |
|---|---|---|---|---|
| 1 | `ISP` | Routers | **2911** | Representa la nube de Internet |
| 2 | `R-CORE` | Routers | **2911** | Router núcleo: VLANs, NAT, OSPF, ACL |
| 3 | `SW-CORE` | Switches | **3560-24PS** | Switch de distribución (troncales) |
| 4 | `SW-A1` | Switches | **2960-24TT** | Switch de acceso piso 1 |
| 5 | `SW-A2` | Switches | **2960-24TT** | Switch de acceso piso 2 |
| 6 | `AP-N1` | Wireless Devices | **AccessPoint-PT-N** | WiFi 4 (802.11n, 2.4 GHz) |
| 7 | `AP-AC1` | Wireless Devices | **AccessPoint-PT-AC** | WiFi 5 (802.11ac, 5 GHz) |
| 8 | `SRV-01` | End Devices | **Server-PT** | DHCP + DNS + HTTP/HTTPS + TFTP |
| 9 | `PC-ADM` | End Devices | **PC-PT** | Administración (VLAN 10) |
| 10 | `PHONE-02` | End Devices | **Smartphone-PT** | Usuario WiFi 4 (corporativo) |
| 11 | `PRN-01` | End Devices | **Printer-PT** | Impresora de red |
| 12 | `PHONE-01` | End Devices | **Smartphone-PT** | Invitado WiFi 5 |
| 13 | `R-B` | Routers | **2911** | Router de sucursal |
| 14 | `SW-B` | Switches | **2960-24TT** | Switch de sucursal |
| 15 | `PC-B1` | End Devices | **PC-PT** | Usuario de sucursal |
| 16 | `SAT-GEO` | Switches | **2960-24TT** | Tramo satelital (tránsito L2) |
| 17 | `R-REM` | Routers | **2911** | Router del sitio remoto |
| 18 | `LAP-REM` | End Devices | **Laptop-PT** | Usuario del sitio remoto |

> 💡 `PHONE-01` y `PHONE-02` son **Smartphone-PT**: traen la interfaz inalámbrica integrada, así que no hay que instalar módulos. `PHONE-02` usa el SSID corporativo (`ANDES-CORP`, 2.4 GHz) y `PHONE-01` el de invitados (`ANDES-GUEST`, 5 GHz).

### 1.2 Cómo colocar cada equipo

Para cada fila de la tabla:

1. 🖱️ clic en la **categoría** en la paleta (ej. `Routers`). Se despliegan los modelos.
2. 🖱️ clic en el **modelo** (ej. `2911`). El cursor cambia.
3. 🖱️ clic en el **área de trabajo**, en la posición aproximada que indica la tabla de abajo.
4. 🖱️ clic derecho en el área de trabajo (o `Esc`) para "soltar" el modelo.
5. Renombra el equipo con el método de la sección 2.5.

> 💡 Si te equivocas de modelo, selecciónalo y bórralo con `Supr` (o `Delete`) y vuelve a colocarlo.

### 1.3 Posiciones sugeridas

No es obligatorio, pero si los pones así el diagrama se ve ordenado (coordenadas en píxeles del área de trabajo, X hacia la derecha, Y hacia abajo):

| Equipo | X | Y | Zona |
|---|---|---|---|
| `ISP` | 100 | 80 | Nube Internet (arriba izquierda) |
| `R-CORE` | 300 | 80 | Núcleo |
| `SW-CORE` | 300 | 200 | Distribución |
| `SRV-01` | 300 | 340 | Servidores |
| `SW-A1` | 140 | 340 | Acceso piso 1 |
| `SW-A2` | 460 | 340 | Acceso piso 2 |
| `AP-N1` | 120 | 470 | WiFi 4 |
| `AP-AC1` | 480 | 470 | WiFi 5 |
| `PC-ADM` | 60 | 560 | Usuarios cableados |
| `PRN-01` | 60 | 640 | Impresora |
| `PHONE-02` | 160 | 600 | Usuario WiFi 4 |
| `PHONE-01` | 520 | 600 | Invitado WiFi 5 |
| `R-B` | 760 | 80 | Sucursal |
| `SW-B` | 760 | 200 | Sucursal |
| `PC-B1` | 760 | 320 | Sucursal |
| `SAT-GEO` | 560 | 200 | Tramo satelital |
| `R-REM` | 900 | 260 | Sitio remoto |
| `LAP-REM` | 900 | 400 | Sitio remoto |

> 💡 Para mover un equipo: 🖱️ arrástralo con el botón izquierdo. Para hacer zoom: rueda del ratón o los botones `+`/`-` de la barra.

### 1.4 Etiquetas de texto (para que el trabajo se vea profesional)

PT permite poner notas de texto en el área de trabajo:

1. En la barra de herramientas, busca el icono de **nota** (`Place Note`, suele ser un cuadrito amarillo).
2. 🖱️ clic en el área de trabajo, escribe el texto y presiona `Enter`.
3. Coloca estas etiquetas:
   - Sobre el enlace `R-CORE ↔ R-B`: **"Radioenlace microondas 11 GHz"**.
   - Sobre el enlace `SW-CORE ↔ SAT-GEO`: **"Enlace satelital GEO/LEO"**.
   - Arriba de la sede central: **"Sede central — Quito"**.
   - Arriba de la sucursal: **"Sucursal — Guayaquil"**.
   - Arriba del sitio remoto: **"Sitio remoto — Amazonía"**.

✅ **Punto de control 1:** hay **18 equipos** en el área de trabajo, todos renombrados y con los modelos correctos. Abre la **Workspace List** y cuéntalos.

> ⚠️ Error típico: colocar un `AccessPoint-PT` genérico en lugar de `AccessPoint-PT-N` o `-AC`. El genérico no permite elegir 802.11n/ac. Si te pasa, bórralo y coloca el correcto.

---

## Fase 2 — Cablear

**Objetivo:** unir los 18 equipos con los 15 cables correctos.

### 2.1 Qué cable usar (regla simple)

| Si conectas… | Usa… | Por qué |
|---|---|---|
| Equipo final ↔ switch | **Copper Straight-Through** (directo) | Distintos tipos de dispositivo |
| Switch ↔ router | **Copper Straight-Through** | Distintos tipos |
| Switch ↔ switch | **Copper Cross-Over** (cruzado) | Mismo tipo de dispositivo |
| Router ↔ router | **Copper Cross-Over** | Mismo tipo |
| Router ↔ PC/laptop | **Copper Cross-Over** | Mismo tipo |
| Consola (opcional) | **Console** (celeste) | Para administrar sin red |

> 💡 Si dudas, usa el icono del **rayo con la opción automática** (`Automatically Choose Connection Type`). PT elige el cable correcto. Luego igual verifica que el punto quedó **verde**.

### 2.2 Tabla de cableado (síguela al pie de la letra)

| # | Desde | Puerto | Hacia | Puerto | Tipo de cable a usar en Packet Tracer |
|---|---|---|---|---|---|
| 1 | `ISP` | `GigabitEthernet0/0` | `R-CORE` | `GigabitEthernet0/0` | **Copper Straight-Through** (directo) |
| 2 | `R-CORE` | `GigabitEthernet0/1` | `SW-CORE` | `FastEthernet0/1` | **Copper Straight-Through** (directo) |
| 3 | `SW-CORE` | `FastEthernet0/2` | `SW-A1` | `FastEthernet0/1` | **Copper Cross-Over** (cruzado) |
| 4 | `SW-CORE` | `FastEthernet0/3` | `SW-A2` | `FastEthernet0/1` | **Copper Cross-Over** (cruzado) |
| 5 | `SW-CORE` | `FastEthernet0/5` | `SRV-01` | `FastEthernet0` | **Copper Straight-Through** (directo) |
| 6 | `SW-CORE` | `FastEthernet0/6` | `SAT-GEO` | `FastEthernet0/1` | **Copper Cross-Over** (cruzado) |
| 7 | `SW-A1` | `FastEthernet0/2` | `PC-ADM` | `FastEthernet0` | **Copper Straight-Through** (directo) |
| 8 | `SW-A1` | `FastEthernet0/3` | `PRN-01` | `FastEthernet0` | **Copper Straight-Through** (directo) |
| 9 | `SW-A1` | `FastEthernet0/4` | `AP-N1` | `Port 1` (Ethernet) | **Copper Straight-Through** (directo) |
| 10 | `SW-A2` | `FastEthernet0/2` | `AP-AC1` | `Port 1` (Ethernet) | **Copper Straight-Through** (directo) |
| 11 | `R-CORE` | `GigabitEthernet0/2` | `R-B` | `GigabitEthernet0/0` | **Copper Cross-Over** (cruzado) |
| 12 | `R-B` | `GigabitEthernet0/1` | `SW-B` | `FastEthernet0/1` | **Copper Straight-Through** (directo) |
| 13 | `SW-B` | `FastEthernet0/2` | `PC-B1` | `FastEthernet0` | **Copper Straight-Through** (directo) |
| 14 | `SAT-GEO` | `FastEthernet0/2` | `R-REM` | `GigabitEthernet0/0` | **Copper Straight-Through** (directo) |
| 15 | `R-REM` | `GigabitEthernet0/1` | `LAP-REM` | `FastEthernet0` | **Copper Cross-Over** (cruzado) |

> 💡 En la paleta de cables (`Connections`), **Copper Straight-Through** es el icono del cable negro recto y **Copper Cross-Over** el del cable negro con los hilos cruzados (naranja/verde). Si el icono no muestra el nombre al pasar el ratón, guíate por el orden: el primero de la lista es el directo y el segundo es el cruzado.

**Enlaces inalámbricos (no llevan cable):**

| # | Cliente | AP | Banda | Tipo de enlace |
|---|---|---|---|---|
| W1 | `PHONE-02` | `AP-N1` | 2.4 GHz - WiFi 4 | Inalámbrico (SSID `ANDES-CORP`) |
| W2 | `PHONE-01` | `AP-AC1` | 5 GHz — WiFi 5 | Inalámbrico (SSID `ANDES-GUEST`) |

### 2.3 `SAT-GEO` es un switch de tránsito (no necesita módulos)

> ⚠️ **Si ya habías colocado un `Cloud-PT` como `SAT-GEO`, bórralo.** En Packet Tracer el `Cloud-PT` solo tiene **un** puerto Ethernet (`Ethernet6`); el resto son seriales (`Serial0`–`3`), módems (`Modem4`–`5`) y coaxial (`Coaxial7`). Con un solo puerto no se pueden unir los dos enlaces del tramo satelital, así que ese diseño no funciona.

El tramo satelital se representa con un **switch 2960-24TT** llamado `SAT-GEO`. Actúa como un segmento de capa 2 transparente entre `SW-CORE` y `R-REM`, que es exactamente lo que se necesita para que el enlace funcione:

1. 🖱️ Borra el `Cloud-PT` (selecciónalo y presiona `Supr`).
2. 🖱️ Categoría **Switches** → modelo **2960-24TT** → clic en el área de trabajo.
3. Renómbralo `SAT-GEO` (Config → Display Name).
4. No hay que agregar módulos ni encenderlo: los 2960 traen sus 24 puertos FastEthernet listos.
5. Conecta los cables 6 y 14 según la tabla: `SW-CORE Fa0/6` → `SAT-GEO Fa0/1`, y `SAT-GEO Fa0/2` → `R-REM Gi0/0`.

> 💡 No hace falta configurarlo: los puertos `Fa0/1` y `Fa0/2` quedan en la VLAN 1 por defecto y pasan las tramas **sin etiqueta**, que es justo lo que espera `R-REM Gi0/0` (un puerto ruteado). Si quieres dejarlo documentado, en la Fase 3 hay un bloque opcional para ponerle `hostname` y la VLAN 99.

> 💡 ¿Y si el profesor exige una "nube"? La nube de PT solo sirve para emular WAN serial/Frame Relay o para un único enlace Ethernet. Como el caso pide **dos** enlaces (central → satélite → remoto), el switch de tránsito es la representación válida, y en el informe se explica que PT no tiene dispositivos satelitales.

### 2.4 Cómo hacer un cable (paso a paso)

1. 🖱️ clic en el icono del **rayo** (`Connections`) en la paleta.
2. Elige el tipo de cable (p. ej. `Copper Straight-Through`).
3. 🖱️ clic en el **primer equipo**. Se abre un menú con sus puertos.
4. 🖱️ clic en el **puerto exacto** (ej. `GigabitEthernet0/0`).
5. 🖱️ clic en el **segundo equipo** y luego en su puerto.
6. El cable aparece. Si los extremos se ponen **verdes**, el enlace está activo. Si quedan **rojos** o con un triángulo rojo, el puerto está apagado o el cable es incorrecto.

> ⚠️ Los cables **cruzados** entre switches son obligatorios en PT. Si usas directo entre `SW-CORE` y `SW-A1`, el enlace puede quedar caído.

> ⚠️ El puerto `GigabitEthernet0/2` del 2911 existe, pero en algunos modelos de la paleta los puertos se numeran distinto. Si no ves `Gi0/2`, usa `Gi0/1` para el trunk y `Gi0/2`… verifica en **Config** qué puertos tiene tu router. Los 2911 de PT traen `Gi0/0`, `Gi0/1` y `Gi0/2`.

✅ **Punto de control 2:** los **15 cables** están puestos, todos los extremos en **verde** y no hay triángulos rojos. Abre la **Workspace List** y revisa la tabla de enlaces: deben ser 15.

---

## Fase 3 — Configurar los switches

**Objetivo:** crear las VLAN, configurar troncales y puertos de acceso, y activar port-security.

### 3.1 Antes de escribir: cómo entrar a la CLI

1. 🖱️ clic en `SW-CORE`.
2. Pestaña **CLI**.
3. Presiona **Enter** hasta ver `Switch>`.
4. Escribe `enable` y Enter. La **primera vez** verás `Switch#` directamente; en cuanto el equipo tenga configurada la contraseña (desde la sección 3.2 en adelante), te pedirá `Password:`. Escribe `AndesEnable2026` y Enter. No se muestra nada mientras teclas: es normal. Verás `Switch#`.
5. Escribe `configure terminal` y Enter. Verás `Switch(config)#`.

A partir de ahí, copia y pega cada bloque. Al final de cada switch: `end` y `write memory`.

> 💡 **Contraseña de `enable`:** todos los routers y switches usan `AndesEnable2026` (se configura con `enable secret`). Es sensible a mayúsculas y no se muestra al escribir. Si prefieres que no la pida, entra con ella y ejecuta `configure terminal` → `no enable secret` → `end` → `write memory`.
>
> 💡 El símbolo `!` inicia un comentario: IOS lo ignora. Puedes pegarlo sin problema.

### 3.2 SW-CORE (3560-24PS)

```text
enable
configure terminal
hostname SW-CORE
enable secret AndesEnable2026
service password-encryption
no ip domain-lookup
!
vlan 10
 name MGMT
vlan 20
 name CORP
vlan 30
 name GUEST
vlan 40
 name SERVERS
vlan 99
 name TRANSIT-SAT
exit
!
interface range FastEthernet0/1-3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
exit
!
interface FastEthernet0/5
 description SRV-01
 switchport mode access
 switchport access vlan 40
exit
!
interface FastEthernet0/6
 description SAT-GEO
 switchport mode access
 switchport access vlan 99
exit
!
interface range FastEthernet0/7-24 , GigabitEthernet0/1-2
 shutdown
exit
!
interface Vlan10
 description Gestion-SW-CORE
 ip address 10.10.10.2 255.255.255.0
 no shutdown
exit
ip default-gateway 10.10.10.1
!
end
write memory
```

> ⚠️ El comando `switchport trunk encapsulation dot1q` **solo existe en el 3560**. En los 2960 da error; allí se omite.

> 💡 El 3560 es un switch **capa 3**, pero en este diseño lo usamos como **capa 2**: el enrutamiento entre VLAN lo hace `R-CORE` (router-on-a-stick). Por eso **no** activamos `ip routing`.

### 3.3 SW-A1 (2960-24TT)

```text
enable
configure terminal
hostname SW-A1
enable secret AndesEnable2026
service password-encryption
no ip domain-lookup
!
vlan 10
 name MGMT
vlan 20
 name CORP
exit
!
interface FastEthernet0/1
 description TRONCAL-SW-CORE
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
!
interface FastEthernet0/2
 description PC-ADM
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
exit
!
interface FastEthernet0/3
 description PRN-01
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
exit
!
interface FastEthernet0/4
 description AP-N1
 switchport mode access
 switchport access vlan 20
exit
!
interface range FastEthernet0/5-24 , GigabitEthernet0/1-2
 shutdown
exit
!
interface Vlan10
 description Gestion-SW-A1
 ip address 10.10.10.3 255.255.255.0
 no shutdown
exit
ip default-gateway 10.10.10.1
!
end
write memory
```

> ⚠️ **No** actives port-security en el puerto del AP (`Fa0/4`): se conectarían varios clientes WiFi y el puerto se bloquearía. Por eso el AP va sin port-security.

### 3.4 SW-A2 (2960-24TT)

```text
enable
configure terminal
hostname SW-A2
enable secret AndesEnable2026
service password-encryption
no ip domain-lookup
!
vlan 30
 name GUEST
exit
!
interface FastEthernet0/1
 description TRONCAL-SW-CORE
 switchport mode trunk
 switchport trunk allowed vlan 30
exit
!
interface FastEthernet0/2
 description AP-AC1
 switchport mode access
 switchport access vlan 30
exit
!
interface range FastEthernet0/3-24 , GigabitEthernet0/1-2
 shutdown
exit
!
end
write memory
```

### 3.5 SW-B (2960-24TT)

```text
enable
configure terminal
hostname SW-B
enable secret AndesEnable2026
service password-encryption
no ip domain-lookup
!
vlan 10
 name MGMT-B
vlan 50
 name USERS-B
exit
!
interface FastEthernet0/1
 description TRONCAL-R-B
 switchport mode trunk
 switchport trunk allowed vlan 10,50
exit
!
interface FastEthernet0/2
 description PC-B1
 switchport mode access
 switchport access vlan 50
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
exit
!
interface range FastEthernet0/3-24 , GigabitEthernet0/1-2
 shutdown
exit
!
interface Vlan10
 description Gestion-SW-B
 ip address 10.20.10.2 255.255.255.0
 no shutdown
exit
ip default-gateway 10.20.10.1
!
end
write memory
```

> 💡 El `SW-B` tiene una SVI en VLAN 10 (`10.20.10.2`) para poder administrarlo. El gateway de esa VLAN es `R-B` (`10.20.10.1`).

### 3.6 SAT-GEO (2960-24TT) — opcional

El switch de tránsito funciona **sin configurar**: los puertos `Fa0/1` y `Fa0/2` están activos y en la VLAN 1, y pasan las tramas sin etiqueta. Si quieres dejarlo documentado y coherente con la VLAN 99 del diseño, este bloque es suficiente:

```text
enable
configure terminal
hostname SAT-GEO
enable secret AndesEnable2026
service password-encryption
no ip domain-lookup
!
vlan 99
 name TRANSIT-SAT
exit
!
interface FastEthernet0/1
 description HACIA-SW-CORE
 switchport mode access
 switchport access vlan 99
exit
!
interface FastEthernet0/2
 description HACIA-R-REM
 switchport mode access
 switchport access vlan 99
exit
!
end
write memory
```

> ⚠️ Este switch **no lleva IP de gestión** (la red `10.255.1.0/30` solo tiene dos direcciones y ya las usan `R-CORE` y `R-REM`). Se administra por consola; no lo necesitas para las pruebas.

### 3.7 Verificar los switches

En cada switch, en modo `enable`:

```text
show vlan brief
show interfaces trunk
show interfaces status
show port-security
```

Debes ver:

- `SW-CORE`: VLAN 10, 20, 30, 40, 99 **activas**; puertos `Fa0/1-3` en `trunking` y `Fa0/5` en VLAN 40, `Fa0/6` en VLAN 99.
- `SW-A1`: `Fa0/1` trunk, `Fa0/2` VLAN 10, `Fa0/3` VLAN 20, `Fa0/4` VLAN 20.
- `SW-A2`: `Fa0/1` trunk, `Fa0/2` VLAN 30.
- `SW-B`: `Fa0/1` trunk, `Fa0/2` VLAN 50.

✅ **Punto de control 3:** las 5 VLAN existen en `SW-CORE` y los troncales muestran `802.1q` y el estado `trunking`. Si un troncal no aparece, revisa que el cable sea **cruzado** y que ambos extremos estén en verde.

---

## Fase 4 — Configurar los routers

**Objetivo:** dar gateway a cada VLAN, enrutar entre sedes con OSPF, salir a Internet con NAT y filtrar con ACL.

> 💡 **Orden importante:** primero se definen las ACL y luego se aplican. Si aplicas una ACL que todavía no existe, IOS bloquea **todo** el tráfico de esa interfaz hasta que la definas. En los bloques de abajo ya está en el orden correcto.

### 4.1 ISP (2911)

Representa la nube del proveedor. Su "Internet" es una interfaz loopback con `8.8.8.8`.

```text
enable
configure terminal
hostname ISP
enable secret AndesEnable2026
service password-encryption
no ip domain-lookup
!
interface GigabitEthernet0/0
 description HACIA-R-CORE
 ip address 200.1.1.1 255.255.255.252
 no shutdown
exit
!
interface Loopback0
 description Internet-simulada
 ip address 8.8.8.8 255.255.255.255
exit
!
ip route 0.0.0.0 0.0.0.0 200.1.1.2
!
end
write memory
```

### 4.2 R-CORE (2911) — el router principal

```text
enable
configure terminal
hostname R-CORE
enable secret AndesEnable2026
service password-encryption
no ip domain-lookup
ip domain-name andesnet.local
username admin secret AndesAdmin2026
!
ip access-list extended GUEST-IN
 permit udp any host 10.10.40.10 eq 53
 deny ip any 10.10.0.0 0.0.255.255
 deny ip any 10.20.0.0 0.0.255.255
 deny ip any 10.30.0.0 0.0.255.255
 deny ip any 10.255.0.0 0.0.255.255
 permit tcp any any eq 80
 permit tcp any any eq 443
 permit icmp any any
 deny ip any any
exit
!
ip access-list extended CORP-IN
 deny ip any 10.10.30.0 0.0.0.255
 permit ip any any
exit
!
ip access-list extended OUTSIDE-IN
 permit tcp any any established
 permit icmp any any
 deny ip any any
exit
!
access-list 1 permit 10.10.0.0 0.0.255.255
access-list 1 permit 10.20.0.0 0.0.255.255
access-list 1 permit 10.30.0.0 0.0.255.255
!
interface GigabitEthernet0/0
 description WAN-ISP
 ip address 200.1.1.2 255.255.255.252
 ip nat outside
 ip access-group OUTSIDE-IN in
 no shutdown
exit
!
interface GigabitEthernet0/1
 description TRONCAL-SW-CORE
 no shutdown
exit
!
interface GigabitEthernet0/1.10
 description VLAN10-MGMT
 encapsulation dot1Q 10
 ip address 10.10.10.1 255.255.255.0
 ip nat inside
exit
!
interface GigabitEthernet0/1.20
 description VLAN20-CORP
 encapsulation dot1Q 20
 ip address 10.10.20.1 255.255.255.0
 ip helper-address 10.10.40.10
 ip nat inside
 ip access-group CORP-IN in
exit
!
interface GigabitEthernet0/1.30
 description VLAN30-GUEST
 encapsulation dot1Q 30
 ip address 10.10.30.1 255.255.255.0
 ip helper-address 10.10.40.10
 ip nat inside
 ip access-group GUEST-IN in
exit
!
interface GigabitEthernet0/1.40
 description VLAN40-SERVERS
 encapsulation dot1Q 40
 ip address 10.10.40.1 255.255.255.0
 ip nat inside
exit
!
interface GigabitEthernet0/1.99
 description TRANSITO-SATELITE
 encapsulation dot1Q 99
 ip address 10.255.1.1 255.255.255.252
 ip nat inside
exit
!
interface GigabitEthernet0/2
 description RADIOENLACE-MICROONDAS
 ip address 10.255.0.1 255.255.255.252
 ip nat inside
 no shutdown
exit
!
router ospf 1
 router-id 1.1.1.1
 network 10.10.0.0 0.0.255.255 area 0
 network 10.255.0.0 0.0.0.3 area 0
 network 10.255.1.0 0.0.0.3 area 0
 default-information originate
exit
!
ip route 0.0.0.0 0.0.0.0 200.1.1.1
ip nat inside source list 1 interface GigabitEthernet0/0 overload
!
line vty 0 4
 login local
 transport input ssh
exit
!
end
write memory
```

**Generar la llave SSH** (no la pegues con otros comandos; el router pregunta el tamaño):

```text
configure terminal
crypto key generate rsa
```

Cuando pregunte `How many bits in the modulus [512]:`, escribe **1024** y Enter. Luego `end` y `write memory`.

> ⚠️ Si `crypto key generate rsa` falla, revisa que ya hayas puesto `hostname R-CORE` y `ip domain-name andesnet.local`. Sin esos dos datos, IOS no genera la llave.

### 4.3 R-B (2911) — sucursal

```text
enable
configure terminal
hostname R-B
enable secret AndesEnable2026
service password-encryption
no ip domain-lookup
ip domain-name andesnet.local
username admin secret AndesAdmin2026
!
interface GigabitEthernet0/0
 description RADIOENLACE-R-CORE
 ip address 10.255.0.2 255.255.255.252
 no shutdown
exit
!
interface GigabitEthernet0/1
 description TRONCAL-SW-B
 no shutdown
exit
!
interface GigabitEthernet0/1.10
 description VLAN10-GESTION-B
 encapsulation dot1Q 10
 ip address 10.20.10.1 255.255.255.0
exit
!
interface GigabitEthernet0/1.50
 description VLAN50-USUARIOS-B
 encapsulation dot1Q 50
 ip address 10.20.50.1 255.255.255.0
 ip helper-address 10.10.40.10
exit
!
router ospf 1
 router-id 2.2.2.2
 network 10.20.0.0 0.0.255.255 area 0
 network 10.255.0.0 0.0.0.3 area 0
exit
!
line vty 0 4
 login local
 transport input ssh
exit
!
end
write memory
```

Genera la llave SSH igual que en R-CORE (con `1024`).

### 4.4 R-REM (2911) — sitio remoto

```text
enable
configure terminal
hostname R-REM
enable secret AndesEnable2026
service password-encryption
no ip domain-lookup
ip domain-name andesnet.local
username admin secret AndesAdmin2026
!
interface GigabitEthernet0/0
 description ENLACE-SATELITAL
 ip address 10.255.1.2 255.255.255.252
 no shutdown
exit
!
interface GigabitEthernet0/1
 description LAN-REMOTA
 ip address 10.30.60.1 255.255.255.0
 ip helper-address 10.10.40.10
 no shutdown
exit
!
router ospf 1
 router-id 3.3.3.3
 network 10.30.60.0 0.0.0.255 area 0
 network 10.255.1.0 0.0.0.3 area 0
exit
!
line vty 0 4
 login local
 transport input ssh
exit
!
end
write memory
```

Genera la llave SSH (con `1024`).

### 4.5 Verificar los routers

```text
show ip interface brief
show ip ospf neighbor
show ip route
show ip nat translations
show access-lists
```

Debes ver:

- `R-CORE`: `Gi0/0`, `Gi0/1.10`, `.20`, `.30`, `.40`, `.99` y `Gi0/2` en **up/up** con sus IP.
- `R-CORE`: **2 vecinos OSPF** (`R-B` y `R-REM`) en estado **FULL**.
- `R-CORE`: ruta `S* 0.0.0.0/0` por `200.1.1.1` y rutas `O` hacia `10.20.x` y `10.30.60.x`.
- `show access-lists`: contadores de `GUEST-IN` en cero (todavía no hay tráfico).

✅ **Punto de control 4:** los 3 routers tienen todas sus interfaces `up/up`, OSPF muestra 2 vecinos `FULL` en `R-CORE` y hay ruta por defecto. Si OSPF no forma vecinos, revisa: misma área (`0`), misma máscara en el enlace, interfaces sin `shutdown` y que el cable esté bien.

> ⚠️ **Error típico:** el enlace `R-CORE ↔ R-B` debe ser **cruzado**. Si usaste directo, el `ping 10.255.0.2` falla aunque la configuración esté perfecta.

---

## Fase 5 — Configurar el servidor SRV-01

**Objetivo:** dar IP al servidor y activar DHCP, DNS, HTTP, HTTPS y TFTP.

### 5.1 IP del servidor

1. 🖱️ clic en `SRV-01`.
2. Pestaña **Desktop** → **IP Configuration**.
3. Llena:

| Campo | Valor |
|---|---|
| IP Address | `10.10.40.10` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `10.10.40.1` |
| DNS Server | `10.10.40.10` |

4. Cierra la ventana.

> ⚠️ El gateway debe ser `10.10.40.1` (la subinterfaz de `R-CORE`), no `10.10.40.10`. Si lo dejas mal, el servidor no responde a clientes de otras VLAN.

### 5.2 DNS

1. Pestaña **Services** → **DNS**.
2. Verifica que **DNS Service** esté en **On**.
3. En la tabla de registros, llena:

| Name | Type | Address |
|---|---|---|
| `www.andesnet.local` | A Record | `10.10.40.10` |
| `intranet.andesnet.local` | A Record | `10.10.40.10` |
| `srv01.andesnet.local` | A Record | `10.10.40.10` |

4. 🖱️ clic en **Add** después de cada fila. Deben quedar las 3 listadas.

### 5.3 DHCP (4 pools)

Pestaña **Services** → **DHCP**. Verifica **Service: On** y crea un pool por cada red de usuarios:

**Pool 1 — Corporativo (VLAN 20)**

| Campo | Valor |
|---|---|
| Pool Name | `VLAN20-CORP` |
| Default Gateway | `10.10.20.1` |
| DNS Server | `10.10.40.10` |
| Start IP Address | `10.10.20.100` |
| Subnet Mask | `255.255.255.0` |
| Maximum Number of Users | `100` |

🖱️ **Add**.

**Pool 2 — Invitados (VLAN 30)**

| Campo | Valor |
|---|---|
| Pool Name | `VLAN30-GUEST` |
| Default Gateway | `10.10.30.1` |
| DNS Server | `10.10.40.10` |
| Start IP Address | `10.10.30.100` |
| Subnet Mask | `255.255.255.0` |
| Maximum Number of Users | `100` |

🖱️ **Add**.

**Pool 3 — Sucursal (VLAN 50)**

| Campo | Valor |
|---|---|
| Pool Name | `SUCURSAL-USERS` |
| Default Gateway | `10.20.50.1` |
| DNS Server | `10.10.40.10` |
| Start IP Address | `10.20.50.100` |
| Subnet Mask | `255.255.255.0` |
| Maximum Number of Users | `50` |

🖱️ **Add**.

**Pool 4 — Sitio remoto**

| Campo | Valor |
|---|---|
| Pool Name | `REMOTO-USERS` |
| Default Gateway | `10.30.60.1` |
| DNS Server | `10.10.40.10` |
| Start IP Address | `10.30.60.100` |
| Subnet Mask | `255.255.255.0` |
| Maximum Number of Users | `20` |

🖱️ **Add**.

> 💡 El servidor elige el pool correcto según la IP del gateway que recibe la petición (la IP de la subinterfaz que tiene el `ip helper-address`). Por eso cada pool lleva su **Default Gateway** exacto.

> ⚠️ Si un pool no entrega IP, revisa que el gateway del pool coincida **exactamente** con la IP de la subinterfaz del router (ej. `10.10.30.1`) y que el `ip helper-address 10.10.40.10` esté en esa subinterfaz.

### 5.4 HTTP y HTTPS

1. Pestaña **Services** → **HTTP**.
2. Verifica **HTTP Service: On** y **HTTPS Service: On**.
3. Puedes editar el archivo `index.html` con el editor que aparece (opcional, pero queda bien):

```html
<html>
<head><title>AndesNet</title></head>
<body>
<h1>AndesNet S.A.</h1>
<p>Servidor corporativo operativo.</p>
<p>Servicios: DHCP, DNS, HTTP/HTTPS, TFTP.</p>
</body>
</html>
```

4. 🖱️ **Save**.

> 💡 En PT, el servidor web no permite forzar la redirección 80 → 443. En el informe se explica cómo se haría en un servidor real (HSTS / rewrite) y se documenta esta limitación.

### 5.5 TFTP (para los respaldos del plan de recuperación)

1. Pestaña **Services** → **TFTP**.
2. Verifica **TFTP Service: On** (por defecto ya está activo).
3. No hace falta subir archivos ahora: lo usaremos para guardar las configuraciones de los routers.

### 5.6 Verificar

- **Services → DHCP**: deben aparecer los 4 pools en la lista.
- **Services → DNS**: deben aparecer los 3 registros.
- **Desktop → Command Prompt**: escribe `ping 10.10.40.1` → debe responder.

> ⚠️ Si el ping da `Request timed out`, no es OSPF ni NAT: el servidor y su gateway están en la misma subred. Revisa la lista del **Anexo A.14** (modo Simulation, IP del servidor, puerto `Fa0/5`, VLAN 40 y troncal).

✅ **Punto de control 5:** el servidor responde a `ping 10.10.40.1`, tiene los 4 pools DHCP y los 3 registros DNS.

---

## Fase 6 — Configurar el WiFi (APs y clientes)

**Objetivo:** dejar dos redes inalámbricas: **ANDES-CORP** (WiFi 4, 2.4 GHz) y **ANDES-GUEST** (WiFi 5, 5 GHz), con WPA2-PSK.

### 6.1 AP-N1 — WiFi 4 (802.11n, 2.4 GHz)

1. 🖱️ clic en `AP-N1`.
2. Pestaña **Config**.
3. En el panel izquierdo, bajo **INTERFACE**, 🖱️ clic en el puerto **inalámbrico** (aparece como `Port 0`, `Dot11Radio0` o `Wireless`; el otro puerto es el Ethernet `Port 1`).
4. Llena:

| Campo | Valor |
|---|---|
| Port Status | **On** |
| SSID | `ANDES-CORP` |
| Channel | `6` |
| Authentication | `WPA2-PSK` |
| Passphrase | `AndesNet2026` |
| Encryption Type | `AES` |
| Coverage Range (si aparece) | `250` |

5. Si hay un campo **Band** o **Standard**, elige **2.4 GHz / 802.11n**.
6. Cierra la ventana.

### 6.2 AP-AC1 — WiFi 5 (802.11ac, 5 GHz)

1. 🖱️ clic en `AP-AC1` → **Config** → puerto inalámbrico.
2. Llena:

| Campo | Valor |
|---|---|
| Port Status | **On** |
| SSID | `ANDES-GUEST` |
| Channel | `36` |
| Authentication | `WPA2-PSK` |
| Passphrase | `Invitados2026` |
| Encryption Type | `AES` |
| Coverage Range (si aparece) | `250` |

3. Si hay un campo **Band** o **Standard**, elige **5 GHz / 802.11ac**.
4. Cierra la ventana.

> ⚠️ La contraseña debe tener **entre 8 y 63 caracteres**. `AndesNet2026` (12) e `Invitados2026` (13) cumplen.

> 💡 Los AP de PT tienen un **alcance** limitado. Si un cliente no "ve" la red, acerca el cliente al AP en el área de trabajo y sube el `Coverage Range` a `250` o `300`.

### 6.3 PHONE-02 — cliente corporativo (2.4 GHz)

`PHONE-02` es un **Smartphone-PT**: la interfaz inalámbrica viene integrada, así que no hay que instalar módulos ni tocar la pestaña Physical.

1. 🖱️ clic en `PHONE-02`.
2. Pestaña **Config**.
3. En el panel izquierdo, elige la interfaz inalámbrica (`Wireless0` o `WLAN0`).
4. Llena:

| Campo | Valor |
|---|---|
| Port Status | **On** |
| SSID | `ANDES-CORP` |
| Authentication | `WPA2-PSK` |
| Passphrase | `AndesNet2026` |
| Encryption Type | `AES` |

5. Arrastra `PHONE-02` cerca de `AP-N1` en el área de trabajo y espera unos segundos.
6. Verifica la IP en **Config → `Wireless0`**: debe ser `10.10.20.x` con gateway `10.10.20.1`. Si tu versión muestra Command Prompt, también sirve `ipconfig`.

### 6.4 PHONE-01 — invitado WiFi 5

1. 🖱️ clic en `PHONE-01`.
2. Pestaña **Config**.
3. En el panel izquierdo, elige la interfaz inalámbrica (`Wireless0` o `WLAN0`).
4. Escribe el SSID `ANDES-GUEST` y la clave `Invitados2026` (o usa la app de WiFi de la pestaña **Desktop**, si tu versión la muestra).
5. Cierra la ventana.

> 💡 Si un cliente no ve el SSID, acércalo al AP en el área de trabajo y sube el `Coverage Range` del AP a `250`–`300`. Revisa también que el SSID y la clave coincidan exactamente.

✅ **Punto de control 6:** `PHONE-02` está **conectado** a `ANDES-CORP` con IP `10.10.20.x` y `PHONE-01` a `ANDES-GUEST` con IP `10.10.30.x`.

---

## Fase 7 — Configurar los equipos finales

**Objetivo:** dejar con IP a los equipos cableados y verificar que los inalámbricos la reciben por DHCP.

### 7.1 PC-ADM (IP fija, VLAN 10)

1. 🖱️ clic en `PC-ADM` → **Desktop** → **IP Configuration**.
2. Selecciona **Static**.

| Campo | Valor |
|---|---|
| IP Address | `10.10.10.10` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `10.10.10.1` |
| DNS Server | `10.10.40.10` |

3. Cierra la ventana.

### 7.2 PRN-01 (IP fija, VLAN 20)

1. `PRN-01` → **Desktop** → **IP Configuration** → **Static**.

| Campo | Valor |
|---|---|
| IP Address | `10.10.20.50` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `10.10.20.1` |
| DNS Server | `10.10.40.10` |

2. Cierra la ventana.

### 7.3 PC-B1 (DHCP, VLAN 50)

1. `PC-B1` → **Desktop** → **IP Configuration**.
2. Selecciona **DHCP**. Espera unos segundos.
3. Debe obtener `10.20.50.100` (o similar), máscara `255.255.255.0`, gateway `10.20.50.1`, DNS `10.10.40.10`.

> ⚠️ Si aparece `169.254.x.x`, no llegó el DHCP. Revisa el `ip helper-address` en `R-B` y que el pool `SUCURSAL-USERS` tenga gateway `10.20.50.1`.

### 7.4 LAP-REM (DHCP, sitio remoto)

1. `LAP-REM` → **Desktop** → **IP Configuration** → **DHCP**.
2. Debe obtener `10.30.60.100` (o similar), gateway `10.30.60.1`, DNS `10.10.40.10`.

### 7.5 PHONE-02 y PHONE-01

Ya obtuvieron IP por DHCP al conectarse al WiFi (Fase 6). Verifica la IP en **Config → `Wireless0`** (o con `ipconfig`):

- `PHONE-02`: `10.10.20.100` aprox., gateway `10.10.20.1`.
- `PHONE-01`: `10.10.30.100` aprox., gateway `10.10.30.1`.

✅ **Punto de control 7:** los 7 equipos finales tienen IP coherente con su VLAN. Si alguno tiene `169.254.x.x` o `0.0.0.0`, no avances: revisa el Anexo A.

---

## Fase 8 — Verificación integral

**Objetivo:** demostrar que **todo** funciona. Haz las pruebas en este orden; cada una depende de la anterior.

> 💡 En los equipos finales, usa **Desktop → Command Prompt**. En routers y switches, la pestaña **CLI**.

### 8.1 Pruebas desde PC-ADM (VLAN 10)

| # | Comando | Resultado esperado | Qué demuestra |
|---|---|---|---|
| 1 | `ping 10.10.10.1` | 4 respuestas | Gateway local |
| 2 | `ping 10.10.20.1` | 4 respuestas | Router-on-a-stick |
| 3 | `ping 10.10.40.10` | 4 respuestas | VLAN 40 y servidor |
| 4 | `ping 10.10.20.50` | 4 respuestas | Impresora (VLAN 20) |
| 5 | `ping 10.20.50.100` | 4 respuestas | **Sucursal** (OSPF + microondas) |
| 6 | `ping 10.30.60.100` | 4 respuestas | **Sitio remoto** (OSPF + satélite) |
| 7 | `ping 8.8.8.8` | 4 respuestas | **NAT + salida a Internet** |
| 8 | `ping 200.1.1.1` | 4 respuestas | Enlace WAN |
| 9 | `nslookup www.andesnet.local` | `10.10.40.10` | **DNS** |
| 10 | Navegador → `http://www.andesnet.local` | Página de AndesNet | **HTTP** |
| 11 | Navegador → `https://www.andesnet.local` | Página de AndesNet | **HTTPS** |
| 12 | `tracert 8.8.8.8` | Sale por `10.10.10.1` → `200.1.1.1` → `8.8.8.8` | Ruta completa |

> 💡 El primer `ping` a veces pierde el primer paquete (ARP). Repítelo: debe dar 4/4.

### 8.2 Pruebas desde PHONE-01 (invitado, VLAN 30)

| # | Comando | Resultado esperado | Qué demuestra |
|---|---|---|---|
| 1 | `ping 10.10.30.1` | 4 respuestas | Gateway de invitados |
| 2 | `ping 10.10.20.1` | **falla** (timeout / unreachable) | **ACL bloquea la LAN** |
| 3 | `ping 10.10.40.10` | **falla** | ACL bloquea servidores |
| 4 | `ping 8.8.8.8` | 4 respuestas | Internet sí permitido |

> ⚠️ Si el invitado **sí** llega a `10.10.20.1`, la ACL está mal aplicada. Revisa que `ip access-group GUEST-IN in` esté en `Gi0/1.30` y que las reglas `deny` estén **antes** de los `permit`.

### 8.3 Pruebas desde PHONE-02 (WiFi 4)

| # | Comando / acción | Resultado esperado |
|---|---|---|
| 1 | `ipconfig` (o **Config → `Wireless0`**) | IP `10.10.20.x`, gateway `10.10.20.1` |
| 2 | `ping 10.10.40.10` | 4 respuestas |
| 3 | Navegador → `http://www.andesnet.local` | Página de AndesNet |

### 8.4 Pruebas desde PC-B1 y LAP-REM

| # | Desde | Comando | Resultado esperado |
|---|---|---|---|
| 1 | PC-B1 | `ping 10.10.40.10` | 4 respuestas (sucursal → central) |
| 2 | PC-B1 | `ping 8.8.8.8` | 4 respuestas (NAT) |
| 3 | LAP-REM | `ping 10.10.40.10` | 4 respuestas (remoto → central) |
| 4 | LAP-REM | `ping 8.8.8.8` | 4 respuestas (NAT) |

### 8.5 Pruebas en routers y switches

En `R-CORE`:

```text
show ip ospf neighbor
show ip route
show ip nat translations
show access-lists
show ip interface brief
```

Debes ver:

- **2 vecinos OSPF FULL** (`10.255.0.2` y `10.255.1.2`).
- Rutas `O` a `10.20.10.0`, `10.20.50.0` y `10.30.60.0`.
- `show ip nat translations` con entradas `inside local` → `inside global` después de los pings.
- Contadores en `GUEST-IN`: `permit` para ICMP/HTTP y `deny` para las redes internas.

En `SW-CORE`:

```text
show vlan brief
show interfaces trunk
```

En `SW-A1`:

```text
show port-security
show port-security interface FastEthernet0/2
```

Debes ver la MAC aprendida (sticky) y el puerto en estado `Secure-up`.

### 8.6 Prueba de SSH (opcional pero suma)

Desde `PC-ADM` → **Desktop → Command Prompt**:

```text
ssh -l admin 10.10.10.1
```

Escribe la clave `AndesAdmin2026`. Debes entrar al prompt `R-CORE>`.

> ⚠️ La primera vez pregunta `Are you sure you want to continue connecting?` → escribe `yes`.

### 8.7 Tabla de verificación final (marca cada casilla)

| # | Requisito | ✔ |
|---|---|---|
| 1 | 18 equipos colocados y renombrados | ☐ |
| 2 | 15 enlaces de cable en verde | ☐ |
| 3 | 5 VLAN en SW-CORE + 2 en SW-B | ☐ |
| 4 | Troncales `trunking` en los 4 switches | ☐ |
| 5 | Router-on-a-stick con 5 subinterfaces | ☐ |
| 6 | OSPF con 2 vecinos FULL | ☐ |
| 7 | Ruta por defecto y NAT funcionando | ☐ |
| 8 | DHCP entrega IP en las 4 redes | ☐ |
| 9 | DNS resuelve `www.andesnet.local` | ☐ |
| 10 | HTTP y HTTPS responden | ☐ |
| 11 | WiFi 4 y WiFi 5 conectados con WPA2 | ☐ |
| 12 | Invitado bloqueado hacia la LAN | ☐ |
| 13 | Port-security activo | ☐ |
| 14 | SSH funciona en los routers | ☐ |
| 15 | Archivo guardado | ☐ |

✅ **Punto de control 8:** las 15 casillas marcadas. Si alguna falla, ve al Anexo A con el síntoma exacto.

---

## Fase 9 — Guardar y entregar

1. `Ctrl+S` para guardar `Trabajo de Redes.pkt`.
2. Verifica que el archivo esté en:
   `C:\Users\Admin\Documents\Escuela\Redes Trabajo Final\Trabajo de Redes.pkt`
3. Cierra Packet Tracer. Si pregunta si deseas guardar, elige **Yes** (ya hiciste los cambios).
4. Comprueba el tamaño del archivo: debe ser mucho mayor que 36 KB (el archivo vacío). Si sigue en 36 KB, no se guardó.
5. Entrega:
   - `Trabajo de Redes.pkt`
   - `informe/informe.pdf`
   - `presentacion/presentacion.pdf`

> 💡 Antes de entregar, abre el `.pkt` de nuevo y haz un `ping 8.8.8.8` desde `PC-ADM`. Si funciona, el archivo está completo.

---

## Anexo A — Solución de problemas

### A.1 El equipo no enciende o tiene un triángulo rojo

| Causa | Solución |
|---|---|
| Está apagado | Abre **Physical** y pulsa el botón de encendido |
| El cable está en el puerto equivocado | Revisa la tabla de cableado |
| El puerto está `shutdown` | En la CLI: `interface <puerto>` → `no shutdown` |
| Cable incorrecto (directo entre switches) | Cámbialo por **cruzado** |

### A.2 El enlace está en rojo pero el cable es correcto

- Espera 30 segundos: PT a veces tarda en "negociar".
- Verifica que el puerto exista (ej. `Gi0/2` en el 2911).
- En la CLI del switch/router: `show interfaces status` y busca el puerto en `notconnect`.
- Si el otro extremo es `SAT-GEO`, recuerda que es un **switch 2960**: no lleva módulos, pero sí debe estar encendido (el 2960 arranca solo, tarda ~30 s) y el cable debe ser **cruzado** del lado `SW-CORE` (switch ↔ switch) y **directo** del lado `R-REM` (switch ↔ router).

### A.3 El troncal no se forma

| Síntoma | Causa | Solución |
|---|---|---|
| `show interfaces trunk` vacío | Falta `switchport mode trunk` | Configúralo en ambos extremos |
| El 3560 rechaza el modo trunk | Falta `switchport trunk encapsulation dot1q` | Agrégalo **antes** de `switchport mode trunk` |
| El 2960 da error con `encapsulation` | El 2960 solo soporta dot1q | Omite ese comando, es normal |
| El troncal está `notconnect` | Cable directo entre switches | Usa **cruzado** |

### A.4 El PC recibe `169.254.x.x`

Significa que **no llegó DHCP**. Revisa en orden:

1. ¿El servidor tiene IP `10.10.40.10` y gateway `10.10.40.1`?
2. ¿El pool correcto existe y su **Default Gateway** es la IP de la subinterfaz?
3. ¿La subinterfaz tiene `ip helper-address 10.10.40.10`?
4. ¿La VLAN del puerto del PC es la correcta? (`show vlan brief`)
5. ¿El troncal permite esa VLAN? (`show interfaces trunk`)
6. ¿El servidor responde a `ping` desde el router? (`ping 10.10.40.10`)

### A.5 Hay ping local pero no a Internet

| Causa | Verificación | Solución |
|---|---|---|
| Falta ruta por defecto | `show ip route` en R-CORE | `ip route 0.0.0.0 0.0.0.0 200.1.1.1` |
| Falta NAT | `show ip nat translations` | Configura `ip nat inside/outside` y `ip nat inside source list 1 interface Gi0/0 overload` |
| Falta ruta de vuelta en el ISP | `show ip route` en ISP | `ip route 0.0.0.0 0.0.0.0 200.1.1.2` |
| La ACL de salida bloquea | `show access-lists` | Revisa el orden de `OUTSIDE-IN` |

### A.6 OSPF no forma vecinos

| Causa | Solución |
|---|---|
| Distinta área | Ambos deben estar en `area 0` |
| Distinta máscara en el enlace | `10.255.0.0/30` en ambos extremos |
| Interfaz `shutdown` | `no shutdown` |
| Cable incorrecto | Router ↔ router = **cruzado** |
| Falta `network` del enlace | Agrega `network 10.255.0.0 0.0.0.3 area 0` |

Comprueba con `show ip ospf neighbor`: debe decir `FULL`, no `INIT` ni `EXSTART`.

### A.7 El WiFi no aparece o no conecta

| Causa | Solución |
|---|---|
| El AP está apagado | `Port Status: On` |
| SSID distinto (mayúsculas) | Debe ser exactamente `ANDES-CORP` / `ANDES-GUEST` |
| Clave incorrecta | `AndesNet2026` / `Invitados2026` |
| Banda incompatible | `AP-AC1` trabaja en 5 GHz: el cliente debe soportar esa banda |
| Fuera de cobertura | Acerca el cliente al AP o sube `Coverage Range` |
| El cliente no tiene interfaz inalámbrica | Usa `Smartphone-PT` o `TabletPC-PT` (WiFi integrado); `Laptop-PT` requiere módulo |
| El canal no es válido | Usa `6` (2.4 GHz) y `36` (5 GHz), o `Auto` |

### A.8 El invitado llega a la red interna

1. `show access-lists` en `R-CORE`: revisa los contadores.
2. `show running-config interface Gi0/1.30`: debe tener `ip access-group GUEST-IN in`.
3. El orden importa: los `deny` hacia `10.10.0.0/16`, `10.20.0.0/16`, `10.30.0.0/16` y `10.255.0.0/16` van **antes** de los `permit`.
4. Recuerda que la ACL es **extendida** y se aplica **in** en la subinterfaz de invitados.

### A.9 `crypto key generate rsa` falla

- Falta `hostname` o `ip domain-name`: configúralos primero.
- En algunos switches 2960 de PT el comando no existe: es una limitación de la imagen. **Omite SSH en ese switch** y usa la consola. En los routers 2911 sí funciona.

### A.10 La CLI se queda "colgada" al escribir un comando mal

PT intenta resolver el comando como nombre DNS. Solución:

```text
configure terminal
no ip domain-lookup
end
```

O espera 30 segundos y presiona `Ctrl+Shift+6`.

### A.11 El servidor web no abre

- ¿HTTP/HTTPS en **On**? (Services → HTTP)
- ¿El DNS resuelve? Prueba primero por IP: `http://10.10.40.10`
- ¿El PC tiene el DNS `10.10.40.10`?
- En PT, el navegador a veces requiere recargar (`F5` o el botón de recarga).

### A.12 Todo funciona pero al reabrir el archivo no

No guardaste. `Ctrl+S`, cierra y vuelve a abrir. Si el problema persiste, revisa que hayas guardado sobre `Trabajo de Redes.pkt` y no sobre una copia.

### A.13 Al escribir `enable` pide `Password:`

Es correcto: la guía configura `enable secret AndesEnable2026` en todos los routers y
switches (Fases 3 y 4). Escribe la clave tal cual, respetando mayúsculas:

```text
enable
Password: AndesEnable2026
```

No se ve nada mientras escribes; es normal. Si no la recuerdas, prueba `AndesEnable2026`
y confirma que el teclado no esté en mayúsculas fijas. Para dejar de pedirla:

```text
enable
AndesEnable2026
configure terminal
no enable secret
end
write memory
```

> ⚠️ Quitar la contraseña de `enable` deja el equipo sin protección de acceso. Hazlo solo
> si el docente lo pide o si es un archivo de práctica; en el informe se asume que está
> configurada.

### A.14 `SRV-01` no hace ping a `10.10.40.1`

Es la primera prueba de la Fase 5. Como el servidor y su gateway están en la **misma
subred**, un fallo aquí es de **capa 2** (VLAN 40, puerto o cable) o de la IP del
servidor: **no intervienen OSPF, NAT ni ACL**. Revisa en este orden:

1. **Modo Realtime.** Si estás en **Simulation**, los paquetes quedan detenidos y el ping
   muestra `Request timed out`. Pulsa el botón del reloj para volver a **Realtime**, o
   pulsa **Play** para ejecutar la simulación. Espera ~30 s si acabas de encender.
2. **IP del servidor.** `SRV-01` → **Desktop** → **IP Configuration** → opción **Static**
   (no DHCP). Debe tener `10.10.40.10`, máscara `255.255.255.0` y gateway `10.10.40.1`.
   Compruébalo en el Command Prompt del servidor con `ipconfig`. Si ves `169.254.x.x`, el
   servidor quedó en DHCP y no hay pool para la VLAN 40.
3. **Puerto correcto.** El cable debe llegar a `SW-CORE FastEthernet0/5`. En `SW-CORE`:

   ```text
   show interfaces status
   show vlan brief
   ```

   `Fa0/5` debe aparecer `connected` y dentro de la **VLAN 40**. Si está en `VLAN 1`, en
   `disabled` o `notconnect`, el problema es el puerto o el cable (los puertos `Fa0/7-24` y
   `Gi0/1-2` están apagados por la configuración).

4. **Troncal.** En `SW-CORE`, `show interfaces trunk`: `Fa0/1` debe estar en `trunking` y
   la VLAN 40 debe figurar entre las VLAN permitidas y activas.
5. **Subinterfaz del router.** En `R-CORE`:

   ```text
   show ip interface brief
   show running-config interface GigabitEthernet0/1.40
   ```

   Debe aparecer `Gi0/1.40  10.10.40.1  YES manual up  up` y el bloque debe contener
   `encapsulation dot1Q 40` y `ip address 10.10.40.1 255.255.255.0`. Comprueba también
   que `Gi0/1` esté `up/up` (sin `shutdown`).
6. **Prueba inversa.** Desde `R-CORE`: `ping 10.10.40.10`. Si responde, el fallo está en el
   servidor (IP, máscara o modo DHCP); si no responde, está en el tramo switch–router
   (pasos 3 a 5).

| Síntoma | Causa más probable | Solución |
|---|---|---|
| `Request timed out` en modo Simulation | La simulación está en pausa | Volver a Realtime o pulsar Play |
| `ipconfig` muestra `169.254.x.x` | El servidor quedó en DHCP | Poner la IP en **Static** |
| `Fa0/5` en VLAN 1 | No se aplicó `switchport access vlan 40` | Reaplicar el bloque de `Fa0/5` |
| `Fa0/5` en `disabled` | Puerto apagado por el `shutdown` del rango | `interface Fa0/5` → `no shutdown` |
| `Gi0/1.40` en `down` | Falta `no shutdown` en `Gi0/1` o VLAN mal encapsulada | Revisar la subinterfaz |
| Responde el router pero no el servidor | Máscara o gateway mal escritos | Corregir la IP del servidor |

### A.15 Una prueba falla hasta guardar, cerrar y reabrir el archivo

Packet Tracer a veces arranca un servicio (DHCP, DNS, HTTP) o una interfaz virtual con el
estado anterior del archivo. Si una prueba falla pero la configuración es correcta:

1. `Ctrl+S` para guardar.
2. Cierra Packet Tracer por completo.
3. Abre de nuevo `Trabajo de Redes.pkt`.
4. Repite la prueba. Lo habitual es que ahora responda.

Si tras reabrir sigue fallando, el problema sí está en la configuración: vuelve a la lista
del Anexo A que corresponda.

---

## Anexo B — Controlador WLC (opcional)

> ⚠️ **No es necesario para la nota.** El diseño usa APs autónomos porque el `WLC-2504` de PT 9.0.1 **solo se administra por interfaz web** (no por CLI ni por la pestaña Config), y eso agrega pasos frágiles. El informe lo explica como mejora.

Si aun así quieres intentarlo:

1. Coloca un `WLC-2504` conectado a `SW-CORE` en un puerto de acceso de la VLAN 10.
2. En la pestaña **Config**, asígnale IP `10.10.10.250/24`, gateway `10.10.10.1`.
3. Desde `PC-ADM`, abre el navegador en `http://10.10.10.250`.
4. Credenciales típicas de laboratorio: `admin` / `admin` (cámbialas si el equipo lo pide).
5. Crea dos WLAN: `ANDES-CORP` (VLAN 20, WPA2-PSK) y `ANDES-GUEST` (VLAN 30, WPA2-PSK).
6. Los APs deben ser **LAP** (`LAP-PT` / `3702i`), no autónomos, y deben recibir IP por DHCP y "unirse" al WLC.

> 💡 Si el WLC no responde o los LAP no se unen, no pierdas tiempo: vuelve a los APs autónomos. La red funciona igual y el informe ya cubre el tema.

---

## Anexo C — Comandos de verificación

| Comando | Dónde | Qué muestra |
|---|---|---|
| `show ip interface brief` | Router/switch | Estado e IP de cada interfaz |
| `show ip route` | Router | Tabla de rutas |
| `show ip ospf neighbor` | Router | Vecinos OSPF y estado |
| `show ip protocols` | Router | Protocolos de enrutamiento activos |
| `show ip nat translations` | R-CORE | Traducciones NAT activas |
| `show ip nat statistics` | R-CORE | Contadores de NAT |
| `show access-lists` | Router | ACLs y contadores de coincidencias |
| `show vlan brief` | Switch | VLAN y puertos asignados |
| `show interfaces trunk` | Switch | Troncales y VLAN permitidas |
| `show interfaces status` | Switch | Estado y VLAN de cada puerto |
| `show port-security` | Switch | Puertos protegidos y MAC aprendidas |
| `show port-security interface Fa0/2` | Switch | Detalle de port-security |
| `show mac address-table` | Switch | Tabla de direcciones MAC |
| `show running-config` | Todos | Configuración actual |
| `show startup-config` | Todos | Configuración guardada |
| `show version` | Todos | Modelo, IOS y memoria |
| `ping <ip>` | Todos | Prueba de conectividad |
| `tracert <ip>` | PC | Ruta hasta el destino |
| `ipconfig /all` | PC | IP, máscara, gateway, DNS, MAC |
| `nslookup <nombre>` | PC | Resolución DNS |
| `ssh -l admin <ip>` | PC | Prueba de SSH |

---

## Anexo D — Resumen de direccionamiento y credenciales

### D.1 Interfaces de los routers

| Equipo | Interfaz | IP | Máscara | Descripción |
|---|---|---|---|---|
| ISP | Gi0/0 | 200.1.1.1 | 255.255.255.252 | Hacia R-CORE |
| ISP | Lo0 | 8.8.8.8 | 255.255.255.255 | Internet simulada |
| R-CORE | Gi0/0 | 200.1.1.2 | 255.255.255.252 | WAN ISP (NAT outside) |
| R-CORE | Gi0/1 | — | — | Troncal a SW-CORE |
| R-CORE | Gi0/1.10 | 10.10.10.1 | 255.255.255.0 | VLAN 10 |
| R-CORE | Gi0/1.20 | 10.10.20.1 | 255.255.255.0 | VLAN 20 |
| R-CORE | Gi0/1.30 | 10.10.30.1 | 255.255.255.0 | VLAN 30 |
| R-CORE | Gi0/1.40 | 10.10.40.1 | 255.255.255.0 | VLAN 40 |
| R-CORE | Gi0/1.99 | 10.255.1.1 | 255.255.255.252 | Tránsito satélite |
| R-CORE | Gi0/2 | 10.255.0.1 | 255.255.255.252 | Microondas |
| R-B | Gi0/0 | 10.255.0.2 | 255.255.255.252 | Microondas |
| R-B | Gi0/1.10 | 10.20.10.1 | 255.255.255.0 | Gestión sucursal |
| R-B | Gi0/1.50 | 10.20.50.1 | 255.255.255.0 | Usuarios sucursal |
| R-REM | Gi0/0 | 10.255.1.2 | 255.255.255.252 | Enlace satelital |
| R-REM | Gi0/1 | 10.30.60.1 | 255.255.255.0 | LAN remota |

### D.2 Equipos finales

| Equipo | IP | Modo | VLAN | Gateway |
|---|---|---|---|---|
| PC-ADM | 10.10.10.10 | Estático | 10 | 10.10.10.1 |
| PRN-01 | 10.10.20.50 | Estático | 20 | 10.10.20.1 |
| SRV-01 | 10.10.40.10 | Estático | 40 | 10.10.40.1 |
| PHONE-02 | DHCP (10.10.20.100) | DHCP | 20 (WiFi) | 10.10.20.1 |
| PHONE-01 | DHCP (10.10.30.100) | DHCP | 30 (WiFi) | 10.10.30.1 |
| PC-B1 | DHCP (10.20.50.100) | DHCP | 50 | 10.20.50.1 |
| LAP-REM | DHCP (10.30.60.100) | DHCP | — | 10.30.60.1 |

### D.3 Credenciales del laboratorio

| Servicio | Usuario | Clave |
|---|---|---|
| Enable (routers/switches) | — | `AndesEnable2026` |
| SSH | `admin` | `AndesAdmin2026` |
| WiFi corporativo | — | `AndesNet2026` |
| WiFi invitados | — | `Invitados2026` |

> ⚠️ Estas claves son **solo para el laboratorio**. En un entorno real deben ser largas, únicas y guardarse en un gestor de contraseñas.

### D.4 Enlaces

| Tipo de cable (PT) | Cantidad | Detalle |
|---|---|---|
| **Copper Straight-Through** (directo) | 10 | ISP–R-CORE, R-CORE–SW-CORE, SW-CORE–SRV-01, SW-A1–PC-ADM, SW-A1–PRN-01, SW-A1–AP-N1, SW-A2–AP-AC1, R-B–SW-B, SW-B–PC-B1, SAT-GEO–R-REM |
| **Copper Cross-Over** (cruzado) | 5 | SW-CORE–SW-A1, SW-CORE–SW-A2, SW-CORE–SAT-GEO, R-CORE–R-B, R-REM–LAP-REM |
| **Inalámbrico** (sin cable) | 2 | PHONE-02–AP-N1, PHONE-01–AP-AC1 |

---

## Glosario mínimo

| Término | Significado |
|---|---|
| **VLAN** | Red lógica separada dentro del mismo switch |
| **Trunk** | Enlace que transporta varias VLAN etiquetadas (802.1Q) |
| **Router-on-a-stick** | Un router con subinterfaces para enrutar varias VLAN por un solo cable |
| **SVI** | Interfaz virtual de un switch (para administrarlo) |
| **DHCP** | Protocolo que entrega IP automáticamente |
| **DNS** | Traduce nombres (`www.andesnet.local`) a IP |
| **NAT/PAT** | Traduce direcciones privadas a una pública para salir a Internet |
| **OSPF** | Protocolo de enrutamiento dinámico entre routers |
| **ACL** | Lista de control de acceso (permite/deniega tráfico) |
| **Port-security** | Limita qué MAC puede conectarse a un puerto |
| **SSH** | Acceso remoto cifrado a routers y switches |
| **WPA2-PSK** | Seguridad WiFi con clave compartida |
| **SSID** | Nombre de la red WiFi |
| **EIRP** | Potencia efectiva radiada (antena + equipo) |
| **GEO / LEO** | Satélite geoestacionario / de órbita baja |

---

**Fin de la guía.** Si llegaste hasta aquí con las 15 casillas marcadas, tu `.pkt` está completo. Ahora revisa el informe (`informe/informe.pdf`) y la presentación (`presentacion/presentacion.pdf`) para la defensa.
