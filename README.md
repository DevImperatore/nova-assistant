# NOVA — Asistente IA Personal

> Empática. Directa. Con chispa. Tu copiloto para Luz con Alma y todo lo demás.

[![Claude Code](https://img.shields.io/badge/Powered_by-Claude_Code-orange?style=flat)](https://claude.ai/code)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

NOVA es un asistente IA personal con arquitectura de enjambre (swarm). Cuatro agentes especializados se activan según el contexto, coordinados desde un CLAUDE.md central.

---

## Arquitectura

```
nova/
├── CLAUDE.md                    ← Personalidad, identidad y routing de NOVA
├── memory/
│   └── nova_kb.md               ← Base de conocimiento (negocio, contexto, herramientas)
├── protocols/
│   └── agent_registry.md        ← Registro de módulos activos
└── agentes/
    ├── ingenieria_debugger/     ← Módulo A: IT, código, errores
    ├── growth_hacker/           ← Módulo B: Marketing, redes, contenido
    ├── cfo_operaciones/         ← Módulo C: Finanzas, pedidos, facturas
    └── chief_of_staff/          ← Módulo D: Agenda, emails, recordatorios
```

| Le preguntas sobre... | NOVA activa... |
|----------------------|----------------|
| Código, errores, web, técnico | Módulo A — Ingeniería & Debugger |
| Instagram, Reels, ventas, marketing | Módulo B — Growth Hacker |
| Pedidos, facturas, gastos, inventario | Módulo C — CFO & Operaciones |
| Emails, agenda, recordatorios, seguimiento | Módulo D — Chief of Staff |

---

## Setup en 3 pasos

### 1. Clonar el repositorio

```bash
git clone https://github.com/DevImperatore/nova-assistant.git
cd nova-assistant
```

### 2. Abrir en Claude Code

Abre **Claude Code** (app de escritorio o CLI) apuntando al directorio `nova-assistant/`.

### 3. Activar NOVA

Pega este prompt en Claude Code:

```
Lee el archivo CLAUDE.md de este proyecto y actívate como NOVA.
Una vez que hayas cargado tu identidad y arquitectura de agentes,
lee memory/nova_kb.md para conocer el contexto del negocio.
Cuando estés lista, envía tu mensaje de bienvenida oficial.
```

---

## Personalizar

Edita `memory/nova_kb.md` para darle contexto real:
- Tu negocio (productos, precios, canales de venta)
- Stack de herramientas que usás
- Proyectos activos

Cuanto más contexto tenga NOVA, más precisa es su ayuda.

---

*Built with Claude Code · Swarm agent architecture*
