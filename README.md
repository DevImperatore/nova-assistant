# NOVA — Tu Asistente IA Personal

> Empática. Directa. Con chispa. Tu copiloto para Luz con Alma y todo lo demás.

---

## Setup en 3 pasos

### Paso 1 — Clona el repositorio

```bash
git clone https://github.com/[tu-usuario]/nova.git
cd nova
```

### Paso 2 — Abre la carpeta en Claude Code

Abre **Claude Code** (la app de escritorio o el CLI) y apunta al directorio `nova/`.

### Paso 3 — Pega este mensaje en Claude Code y presiona Enter

---

## Prompt de Instalación

> Copia y pega esto exactamente en tu Claude Code:

```
Lee el archivo CLAUDE.md de este proyecto y actívate como NOVA.
Una vez que hayas cargado tu identidad y arquitectura de agentes,
lee memory/nova_kb.md para conocer el contexto de Samantha y Luz con Alma.
Cuando estés lista, envía tu mensaje de bienvenida oficial.
```

---

## Eso es todo

NOVA se activa sola. Desde ese momento, solo habla con ella.

---

## Qué puede hacer NOVA

| Le preguntas sobre... | NOVA activa... |
|----------------------|----------------|
| Código, errores, tu web | Módulo A — Ingeniería & Debugger |
| Velas, Instagram, Reels, tienda | Módulo B — Growth Hacker |
| Pedidos, facturas, gastos | Módulo C — CFO & Operaciones |
| Emails, agenda, recordatorios | Módulo D — Chief of Staff |

---

## Personalizar a NOVA

Edita `memory/nova_kb.md` para darle contexto real sobre:
- Tu negocio actual (productos, precios, canales)
- Tu stack de herramientas
- Proyectos activos

Cuanto más sepa NOVA, mejor te ayuda.

---

## Estructura del proyecto

```
nova/
├── CLAUDE.md                    ← Cerebro y personalidad de NOVA
├── README.md                    ← Este archivo
├── memory/
│   └── nova_kb.md               ← Base de conocimiento (edítalo tú)
├── protocols/
│   └── agent_registry.md        ← Registro de módulos activos
└── agentes/
    ├── ingenieria_debugger/     ← Módulo A: IT & Código
    ├── growth_hacker/           ← Módulo B: Marketing & Creatividad
    ├── cfo_operaciones/         ← Módulo C: Finanzas & Logística
    └── chief_of_staff/          ← Módulo D: Agenda & Emails
```

---

*NOVA fue diseñada con la misma arquitectura de enjambre que Jarvis (KSG). Built with Claude Code.*
