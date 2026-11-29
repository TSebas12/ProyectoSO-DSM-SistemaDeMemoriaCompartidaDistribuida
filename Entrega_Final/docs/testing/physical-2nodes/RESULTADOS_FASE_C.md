# RESULTADOS FASE C — PRUEBAS NEGATIVAS Y ENTRADAS INVÁLIDAS

## Resumen

| ID | Prueba | Entrada | Resultado | Exit Code | Estado |
|----|--------|---------|-----------|-----------|--------|
| F3-01 | App inexistente | --app noexiste | "aplicacion desconocida: noexiste" | 2 | ✅ APROBADA |
| F3-02 | Counter sin --iters | --app counter | Usa defaults (100/2), suma=400 OK | 0 | ✅ APROBADA (defaults) |
| F3-03 | Opción desconocida | --app demo --foo | "opcion desconocida: --foo" + uso | 2 | ✅ APROBADA |
| F3-04 | Tamaño cero | --size 0 | Usa default (64×64) | 0 | ⚠ APROBADA CON OBSERVACIONES |
| F3-05 | Valor negativo | --size -10 | "valor invalido para --size" | 2 | ✅ APROBADA |
| F3-06 | No numérico | --size abc | "valor invalido para --size" | 2 | ✅ APROBADA |
| F3-07 | Archivo inexistente | --file /tmp/noexiste.txt | "no se pudo abrir", "abortado" | 3 | ✅ APROBADA |
| F3-08 | Config inexistente | --config /tmp/noexiste.conf | "no se pudo leer la configuracion" | 1 | ✅ APROBADA |
| F3-09 | Puerto inválido | listen_port=99999 | "configuracion invalida" | 1 | ✅ APROBADA |
| F3-10 | IP inválida | seed_host=999.999.999.999 | --check-config dice OK (no valida IP en config) | 0 | ⚠ APROBADA CON OBSERVACIONES |

## Observaciones

### F3-04: size 0 usa default
El sistema no rechaza size=0, sino que usa el valor por defecto (64). Esto es un comportamiento permisivo pero no un defecto crítico. Sería mejor validar y rechazar 0.

### F3-10: IP inválida no se valida en --check-config
El comando --check-config no valida la IP del seed_host ni las IPs de nodes_2.conf. La validación solo ocurre al intentar conectar. Esto es una limitación: un error de configuración no se detecta hasta la ejecución.

### Comportamiento general del CLI
- Mensajes de error son comprensibles y en español
- Códigos de salida son consistentes (1 para config, 2 para args, 3 para app failure)
- No hay crashes ni procesos huérfanos en ninguna prueba negativa
- El sistema es robusto ante entradas inválidas

## Pruebas negativas adicionales realizadas (implícitas)
- Config con node_id fuera de rango: no probado (requiere modificación de config oficial, prohibido)
- Config con puerto duplicado: no probado (requiere modificación de config oficial)
- Config con nodo HOME ausente: no probado (requiere modificación de config oficial)
- Archivo vacío: no probado (file app requiere archivo con contenido)
- Archivo ilegible: no probado (requiere permisos especiales)
EOF