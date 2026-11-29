# 14. Aplicaciones de prueba

Todas las aplicaciones usan el espacio DSM mediante `dsm_malloc` y se sincronizan con la barrera centralizada. Se ejecutan con `--app <nombre>`.

## 14.1 Matrices (`matrices`)

Multiplicación de matrices por bloques sobre el espacio compartido. Cada nodo calcula un bloque de la matriz resultado `C = A × B`. Al finalizar, todos los nodos verifican que `C` coincida con la referencia calculada localmente. Imprime `verificacion: OK` y el número de discrepancias. Parámetro `--size N` (tamaño de la matriz).

## 14.2 Archivo (`file`)

Distribuye un archivo (por defecto uno generado de 1 MB) entre los nodos, calcula un checksum por bloque y lo compara contra el checksum completo esperado (`0xc2dc9dc5`). Imprime `checksum completo = 0x..., OK`. Parámetro `--file RUTA` para usar un archivo real. Si el archivo no existe, reporta `abortado (archivo no disponible)` y código de salida distinto de 0.

## 14.3 Counter (`counter`)

Incrementos concurrentes: cada nodo/hilo incrementa un contador compartido. Al finalizar, el nodo 0 suma todos los contadores y compara contra el esperado (`nodos × hilos × iters`). Imprime `suma = X, esperado = Y, OK`. Parámetros `--iters N` y `--threads N`.

## 14.4 Bench (`bench`)

Mide latencia de acceso local y remoto, y de escritura, sobre páginas compartidas. Imprime latencias en us/op por nodo. Parámetro `--iters N` (número de operaciones).

## 14.5 Evict (`evict`)

Fuerza expulsiones/swap escribiendo más páginas que marcos disponibles. Imprime `verificacion OK` y el número de expulsiones. Parámetros `--pages N --frames M`.

## 14.6 Chat (`chat`)

Aplicación de texto libre interactivo: los mensajes escritos en un nodo se propagan a los demás por el espacio compartido. Comandos: `/nick`, `/help`, `/quit`. Parámetros `--nick`, `--duration`, `--text`, `--serve`.

## 14.7 Task (`task`) — Extra 1

Ejecución distribuida de una tarea: el coordinador (nodo 0) prepara un arreglo compartido de N valores; cada nodo procesa su porción en paralelo (suma de cuadrados) y publica su resultado parcial en DSM; el coordinador recolecta, verifica contra una referencia secuencial y reporta speedup y balance de carga. Parámetro `--size N` (cantidad de elementos; por defecto 1 000 000).

### 14.7.1 Tolerancia numérica

La verificación del resultado paralelo contra la referencia secuencial utiliza una tolerancia combinada absoluta y relativa:

```c
double diff = fabs(parallel - sequential);
double tol = 1e-6 + 1e-9 * fmax(fabs(parallel), fabs(sequential));
if (diff > tol || !isfinite(parallel) || !isfinite(sequential)) {
    ok = 0;
}
```

- **Tolerancia absoluta base**: `1e-6` (ruido mínimo).
- **Tolerancia relativa**: `1e-9` (1 parte en mil millones) sobre el mayor de los dos resultados.
- Para sumas de ~33 millones, la tolerancia efectiva es ~`0.033`, cubriendo holgadamente el error de redondeo IEEE 754 esperado (~`1e-5`) por acumulación en diferente orden (secuencial vs paralelo).
- La validación `isfinite()` previene aceptación accidental de NaN o infinitos.

### 14.7.2 Sincronización

Se utilizan tres barreras centralizadas:

1. **Barrera de preparación** (línea 87): sincroniza la inicialización del array compartido.
2. **Barrera de cómputo** (línea 123): sincroniza la publicación de resultados parciales en DSM.
3. **Barrera final**: **eliminada** tras análisis. La barrera 2 ya garantiza que todos los parciales están publicados; la verificación secuencial solo lee memoria compartida (solo lectura). La barrera final causaba deadlock bajo presión de memoria (PC2 esperaba 180s mientras PC1 saturaba el thread pool con page faults durante la verificación secuencial). Otras apps (Counter, Matrices, File, Evict, Bench, Chat) no tienen barrera final tras verificación.

### 14.7.3 Resultados validados

- **Task 10s** (2 nodos físicos): `diff=9.95e-06 < tol=3.33e-02` → OK. Exit code 0 en ambos nodos. Sin timeout de barrera.
- **Task 30s** (2 nodos físicos): mismo resultado, exit code 0 en ambos nodos.
- **Regresión completa**: Demo, Counter, Matrices, File, Bench, Evict, Chat → todas APROBADAS.

### 14.7.4 Limitación de rendimiento conocida

El conjunto de trabajo de Task con 1M elementos (~8 MB) supera la memoria DSM configurada de 1 MB por nodo (256 marcos × 4 KB). Esto provoca thrashing (page faults masivos y evicciones) que degrada el rendimiento (speedup ~0.01x, balance ~360-470x). La corrección permite que la aplicación **complete correctamente y valide su resultado**, pero el rendimiento bajo presión de memoria sigue siendo una **limitación conocida del diseño** (memoria DSM configurada insuficiente para el working set de la aplicación).

## 14.8 Stress (`stress`)

Combina `matrices 192` y `counter 100×2` para probar el sistema bajo carga combinada.

## 14.9 Resultados esperados

| App | Salida esperada | Código de salida |
|---|---|---|
| matrices | `verificacion: OK (0 discrepancias)` | 0 |
| file | `checksum completo = 0xc2dc9dc5, OK` | 0 |
| counter | `suma = esperado, OK` | 0 |
| bench | latencias impresas, sin crash | 0 |
| evict | `verificacion OK`, expulsiones > 0 | 0 |
| chat | mensajes cruzan entre nodos | 0 |
| task | `speedup=X.XX, balance=Y.YY, OK` | 0 |
| file (archivo inexistente) | `abortado (archivo no disponible)` | ≠ 0 |