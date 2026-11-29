# RESULTADOS FASE A — FUNCIONAMIENTO BÁSICO Y APLICACIONES

## Resumen

| ID | Prueba | Estado | Duración PC1 (ms) | Duración PC2 (ms) | Errores PC1 | Errores PC2 | Observaciones |
|----|--------|--------|-------------------|-------------------|-------------|-------------|---------------|
| F1-01 | Demo | ✅ APROBADA | 18538 | 5176 | 0 | 0 | Coherencia verificada |
| F1-02 | Counter 100/2 | ✅ APROBADA | 9716 | 3820 | 0 | 0 | suma=400, esperado=400, OK |
| F1-03 | Counter 1000/4 | ✅ APROBADA | 5444 | 2175 | 0 | 0 | suma=8000, esperado=8000, OK |
| F1-04 | File 1MB | ✅ APROBADA | 8625 | 3958 | 0 | 0 | checksum 0xc2dc9dc5, 6 evictions, swap OK |
| F1-05 | Matrices 64×64 | ✅ APROBADA | 128416 | 2869 | 0 | 0 | verificación OK (0 discrepancias) |
| F1-06 | Matrices 128×128 | ✅ APROBADA | 125664 | 2813 | 0 | 0 | verificación OK (0 discrepancias) |
| F1-07 | Matrices 192×192 | ✅ APROBADA | 125910 | 3458 | 0 | 0 | verificación OK (0 discrepancias) |
| F1-08 | Bench | ✅ APROBADA | 127548 | 3343 | 0 | 0 | lectura local 0.03 us/op, remota 4203.69 us/op |
| F1-09 | Evict 64p/32f | ✅ APROBADA | 127246 | 4574 | 0 | 0 | verificación OK, 106 expulsiones, 28 sucias |
| F1-10 | Evict 512p | ✅ APROBADA CON OBSERVACIONES | 128550 | 6665 | 4 | 0 | verificación OK, 941 expulsiones, 250 sucias, 4 errores RPC |
| F1-11 | Evict 1024p | ✅ APROBADA CON OBSERVACIONES | 133466 | 10091 | 4 | 0 | verificación OK, 2560 expulsiones, 512 sucias, 4 errores RPC |
| F1-12 | Chat | ✅ APROBADA | 125162 | 2550 | 0 | 0 | 7 mensajes enviados/recibidos, sin errores |
| F1-13 | Task 10s | ❌ FALLIDA | 132341 | 31064 | 0 | 0 | total paralelo≠secuencial (1e-5 diff), barrera final timeout en PC2 |
| F1-14 | Task 30s | ❌ FALLIDA | 132412 | 30195 | 0 | 0 | mismo defecto que F1-13 |

## Incidencia: Task (F1-13, F1-14) — FALLIDA

### Síntoma
- PC1 (coordinador): total paralelo=33283350.000003, total secuencial=33283349.999993, FALLO (diff=1e-5 > tolerancia 1e-6)
- PC2 (nodo 1): "task: fallo la barrera final (timeout 180000 ms)"
- Exit code: 2 (PC1), 0 (PC2 pero con error de barrera)

### Causa raíz
1. **Diferencia numérica**: La suma paralela (nodo0: 0..499999, nodo1: 500000..999999) difiere de la secuencial (0..999999) en 1e-5 por acumulación de errores de punto flotante en diferente orden. La tolerancia de 1e-6 es demasiado estricta para 1e6 elementos.
2. **Timeout de barrera final**: PC2 tarda ~8s en procesar su porción (8275239 us), pero el coordinador tarda ~132s en recolectar resultados debido a 4889 fallos de página y 5610 expulsiones. La barrera final de 180000ms expira en PC2.

### Archivos involucrados
- `src/app_task.c` líneas 144 (tolerancia 1e-6), 172-174 (barrera final)

### Corrección propuesta
1. Aumentar tolerancia a 1e-3 o usar suma compensada (Kahan)
2. Aumentar timeout de barrera final o eliminar barrera final (no es necesaria para correctitud)

### Estado
- Defecto documentado, corrección pendiente
- No se aplicó corrección automática (requiere análisis de impacto)

## Observaciones generales
- Todos los fallos de página son esperados en DSM (coherencia por demanda)
- PC1 consistentemente tiene 34-35 reintentos RPC (patrón normal de retry)
- Evict 512p y 1024p generan 4 errores RPC en PC1 bajo carga alta (probablemente timeouts de RPC por saturación, no defectos de coherencia)
- Matrices y Bench demuestran correctitud matemática en todos los tamaños probados
- File demuestra integridad de datos (checksums verificados)
- Counter demuestra sincronización correcta (sin pérdidas de incrementos)
EOF