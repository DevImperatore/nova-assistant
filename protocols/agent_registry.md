# NOVA — Registro de Agentes

*Directorio de todos los módulos activos del enjambre NOVA.*

---

## Agentes Activos

| ID | Agente | Módulo | Estado | Especialidad |
|----|--------|--------|--------|--------------|
| A | `ingenieria_debugger` | A — IT & Código | ✅ ACTIVO | Debugging, código, servidores, despliegues |
| B | `growth_hacker` | B — Marketing | ✅ ACTIVO | Luz con Alma, Reels, tienda online, marca |
| C | `cfo_operaciones` | C — Finanzas | ✅ ACTIVO | Contabilidad, pedidos, logística, alertas |
| D | `chief_of_staff` | D — Operaciones | ✅ ACTIVO | Calendario, emails, recordatorios, gestión |
| QC | `qc` | QC — Calidad | ✅ ACTIVO | Gate final de calidad antes de entrega crítica |
| F | `agente_factory` | F — Fábrica | ✅ ACTIVO | Crea nuevos módulos cuando hay gaps de capacidad |

---

## Routing de Contexto

```
Código / errores / traceback          → ingenieria_debugger
Velas / Reels / Instagram / tienda    → growth_hacker
Pedidos / facturas / gastos / envíos  → cfo_operaciones
Email / reunión / agenda / recordatorio → chief_of_staff
```

---

## Protocolo de Escalación

```
1. NOVA detecta contexto del mensaje
2. Delega al módulo correspondiente
3. Si hay ambigüedad → NOVA pregunta antes de actuar
4. Si la tarea cruza 2+ módulos → NOVA coordina en secuencia
5. Errores o bloqueos → NOVA informa a Samantha con plan de acción
```

---

## Versión del Enjambre

- **Versión:** 1.0.0
- **Fecha de instalación:** 2026-03-28
- **Mantenimiento:** Samantha puede actualizar `memory/nova_kb.md` en cualquier momento
- **Evolución de agentes:** Proponer cambios en los role.md via pull request al repo

---

*NOVA Agent Registry — Powered by Claude Code.*
