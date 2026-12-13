# Informe AndesNet — resumen y compilación

Este directorio contiene el **informe técnico** del trabajo final de Redes de Computadoras
y todo lo necesario para regenerar el PDF.

| Archivo | Qué es |
|---|---|
| `informe.tex` | Fuente LaTeX del informe (35 páginas) |
| `informe.pdf` | PDF compilado, listo para entregar |
| `grfext.sty` | Stub local de un paquete que esta instalación de MiKTeX no trae |

---

## 1. ¿De qué trata el informe?

Diseño e implementación de **AndesNet**, una red corporativa de tres sedes (Quito,
Guayaquil y la Amazonía) construida en **Cisco Packet Tracer 9.0.1**. El documento cubre
las cinco partes de la asignatura:

1. **Topología, cableado estructurado, materiales y presupuesto.**
   Diseño jerárquico de tres niveles, norma TIA/EIA-568, WiFi 4 a WiFi 7 (evolución,
   bandas de 2.4/5/6 GHz, canales, EIRP), antenas y site survey, radioenlace de
   microondas a 11 GHz y 12 km (balance de potencias y zona de Fresnel), satélites
   GEO/LEO, y presupuesto referencial con IVA y contingencia.
2. **Direccionamiento, VLAN, enrutamiento y ACL.**
   Subredes privadas RFC 1918, cinco VLAN en la sede central, troncales 802.1Q,
   router-on-a-stick, OSPF de área 0, NAT/PAT hacia el ISP y listas de control de acceso
   para invitados, red corporativa y borde.
3. **Amenazas, controles y política de acceso.**
   Modelo y catálogo de amenazas, controles técnicos (port-security, SSH v2, WPA2,
   segmentación), política de acceso y lista de endurecimiento.
4. **Análisis de riesgos y plan de recuperación.**
   Inventario de activos, matriz de riesgos (probabilidad × impacto), análisis de impacto
   al negocio (BIA), plan de continuidad, respaldos y pruebas del plan.
5. **Servicios de red.**
   DHCP con relay (`ip helper-address`), DNS interno (`www.andesnet.local`), HTTP/HTTPS
   y respaldo de configuraciones por TFTP.

Cierra con un **plan de pruebas integral de 26 casos** (10 de conectividad, 8 de
servicios y 8 de seguridad), conclusiones, recomendaciones, bibliografía IEEE, anexo de
direccionamiento completo y glosario.

> El informe declara las limitaciones de Packet Tracer: no existen WiFi 6/7, antenas
> reales ni satélites. Esos temas se calculan y justifican en el texto, y en el `.pkt` se
> representan con dispositivos equivalentes (AP 802.11n/ac y un switch 2960 de tránsito
> para el tramo satelital).

---

## 2. Requisitos

- **MiKTeX** o **TeX Live** con `pdflatex`.
- Paquetes usados: `babel-spanish`, `geometry`, `booktabs`, `longtable`, `tabularx`,
  `float`, `xcolor`, `listings`, `tikz`, `hyperref`, `fancyhdr`, `enumitem`, `caption`,
  `amsmath`, `lmodern`.
- No hace falta conexión a Internet: todo lo que se usa ya está instalado.
- **No borres `grfext.sty`**: LaTeX lo busca al cargar `tikz` y, si falta, la compilación
  se detiene con "File `grfext.sty' not found". Es un stub vacío porque el informe solo
  usa gráficos vectoriales (no imágenes externas).

---

## 3. Generar el PDF del informe

Abre una terminal **en esta carpeta** (`informe`) y ejecuta `pdflatex` dos veces. La
segunda pasada es necesaria para que el índice, las listas de tablas/figuras y las
referencias queden actualizados.

### PowerShell (Windows)

```powershell
cd "C:\Users\Admin\Documents\Escuela\Redes Trabajo Final\informe"
pdflatex -interaction=nonstopmode informe.tex
pdflatex -interaction=nonstopmode informe.tex
```

### Símbolo del sistema (cmd)

```bat
cd /d "C:\Users\Admin\Documents\Escuela\Redes Trabajo Final\informe"
pdflatex -interaction=nonstopmode informe.tex
pdflatex -interaction=nonstopmode informe.tex
```

### Linux / macOS

```bash
cd informe
pdflatex -interaction=nonstopmode informe.tex
pdflatex -interaction=nonstopmode informe.tex
```

Resultado: `informe.pdf` (35 páginas). Si quieres que se detenga en el primer error y no
siga generando un PDF incompleto:

```powershell
pdflatex -halt-on-error -interaction=nonstopmode informe.tex
```

### Verificación rápida

```powershell
# Número de páginas
pdfinfo informe.pdf | Select-String "Pages"

# Buscar texto en el PDF (útil para comprobar cambios)
pdftotext informe.pdf - | Select-String "23 376"
```

### Limpiar archivos auxiliares

```powershell
Remove-Item informe.aux, informe.log, informe.toc, informe.lof, informe.lot, informe.out -ErrorAction SilentlyContinue
```

> `informe.pdf` se regenera siempre; los `.aux`, `.toc`, `.lof`, `.lot`, `.out` y `.log`
> son auxiliares y se pueden borrar sin problema.

---

## 4. Generar la presentación

La presentación Beamer vive en la carpeta hermana `presentacion` y produce 18
diapositivas en 16:9. También necesita dos pasadas (la barra de progreso y el índice usan
el `.toc`).

```powershell
cd "C:\Users\Admin\Documents\Escuela\Redes Trabajo Final\presentacion"
pdflatex -interaction=nonstopmode presentacion.tex
pdflatex -interaction=nonstopmode presentacion.tex
```

Resultado: `presentacion.pdf` (18 páginas). Verificación:

```powershell
pdfinfo presentacion.pdf | Select-String "Pages"
```

La presentación usa el tema **metropolis**. Con `pdflatex` aparece el aviso
"You need to compile with XeLaTeX or LuaLaTeX": es informativo, el PDF se genera bien con
las fuentes de respaldo. Si tienes XeLaTeX o LuaLaTeX instalado, puedes usarlos para
obtener la tipografía Fira del tema:

```powershell
xelatex -interaction=nonstopmode presentacion.tex
xelatex -interaction=nonstopmode presentacion.tex
```

---

## 5. Problemas comunes

| Síntoma | Causa y solución |
|---|---|
| `File 'grfext.sty' not found` | Falta el stub local; restáuralo en esta carpeta |
| El índice o los números de página salen desactualizados | Ejecuta `pdflatex` una segunda vez |
| `! LaTeX Error: File '...sty' not found` | Instala el paquete con MiKTeX Console o TeX Live Manager |
| El PDF se genera pero con texto raro | Revisa la codificación del `.tex`: debe ser UTF-8 (con o sin BOM) |
| Avisos de `Overfull \hbox` | Son menores (≤3 pt); no impiden la entrega |
| `pdflatex: major issue: ... MiKTeX updates` | Aviso de MiKTeX sin conexión; ignóralo |

---

## 6. Orden recomendado de trabajo

1. Editar `informe.tex`.
2. Compilar dos veces y revisar `informe.pdf`.
3. Si el cambio afecta cifras, cifras del presupuesto o la topología, actualizar también
   `../presentacion/presentacion.tex` y recompilar la presentación.
4. Mantener sincronizados `README.md` (guía de Packet Tracer), informe y presentación.
