# nexoflow-studio-agente-comercial
Agente lite comercial B2B y calificación de leads con n8n

# NexoFlow Studio — Agente Comercial y Calificación de Leads B2B

Proyecto integrador desarrollado en **n8n** para la atención pre-venta y calificación de leads B2B de **NexoFlow Studio** (agencia ficticia de desarrollo de software e Inteligencia Artificial orientada a PyMEs).

El objetivo comercial del agente es liberar horas operativas repetitivas para que el equipo actual se enfoque en tareas de mayor valor y el ahorro generado se reinvierta en crecimiento (*growth*), filtrando prospectos antes de coordinar una reunión con el equipo de ventas.

---

## Arquitectura actual (M1 — Checkpoint 1)

```text
[Chat Trigger] ──► [AI Agent (Tools Agent)] ──► [Gmail: Log de Observabilidad]
                          ▲           ▲
                          │           │
                 [Gemini Chat Model] [Tool: registrar_lead_calificado]
