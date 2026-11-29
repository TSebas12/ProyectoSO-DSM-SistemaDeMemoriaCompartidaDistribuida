# RESULTADOS FASE E — RED Y COMUNICACIÓN

## Resumen

| ID | Prueba | Descripción | Resultado | Estado |
|----|--------|-------------|-----------|--------|
| F5-01 | PC2 desconectada al inicio | No ejecutada (riesgo de inaccesibilidad) | - | ⏸ BLOQUEADA POR AUTORIZACIÓN |
| F5-02 | IP incorrecta | Config temporal con IP errónea | No ejecutada (requiere config temporal en ambos nodos) | ⏸ NO EJECUTADA |
| F5-03 | Nodo no disponible | Demo en PC1 con PC2 apagada | Sistema se bloquea en barrera esperando a PC2 (sin timeout efectivo en preparación) | ⚠ APROBADA CON OBSERVACIONES |
| F5-04 | Mensaje inválido | No aplica (no hay CLI de mensajes raw) | - | ❓ NO APLICABLE |
| F5-05 | Desconexión durante app | No ejecutada (riesgo de dejar PC2 inconsistente) | - | ⏸ BLOQUEADA POR AUTORIZACIÓN |
| F5-06 | Reconexión | No ejecutada (depende de F5-05) | - | ⏸ BLOQUEADA POR DEPENDENCIA |

## Observaciones

### F5-03: Nodo no disponible
- PC1 inicia demo, escribe "hola desde el nodo 0", y se bloquea en la barrera de preparación esperando a PC2
- No hay detección de nodo ausente ni timeout efectivo en la barrera de preparación
- El timeout de barrera es 180000ms (3 minutos), después del cual el proceso termina con error
- **Limitación documentada**: El sistema DSM no tiene tolerancia a fallos de nodo. Si un nodo no está disponible, el sistema se bloquea hasta el timeout de barrera.
- El sistema NO promete tolerancia a fallos, por lo que esto es una limitación conocida, no un defecto

### F5-02: IP incorrecta (observación de F3-10)
- --check-config no valida IPs de seed_host ni de nodes_2.conf
- La validación solo ocurre al intentar conectar
- Si la IP es incorrecta, el sistema intentará conectar y fallará por timeout

### Conclusión de red
- La comunicación TCP/RPC funciona correctamente sobre LAN real (192.168.18.218 ↔ 192.168.18.232)
- Latencia RPC promedio: ~10-200 ms dependiendo de la carga
- El sistema no tiene tolerancia a fallos de nodo (limitación documentada)
- No se realizaron pruebas de interrupción real de red por restricciones de seguridad (autorización requerida)
EOF