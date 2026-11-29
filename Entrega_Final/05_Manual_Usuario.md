# Manual de usuario — Sistema DSM (Entrega Final)

**Proyecto:** Sistema de Memoria Compartida Distribuida (DSM) con paginación bajo demanda y coherencia MSI
**Curso:** IC-6600 Principios de Sistemas Operativos
**Entregable:** Entrega Final — Demo en vivo
**Interfaz principal:** `./dsm.sh` (menú interactivo). Alternativa para WSL/loopback: `lab.sh`.
**Versión:** 1.1 (28 de noviembre de 2026)

---

## 1. Requisitos

- **Sistema operativo:** Linux (probado en Linux Mint 22.3 y WSL2; Ubuntu 24.04 y Debian 12 también funcionan). macOS no está soportado.
- **Compilador:** `gcc` con soporte C11 (`gcc --version`).
- **Librerías:** `pthreads`, `librt`, `libm` (incluidas en glibc; en Alpine instalar `build-base`).
- **Red:** una sola máquina basta para WSL/loopback; 2 PCs mínimo para el laboratorio; hasta 4 PCs para la demo final.
- **Herramientas opcionales:** `ss` (iproute2), `nc`, `curl`, `make`.

Verificación rápida:

```bash
gcc --version
make --version
ss -V
curl --version | head -1
```

---

## 2. Obtener y preparar el proyecto

```bash
git clone https://github.com/TSebas12/ProyectoSO-DSM-SistemaDeMemoriaCompartidaDistribuida.git
cd ProyectoSO-DSM-SistemaDeMemoriaCompartidaDistribuida/Entrega_Final/codigo
chmod +x dsm.sh lab.sh build.sh
```

No edite los archivos `config/*.conf` a mano: `./dsm.sh` (opción 1) los actualiza y mantiene consistentes entre PCs.

---

## 3. Menú principal (`./dsm.sh`)

Al ejecutar `./dsm.sh` aparece un menú con 11 opciones:

| Opción | Acción |
|---|---|
| 1 | Configurar IPs y topología (2, 3 o 4 PCs). |
| 2 | Elegir rol de esta máquina (A/B/C/D). |
| 3 | Compilar `dsm_node` y `dsmctl`. |
| 4 | Arrancar el nodo escuchando. |
| 5 | Arrancar el nodo con una aplicación. |
| 6 | Consultar estado (nodos, stats, páginas, objetos, directorio global). |
| 7 | Ver el log de este nodo. |
| 8 | Detener los nodos (SIGTERM → SIGKILL, verifica el puerto). |
| 9 | Diagnóstico de red (IPs, procesos, puertos con PID/proceso, alcance al peer). |
| 10 | Forzar liberación de puertos (SIGKILL directo). |
| 0 | Salir. |

El estado (rol, IPs, topología) se guarda en `.dsm_state` (ignorado por Git) y se carga al volver a abrir el menú.

---

## 4. Topología y puertos

| Rol | Nodo | Puertos | Config |
|---|---|---|---|
| A | 0 (home) | 27300–27303 | `config/node0.conf` |
| B | 1 | 27304–27307 | `config/node1.conf` |
| C | 2 | 27308–27311 | `config/node2.conf` |
| D | 3 | 27312–27315 | `config/node3.conf` |

Fórmula: `base = 27300 + 4 * node_id`. El rango total de la pareja #3 es `27300–27399`.

Tablas de nodos:

- `config/nodes.conf`: 4 nodos (loopback).
- `config/nodes_2.conf`: 2 nodos (estable para `demo`, `file`, `counter`, `bench`, `evict`).
- `config/nodes_3.conf`: 3 nodos.

La barrera de cada aplicación cuenta los nodos declarados en el archivo que se pasa con `--nodes`.

---

## 5. Flujo de trabajo en el laboratorio

### 5.1 Configurar IPs y topología (opción 1)

En **todas las PCs**, con los mismos valores. Ejemplo para 2 PCs (usar las IP reales del laboratorio; las de la tabla son de ejemplo, RFC 5737):

```
Topología: 2
IP de la máquina A (home, nodo 0): <IP_PC1>
IP de la máquina B (cliente, nodo 1): <IP_PC2>
```

**Referencia histórica:** En la campaña de validación del 28 de noviembre de 2026 se utilizaron las IPs reales `192.168.18.218` (PC1, nodo 0, home) y `192.168.18.232` (PC2, nodo 1, cliente).

Esto regenera `config/nodes_2.conf`, `nodes_3.conf` y actualiza el `seed_host` de los nodos 1–3 al IP de A.

### 5.2 Elegir rol (opción 2)

- PC A: rol **A** (home / nodo 0).
- PC B: rol **B** (cliente / nodo 1).
- PC C: rol **C** (cliente / nodo 2).
- PC D: rol **D** (cliente / nodo 3).

### 5.3 Compilar (opción 3)

Genera `dsm_node` y `dsmctl`. Si falla, revise que `gcc` y las cabeceras estén instaladas.

### 5.4 Arrancar y ejecutar (opción 5)

1. Arranque primero la **PC A** (home).
2. Dentro de los 2 minutos siguientes, arranque las demás PCs con la **misma aplicación**.
3. Elija la aplicación en todas las máquinas.

La barrera de cada aplicación espera como máximo 60 s (la demo usa 120 s). Si un nodo arranca tarde, la aplicación termina con el mensaje `fallo la barrera '<etapa>'`.

### 5.5 Consultar estado (opción 6)

Ejecuta en el nodo local: `nodes`, `stats`, `pages` (primeras 15) y `objects`. Si se configuraron IPs, también consulta el directorio global en el home (`./dsmctl --host <IP_PC1> --port 27301 dir`).

### 5.6 Ver logs (opción 7)

Muestra las últimas 40 líneas de `logs/dsm-nodeN.log`.

### 5.7 Detener (opción 8)

Envía SIGTERM, espera 2 s, SIGKILL a los que queden, y verifica con `ss -ltn` que el puerto base del rol quedó libre. Si sigue ocupado, muestra PID y proceso y la orden `sudo kill -9 <PID>`.

### 5.8 Diagnóstico (opción 9)

Muestra IPs locales, procesos `dsm_node`, puertos 27300–27315 con PID/proceso, alcance TCP a los peers (puertos 27300–27306) y espacio en disco.

### 5.9 Validar configuración (opción "Validar configuración")

Ejecuta `./dsmctl --config ... config` y muestra la **huella de configuración** (`cluster_hash`). Todas las PCs deben mostrar la misma huella; si difiere, el clúster no arrancará correctamente (error `DSM_ERR_CONFIG_MISMATCH`).

---

## 6. Comandos CLI (`dsmctl`)

```bash
./dsmctl --config config/node0.conf nodes      # tabla de nodos
./dsmctl --config config/node0.conf stats      # estadísticas
./dsmctl --config config/node0.conf pages      # páginas locales
./dsmctl --config config/node0.conf dir        # directorio global (solo home)
./dsmctl --config config/node0.conf objects    # objetos asignados
./dsmctl --config config/node0.conf info       # info del nodo
./dsmctl --config config/node0.conf ping       # pong
./dsmctl --config config/node0.conf config     # huella + parámetros
./dsmctl --config config/node0.conf help       # ayuda
```

Consultar un nodo remoto:

```bash
./dsmctl --host <IP_PC1> --port 27301 nodes
./dsmctl --host <IP_PC1> --port 27301 config
```

---

## 7. Panel web

Cada nodo expone un panel HTTP de solo lectura en `web_port` (A: 27303, B: 27307, C: 27311, D: 27315):

```bash
curl -s http://<IP_PC1>:27303/            # HTML
curl -s http://<IP_PC1>:27303/stats.json  # JSON
```

También se puede abrir en un navegador. El panel muestra estadísticas y contadores del nodo.

---

## 8. Aplicaciones y salidas esperadas

### 8.1 `demo` (2 nodos)

**Comando:** `./dsm.sh` → opción 5 → `demo`.

**Salida esperada (nodo 0):**
```
nodo 0: escribio la pagina 0: 'hola desde el nodo 0'
nodo 0: tras el writeback, pagina 0 -> 'hola desde el nodo 1'
nodo 0: demo: fallos=2 lecturas_remotas=1 escrituras_remotas=1 invalidaciones_enviadas=1 reenvios=1
```

**Nodo 1:** `fallos=2`, 1 lectura y 1 escritura remotas, `errores=0`.

**Qué demuestra:** una página compartida, lectura remota (I→S), escritura remota (S→M con invalidación), writeback (M→S) y reenvío.

### 8.2 `matrices` (2 o 4 nodos)

**Comando:** `./dsm.sh` → opción 5 → `matrices` → tamaño (64 o 192).

**Salida esperada (nodo 0, 64×64, 2 nodos):**
```
nodo 0: matrices 64x64, filas 0..32, 1.72 ms
nodo 0: matrices verificacion: OK (0 discrepancias)
```

**Nodo 1:** `filas 32..64`, `16.82 ms`, `verificacion: OK (0 discrepancias)`.

**Con 4 nodos y 192×192:** 4 bloques de filas; verificación OK en los 4. Latencia mayor por red.

**Qué demuestra:** asignación determinista (mismo `page_base` en todos), coherencia MSI en lectura/escritura, verificación de datos.

### 8.3 `file` (2 nodos)

**Comando:** `./dsm.sh` → opción 5 → `file` → tamaño (1048576 por defecto) o ruta de archivo.

**Salida esperada (nodo 0):**
```
nodo 0: file: patron sintetico de 1048576 bytes
nodo 0: file: checksum completo = 0xc2dc9dc5, 2 bloques, OK
```

**Nodo 1:** `tramo 524288..1048576 checksum 0x21fc9dc5`.

**Con datos reales:** `./dsm_node --config config/node0.conf --nodes config/nodes_2.conf --app file --file datos/mi_archivo.txt`

**Qué demuestra:** archivo de 1 MB compartido; cada nodo calcula el checksum de su tramo; el nodo 0 verifica todos los bloques.

### 8.4 `counter` (2 nodos)

**Comando:** `./dsm.sh` → opción 5 → `counter` → iters (100) → threads (2).

**Salida esperada (nodo 0):**
```
nodo 0: counter: suma = 400, esperado = 400, OK
```

**Nodo 1:** `2 hilos x 100 incrementos`.

**Con alta contención:** `--iters 2000 --threads 4` → `suma = 16000, esperado = 16000, OK` (tras la mitigación de una página por nodo).

**Qué demuestra:** coherencia MSI con falsos compartidos; invalidaciones entre nodos.

### 8.5 `bench` (2 nodos)

**Comando:** `./dsm.sh` → opción 5 → `bench`.

**Salida esperada (nodo 0):**
```
nodo 0: bench: lectura local 0.06 us/op, remota 932.72 us/op, escritura remota 680.84 us/op
```

**Métricas derivadas:** throughput 15–31 MB/s lectura remota, 18–34 MB/s escritura remota.

**Qué demuestra:** latencia de fallo de página, transferencia de 4 KB por red, throughput.

### 8.6 `evict` (2 nodos)

**Comando:** `./dsm.sh` → opción 5 → `evict` → pages (64) → frames (32).

**Salida esperada (nodo 0):**
```
nodo 0: evict: expulsiones=100 sucias=46 swap=409600 bytes residentes=32 libres=0 (suma 0)
```

**Nodo 1:** `expulsiones=66 sucias=5 swap=0 bytes residentes=32 libres=0`.

**Qué demuestra:** expulsión LRU, swap en el home, presión de memoria, verificación de datos (suma 0).

### 8.7 `chat` (2, 3 o 4 nodos)

**Comando:** `./dsm.sh` → opción 5 → `chat` → nick (A/B/C/D).

**Uso:**
```
> hola desde A
[nodo B] hola desde A
> /nick A
> /help
> /quit
```

**Qué demuestra:** texto libre entre nodos, coherencia MSI con seqlock, 2/3/4 PCs.

### 8.8 `task` (2 nodos) — Extra 1

**Comando:** `./dsm.sh` → opción 5 → `task` → size (1000000 por defecto).

**Salida esperada (nodo 0, coordinador):**
```
nodo 0 (coordinador): tarea preparada, N=1000000 elementos
nodo 0 (trabajador): 500000 items, parcial=16641675.000001, tiempo=23034 us
nodo 1 (trabajador): 500000 items, parcial=16641675.000001, tiempo=8452997 us

nodo 0 (coordinador): total paralelo=33283350.000003, total secuencial=33283349.999993, diff=9.95e-06, tol=3.33e-02, OK
  speedup=0.01x, balance=366.98, overhead_seq=42824 us
```

**Nodo 1:** `task: porcion 500000..1000000 completada (8452997 us)`.

**Estado:** **IMPLEMENTADO Y VALIDADO** (28 nov 2026). Extra 1 — Ejecución distribuida de procesos.

**Correcciones aplicadas (28 nov 2026):**
- **Tolerancia numérica:** se reemplazó la tolerancia absoluta fija `1e-6` por una tolerancia combinada absoluta + relativa:
  ```c
  double diff = fabs(parallel - sequential);
  double tol = 1e-6 + 1e-9 * fmax(fabs(parallel), fabs(sequential));
  if (diff > tol || !isfinite(parallel) || !isfinite(sequential)) {
      ok = 0;
  }
  ```
  Para sumas ~33M, `tol ≈ 0.033`, cubriendo el error de redondeo IEEE 754 (~1e-5).
- **Barrera final:** eliminada tras análisis. La barrera 2 ya garantiza la publicación de parciales; la barrera final causaba deadlock bajo presión de memoria (PC2 esperaba 180s mientras PC1 saturaba thread pool con page faults en la verificación secuencial). Otras apps no tienen barrera final tras verificación.

**Validación en 2 nodos físicos (28 nov 2026):**
- Task 10s: `diff=9.95e-06 < tol=3.33e-02` → OK, exit 0 ambos nodos, sin timeout.
- Task 30s: mismo resultado, exit 0 ambos nodos.
- Regresión completa: Demo, Counter, Matrices, File, Bench, Evict, Chat → todas APROBADAS.

**Limitación de rendimiento conocida:** El working set de Task con 1M elementos (~8 MB) supera la memoria DSM de 1 MB/nodo, causando thrashing (speedup ~0.01x, balance ~360-470x). La aplicación **completa y valida correctamente**, pero el rendimiento bajo presión de memoria es una limitación del diseño (memoria DSM < working set).

**Qué demuestra:** ejecución distribuida de una tarea (suma de cuadrados), coordinación por barreras, verificación numérica con tolerancia IEEE 754, métricas de speedup y balance de carga.

---

## 9. Datos reales (no solo predefinidos)

El sistema soporta datos arbitrarios:

- **`file --file RUTA`**: cualquier archivo (texto, imagen, video). El nodo 0 lo lee y lo comparte; cada nodo calcula el checksum de su tramo; el nodo 0 verifica todos los bloques.
- **`chat`**: cualquier texto que el usuario escriba se propaga a los demás nodos.
- **`matrices --size N`**: cualquier N (probado 64 y 192).
- **`counter --iters N --threads M`**: cualquier N y M (dentro de límites).
- **`evict --pages P --frames F`**: cualquier P y F.
- **`task --size N`**: cualquier N (por defecto 1 000 000).

**Ejemplo con archivo real:**

```bash
# En nodo 0
./dsm_node --config config/node0.conf --nodes config/nodes_2.conf \
  --app file --file /ruta/a/mi_archivo.txt --size 1048576

# En nodo 1 (misma línea, sin --file)
./dsm_node --config config/node1.conf --nodes config/nodes_2.conf \
  --app file --size 1048576
```

**Verificación externa:** `sha256sum mi_archivo.txt` para comparar con el checksum interno.

---

## 10. Cambio de configuración en medio del proceso

**Comportamiento:** la configuración se lee una sola vez al arrancar. No hay recarga en caliente.

- Si edita el archivo mientras el nodo corre, el proceso no cambia.
- Si reinicia un nodo con otra IP o puerto, los peers siguen con la tabla vieja; la conexión TCP se corta y el sistema falla rápido (`DSM_ERR_CONFIG_MISMATCH` o `DSM_ERR_PEER_DOWN`), no reconecta a la dirección nueva.
- Para cambiar la configuración: detener todos los nodos, actualizarla en todas las PCs, verificar que la tabla sea idéntica (huella), arrancar A primero y luego B/C/D.

**Procedimiento:**

1. Detener todos los nodos (opción 8 en cada PC, o `kill_leftovers`).
2. En cada PC: `./dsm.sh` → opción 1 → configurar IPs y topología.
3. Verificar la huella en todas las PCs: `./dsmctl --config config/nodeN.conf config`.
4. Arrancar A, luego B/C/D dentro de los 2 minutos.
5. Verificar: `./dsmctl --config config/node0.conf nodes` → debe mostrar N nodos.

**Guion para la demo:** mostrar `dsmctl config` en A y B (misma huella), cambiar `page_size` solo en B, arrancar B → error claro de configuración incompatible, restaurar y reiniciar ordenadamente.

---

## 11. Métricas esperadas (para la demo)

| Métrica | 2 PCs (lab) | 4 nodos (loopback) |
|---|---|---|
| Fallos de página (`demo`) | 2 / 2 | 2 / 2 |
| Latencia lectura local | ~0.06 µs | ~0.06 µs |
| Latencia lectura remota | 680–933 µs | 130–280 µs |
| Latencia escritura remota | 680–860 µs | 120–230 µs |
| Throughput lectura remota | — | 15–31 MB/s |
| Throughput escritura remota | — | 18–34 MB/s |
| `matrices 64×64` | 1.72 ms (A) / 16.82 ms (B) | 18/12/12/12 fallos |
| `matrices 192×192` | — | 162/108/108/108 fallos |
| `counter 100×2` | suma = 400 | suma = 400 |
| `evict 64p/32f` | A: 100 exp, 46 sucias, 409600 B swap | 65/93 fallos, 123/61 exp |
| Errores de coherencia | 0 | 0 |

---

## 12. Limitaciones conocidas

El sistema tiene las siguientes limitaciones documentadas:

1. **Home único (nodo 0):** si el home cae, el clúster deja de servir páginas nuevas. No hay elección de home ni replicación de directorio.
2. **Fail-stop estricto:** un timeout de red mata el hilo usuario. No hay reintento transparente ni migración de página.
3. **Swap solo en home:** los clientes no tienen respaldo local.
4. **Backlog de aceptación fijo (128):** bajo ráfaga extrema puede rechazar conexiones transitoriamente.
5. **Panel web sin autenticación:** solo lectura, sin TLS.
6. **Sin compresión ni agrupación:** un RPC por página.
7. **Tamaño de ventana fijo (256 MB):** no redimensionable en caliente.
8. **Máximo 16 nodos:** `DSM_MAX_NODES=16` hardcodeado.
9. **`evict` de 4 nodos con 512 páginas:** no reproducible al 100 %; la configuración estable es 2 nodos con 64 páginas y 32 marcos.
10. **`counter` con contención alta:** con 2000 iteraciones × 4 hilos se observaba pérdida de incrementos por la cesión de propiedad del home (escrituras del home en la ventana de cesión no se propagaban al nuevo dueño). Mitigación implementada: `app_counter` usa una página por nodo (ranuras separadas por página de 4 KB), eliminando la contención entre nodos. El caso de escrituras concurrentes del home durante la cesión sigue documentado como limitación del núcleo. Con `100×2` el resultado es determinista.
11. **Panel web:** implementado, pendiente de verificación en un entorno con cliente HTTP (Alpine no incluye `curl`).
12. **`task` (Extra 1) — Rendimiento bajo presión de memoria:** El working set de 1M elementos (~8 MB) supera la memoria DSM de 1 MB/nodo (256 marcos × 4 KB), causando thrashing masivo. La aplicación **completa y valida correctamente** (tolerancia numérica corregida, barrera final eliminada), pero el rendimiento degrada severamente (speedup ~0.01x, balance ~360-470x). Es una limitación del diseño: memoria DSM (1 MB) < working set de la aplicación (~8 MB).
13. **Tolerancia a fallos de nodo:** no implementada (Extra 2 no realizado). Si un nodo cae, el sistema se bloquea hasta timeout de barrera (180s). No hay failover ni replicación.

---

## 13. Solución de problemas

| Síntoma | Causa probable | Solución |
|---|---|---|
| `el puerto 27300 ya está ocupado` | Nodo anterior no se cerró | Opción 8 (detener) u opción 10 (forzar). |
| `fallo la barrera '<etapa>'` | El otro nodo arrancó tarde o no arrancó | Arrancar A primero y B/C/D dentro de 2 minutos. |
| `no se pudo leer la configuración` | Archivo inexistente o mal formado | Usar `./dsm.sh` opción 1 para regenerar. |
| `configuracion invalida` | Parámetros fuera de rango | Revisar `page_size`, `node_memory`, puertos. |
| `DSM_ERR_CONFIG_MISMATCH` | Configuraciones distintas entre PCs | Comparar huellas con `dsmctl config`; unificar. |
| `DSM_ERR_PEER_DOWN` | Nodo caído o firewall | Verificar IP, puertos abiertos, `./dsm.sh` opción 9. |
| `no se pudo abrir <archivo>` (file) | Ruta incorrecta | Verificar la ruta; usar ruta absoluta. |
| Web no responde | `web_enabled=0` o firewall | Verificar `web_enabled=1` y abrir `web_port`. |
| `matrices: FALLO` | Incoherencia de datos | Repetir la prueba; revisar red. |
| Salida con `\n` literal | Bug de formato en el código | Ya corregido en la versión final. |

---

## 14. Aplicaciones disponibles y estado

| Aplicación | Estado | Validada en campaña física |
|---|---|---|
| `demo` | Implementada | ✅ Sí |
| `matrices` | Implementada | ✅ Sí |
| `file` | Implementada | ✅ Sí |
| `counter` | Implementada | ✅ Sí |
| `bench` | Implementada | ✅ Sí |
| `evict` | Implementada | ✅ Sí |
| `chat` | Implementada | ✅ Sí |
| `task` | Implementada y validada | ✅ Sí (Extra 1) |
| `stress` | Implementada en código | ❌ No validada en campaña física |

**Nota:** `stress` existe en el código (`--app stress`) pero **no se ejecutó en la campaña física** y no debe presentarse como una aplicación validada en la demo.

---

## 15. Extra 1 y Extra 2

| Extra | Descripción | Estado |
|---|---|---|
| **Extra 1** | Ejecución distribuida de procesos (Task) | **IMPLEMENTADO Y VALIDADO** (28 nov 2026) |
| **Extra 2** | Tolerancia a fallos y redundancia | **NO IMPLEMENTADO** (diseño documentado, no implementado) |

**Extra 2** no está implementado. Una tolerancia a fallos mal implementada puede ser peor que no tenerla. El diseño se documenta en la sección 17.3 del informe técnico.

---

## 16. Solución de problemas

| Síntoma | Causa probable | Solución |
|---|---|---|
| `el puerto 27300 ya está ocupado` | Nodo anterior no se cerró | Opción 8 (detener) u opción 10 (forzar). |
| `fallo la barrera '<etapa>'` | El otro nodo arrancó tarde o no arrancó | Arrancar A primero y B/C/D dentro de 2 minutos. |
| `no se pudo leer la configuración` | Archivo inexistente o mal formado | Usar `./dsm.sh` opción 1 para regenerar. |
| `configuracion invalida` | Parámetros fuera de rango | Revisar `page_size`, `node_memory`, puertos. |
| `DSM_ERR_CONFIG_MISMATCH` | Configuraciones distintas entre PCs | Comparar huellas con `dsmctl config`; unificar. |
| `DSM_ERR_PEER_DOWN` | Nodo caído o firewall | Verificar IP, puertos abiertos, `./dsm.sh` opción 9. |
| `no se pudo abrir <archivo>` (file) | Ruta incorrecta | Verificar la ruta; usar ruta absoluta. |
| Web no responde | `web_enabled=0` o firewall | Verificar `web_enabled=1` y abrir `web_port`. |
| `matrices: FALLO` | Incoherencia de datos | Repetir la prueba; revisar red. |
| Salida con `\n` literal | Bug de formato en el código | Ya corregido en la versión final. |

---

## 17. Evidencia para la demo

Capturas y logs recomendados:

1. `./dsm.sh` menú y configuración de IPs.
2. `make` exitoso.
3. Arranque de 2/3/4 nodos (`nodo X: listo`).
4. `dsmctl nodes` mostrando N nodos.
5. `dsmctl stats` y `dsmctl pages`.
5. `dsmctl config` (huella) en dos PCs.
6. Salida de `demo`, `matrices`, `file`, `counter`, `bench`, `evict`, `chat`, `task`.
7. Panel web (`/` y `/stats.json`).
6. `git log --graph --oneline` con commits de ambos.
7. `git shortlog -sn`.

**Convención de nombres:** `EF-2PC-matrices-A.log`, `EF-4PC-chat-B.log`, `EF-4PC-web-A.png`.

---

## 18. Colaboración y autoría

Este proyecto fue desarrollado por:

- **Sebastián Agüero Brenes** (Parte A): Núcleo DSM, coherencia, configuración multi-nodo, informe técnico, integración/PDF, demo técnica.
- **José Daniel Monterrosa Quirós** (Parte B): App `chat`, correcciones de apps, `dsm.sh` multi-nodo, pruebas de laboratorio, evidencia, manual, demo operativa.

Ambos integrantes participan en revisión cruzada, ensayos, defensa individual y cierre.

### 18.1 Trabajo realizado por Daniel Monterrosa (Parte B)

- **B1** App `chat` (texto libre interactivo con seqlock y checksum).
- **B2** Correcciones de apps (`\n` literal, counter layout página por nodo, file con datos reales) y `dsm.sh` multi-nodo (3/4 PCs, roles C/D).
- **B3** Pruebas en 2, 3 y 4 PCs (loopback), evidencia, métricas.
- **B4** Informe técnico §4, §5, §14, §15, §16, §18, §20, §21 + manual final.
- **B5** Demo operativa y defensa.

> **Nota:** Las tareas pendientes del plan original se completaron durante la fase de estabilización y validación final. Esta sección reconoce la contribución académica de ambos integrantes según `PLAN_TRABAJO.md`.

---

## 19. Resumen rápido para la demo (cheat sheet)

```bash
# En cada PC (una vez)
cd ProyectoSO-DSM-SistemaDeMemoriaCompartidaDistribuida/Entrega_Final/codigo
./dsm.sh   # 1) IPs  2) rol  3) compilar

# Arrancar (A primero, luego B/C/D, < 2 min)
./dsm.sh   # 4) arrancar nodo escuchando   (o 5) con app

# Consultar
./dsmctl --config config/node0.conf nodes
./dsmctl --config config/node0.conf stats
./dsmctl --config config/node0.conf config

# Web
curl -s http://<IP_PC1>:27303/stats.json

# Detener
./dsm.sh   # 8) detener   (o 10) forzar
```

**Orden de la demo:** contexto (5 min) → arranque (10 min) → CLI/stats (15 min) → matrices 4 nodos (20 min) → file/video (20 min) → estrés (15 min) → fallo/tolerancia (10 min) → web/cierre (15 min) → preguntas (10 min).

---

*Fin del manual.*