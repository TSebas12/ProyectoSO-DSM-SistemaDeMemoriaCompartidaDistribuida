# INVENTARIO DE EQUIPOS — CAMPAÑA ENTREGABLE FINAL 2 NODOS

## PC1 — HOME (Nodo 0)
- **Hostname:** sabLinux
- **Usuario:** sebastianaguero
- **IP LAN:** 192.168.18.218
- **Interfaz:** enp3s0
- **Sistema:** KDE neon / Ubuntu
- **Repositorio:** /home/sebastianaguero/Documents/GitHub/ProyectoSO-DSM-SistemaDeMemoriaCompartidaDistribuida/
- **Directorio autorizado:** Entrega_Final/codigo/
- **Rol:** Nodo HOME (ID 0)
- **Puertos:** 27300 (listen), 27301 (control), 27302 (heartbeat), 27303 (web)

## PC2 — CLIENTE (Nodo 1)
- **Hostname:** apache-servidor
- **Usuario:** sebasaguero
- **IP LAN:** 192.168.18.232
- **Sistema:** Debian 12 (VirtualBox en segunda PC física)
- **Repositorio:** /home/sebasaguero/ProyectoSO-DSM-SistemaDeMemoriaCompartidaDistribuida/
- **Directorio autorizado:** Entrega_Final/codigo/
- **Rol:** Nodo cliente (ID 1)
- **Puertos:** 27304 (listen), 27305 (control), 27306 (heartbeat), 27307 (web)
- **Acceso SSH desde PC1:** dsm-pc2

## Versiones de código
- **Commit:** 07ce348cbd1aecb8afb57dd1b9b6b8847f0c3851 (HEAD, main)
- **Fecha commit:** Fri Nov 27 21:02:48 2026
- **Ambas PCs:** Mismo commit verificado

## Configuración de red
- **Comunicación:** LAN real 192.168.18.0/24
- **Latencia aproximada:** ~3 ms (ping)
- **nodes_2.conf:**
  ```
  0 192.168.18.218 27300
  1 192.168.18.232 27304
  ```
- **node1.conf seed_host:** 192.168.18.218

## Binarios compilados
- **PC1:** dsm_node (571360 bytes), dsmctl (63448 bytes) — 2026-11-28 12:50
- **PC2:** dsm_node, dsmctl — compilados 2026-11-28 (verificación exitosa)

## Directorio de evidencias
Entrega_Final/docs/testing/physical-2nodes/
- logs/pc1/
- logs/pc2/
