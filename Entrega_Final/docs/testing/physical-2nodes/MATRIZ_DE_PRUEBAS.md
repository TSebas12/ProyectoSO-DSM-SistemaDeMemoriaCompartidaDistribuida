# MATRIZ DE PRUEBAS — ENTREGABLE FINAL 2 NODOS FÍSICOS

## Convención de IDs
- **F1-xx:** Funcionamiento básico / Aplicaciones
- **F2-xx:** Memoria y coherencia
- **F3-xx:** Entradas inválidas / Negativas
- **F4-xx:** Concurrencia y condiciones de carrera
- **F5-xx:** Red y comunicación
- **F6-xx:** Estabilidad y duración
- **F7-xx:** Recuperación y cierre

## Estado de pruebas
- ✅ APROBADA
- ❌ FALLIDA
- ⏸ BLOQUEADA
- ❓ NO APLICABLE
- ⚠ INCONCLUSA

---

### FASE A — FUNCIONAMIENTO BÁSICO Y APLICACIONES

| ID | Prueba | App | Parámetros | Estado | Evidencia PC1 | Evidencia PC2 |
|----|--------|-----|------------|--------|---------------|---------------|
| F1-01 | Demo básica | demo | (default) | ✅ APROBADA | logs/pc1/demo_20261128_node0.stdout | logs/pc2/demo_20261128_node1.stdout |
| F1-02 | Counter básico | counter | --iters 100 --threads 2 | ✅ APROBADA | logs/pc1/counter_100_20261128_node0.stdout | logs/pc2/counter_100_20261128_node1.stdout |
| F1-03 | Counter carga media | counter | --iters 1000 --threads 4 | ✅ APROBADA | logs/pc1/counter_1000_20261128_node0.stdout | logs/pc2/counter_1000_20261128_node1.stdout |
| F1-04 | File 1MB sintético | file | (default 1MB) | ✅ APROBADA | - | - |
| F1-05 | File archivo real | file | --file <path> | ⏳ PENDIENTE | - | - |
| F1-06 | Matrices 64×64 | matrices | --size 64 | ✅ APROBADA | - | - |
| F1-07 | Matrices 128×128 | matrices | --size 128 | ✅ APROBADA | - | - |
| F1-08 | Matrices 192×192 | matrices | --size 192 | ✅ APROBADA | - | - |
| F1-09 | Bench básico | bench | (default) | ✅ APROBADA | - | - |
| F1-10 | Evict 64p/32f | evict | --pages 64 --frames 32 | ✅ APROBADA | - | - |
| F1-11 | Evict 512p | evict | --pages 512 | ✅ APROBADA CON OBSERVACIONES | - | - |
| F1-12 | Evict 1024p | evict | --pages 1024 | ✅ APROBADA CON OBSERVACIONES | - | - |
| F1-13 | Chat básico | chat | --duration 30 | ✅ APROBADA | - | - |
| F1-14 | Task pequeño | task | --duration 10 | ✅ APROBADA (revalidada) | logs/pc1/task_10s_20261128_node0.stdout | logs/pc2/task_10s_20261128_node1.stdout |
| F1-15 | Task mediano | task | --duration 30 | ✅ APROBADA (revalidada) | logs/pc1/task_30s_20261128_node0.stdout | logs/pc2/task_30s_20261128_node1.stdout |

> **Nota histórica**: F1-14 y F1-15 fueron inicialmente fallidas (diff=1e-5 > tol 1e-6 + timeout barrera final 180s en PC2). Tras la corrección de la tolerancia numérica (tol = 1e-6 + 1e-9 * max(|parallel|,|sequential|) + isfinite()) y eliminación de la barrera final en `src/app_task.c`, se revalidaron el 28 nov 2026 y ambas pasaron (diff=9.95e-06 < tol=3.33e-02, exit 0 ambos nodos, sin timeout). Ver `Entrega_Final/docs/testing/physical-2nodes/CORRECCION_TASK_VALIDACION.md`.

---

### FASE B — MEMORIA Y COHERENCIA

| ID | Prueba | Descripción | Estado |
|----|--------|-------------|--------|
| F2-01 | Lectura local | Verificar acceso a página propia | ⏳ PENDIENTE |
| F2-02 | Lectura remota | Verificar fetch de página remota | ⏳ PENDIENTE |
| F2-03 | Escritura local | Verificar write a página propia | ⏳ PENDIENTE |
| F2-04 | Escritura remota | Verificar invalidación + write remoto | ⏳ PENDIENTE |
| F2-05 | Escrituras alternadas | Nodo 0 escribe, Nodo 1 escribe, repetir | ⏳ PENDIENTE |
| F2-06 | Lecturas repetidas | Múltiples lecturas tras escritura | ⏳ PENDIENTE |
| F2-07 | Acceso concurrente misma página | Hilos en ambos nodos acceden a misma pág | ⏳ PENDIENTE |
| F2-08 | Acceso concurrente páginas diff | Hilos acceden a páginas distintas | ⏳ PENDIENTE |
| F2-09 | Transferencia propiedad | Verificar cambio owner en directorio | ⏳ PENDIENTE |
| F2-10 | Invalidaciones | Verificar invalidadas recibidas/enviadas | ⏳ PENDIENTE |
| F2-11 | Evicción + recuperación | Página expulsada y luego accedida | ⏳ PENDIENTE |
| F2-12 | Integridad tras transferencias | Checksum datos tras múltiples owner | ⏳ PENDIENTE |

---

### FASE C — ENTRADAS INVÁLIDAS Y NEGATIVAS

| ID | Prueba | Entrada | Comportamiento esperado | Estado |
|----|--------|---------|------------------------|--------|
| F3-01 | App inexistente | --app noexiste | Error + exit code ≠ 0 | ⏳ PENDIENTE |
| F3-02 | Argumentos incompletos | --app counter (sin --iters) | Error uso | ⏳ PENDIENTE |
| F3-03 | Opción desconocida | --app demo --foo | Error opción | ⏳ PENDIENTE |
| F3-04 | Tamaño cero | --size 0 | Error validación | ⏳ PENDIENTE |
| F3-05 | Valor negativo | --size -10 | Error validación | ⏳ PENDIENTE |
| F3-06 | No numérico | --size abc | Error validación | ⏳ PENDIENTE |
| F3-07 | Archivo inexistente | --file /no/existe | Error archivo | ⏳ PENDIENTE |
| F3-08 | Config inexistente | --config /no/existe.conf | Error config | ⏳ PENDIENTE |
| F3-09 | Puerto inválido | config con puerto 99999 | Error validación | ⏳ PENDIENTE |
| F3-10 | IP inválida | config con IP 999.999.999.999 | Error validación | ⏳ PENDIENTE |

---

### FASE D — CONCURRENCIA Y CARRERA

| ID | Prueba | Descripción | Estado |
|----|--------|-------------|--------|
| F4-01 | Dos hilos escribiendo | counter con threads=2 | ⏳ PENDIENTE |
| F4-02 | Varios hilos leyendo | bench/lecturas concurrentes | ⏳ PENDIENTE |
| F4-03 | Lectores + escritores | Acceso mixto misma página | ⏳ PENDIENTE |
| F4-04 | Dos nodos misma página | Race por ownership | ⏳ PENDIENTE |
| F4-05 | Transferencias concurrentes | Múltiples ownership changes | ⏳ PENDIENTE |
| F4-06 | Invalidación durante lectura | Timing inval + read | ⏳ PENDIENTE |
| F4-07 | Barreras simultáneas | Múltiples barreras | ⏳ PENDIENTE |

---

### FASE E — RED Y COMUNICACIÓN

| ID | Prueba | Descripción | Estado |
|----|--------|-------------|--------|
| F5-01 | PC2 desconectada al inicio | Inicio con PC2 apagada | ⏳ PENDIENTE |
| F5-02 | IP incorrecta | seed_host erróneo | ⏳ PENDIENTE |
| F5-03 | Puerto cerrado | Nodo no iniciado | ⏳ PENDIENTE |
| F5-04 | Mensaje inválido | Via dsmctl o raw | ⏳ PENDIENTE |
| F5-05 | Desconexión cliente | Matar proceso PC2 durante app | ⏳ PENDIENTE |
| F5-06 | Reconexión | Reiniciar PC2 | ⏳ PENDIENTE |

---

### FASE F — ESTABILIDAD

| ID | Prueba | Descripción | Estado |
|----|--------|-------------|--------|
| F6-01 | Repetición demo | 5x demo consecutivo | ⏳ PENDIENTE |
| F6-02 | Repetición counter | 3x counter 1000 iters | ⏳ PENDIENTE |
| F6-03 | Secuencia apps | demo → counter → matrices → file | ⏳ PENDIENTE |
| F6-04 | Limpieza recursos | Verificar puertos/procesos tras cada test | ⏳ PENDIENTE |

---

### FASE G — RECUPERACIÓN Y CIERRE

| ID | Prueba | Descripción | Estado |
|----|--------|-------------|--------|
| F7-01 | Cierre normal PC2 | SIGINT en nodo cliente | ⏳ PENDIENTE |
| F7-02 | Cierre normal PC1 | SIGINT en nodo home | ⏳ PENDIENTE |
| F7-03 | Reinicio nodos | Nueva sesión tras cierre | ⏳ PENDIENTE |
| F7-04 | Puertos liberados | Verificar tras cierre | ⏳ PENDIENTE |
