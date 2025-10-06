# Mejores Prácticas (UI) - AI Employees en Bird.com

Esta guía resume prácticas recomendadas para configurar, operar y mejorar AI Agents en Bird.com exclusivamente desde la interfaz web. Basado en las capturas de `captures-bird-ui/` y en la página oficial de Bird. Referencia: [AI Agents – Bird Documentation](https://docs.bird.com/applications/ai-features/ai-agents).

## Principios de diseño conversacional (UI)

- **Claridad del propósito**: En `Settings > AI > AI Agents > Personality`, define propósito y tareas con frases simples y orientadas a resultados del usuario.
- **Progresión hacia la resolución**: En “Custom Instructions”, usa pasos cortos (1–3) y una pregunta de seguimiento.
- **Memoria contextual breve**: Resume contexto inmediato sin repetir texto largo.
- **Escalación oportuna**: Configura reglas de handover en Acciones con criterios claros.
- **Tono consistente**: Selecciona un tono y replica en saludos, aclaraciones y cierres.

Apóyate en:
- `captures-bird-ui/profile 2025-09-23 at 10.44.54 PM.png`
- `captures-bird-ui/personality 2025-09-23 at 10.45.04 PM.png`

## Flujo de configuración recomendado (UI)

1) Crear agente: `Settings > AI > AI Agents > Create New` (Draft).
2) Perfil: Avatar profesional y descripción breve.
3) Personality: Propósito, tareas, audiencia, tono, instrucciones y plantillas.
4) Knowledge Base: Estructura simple por tema; archivos `.md` con H1/H2 claros.
5) Acciones: Main Task, Handover, Send Message y Resolve Conversation.
6) Canales: Conectar WhatsApp; probar sandbox.
7) Pruebas: Escenarios típicos y de borde.
8) Monitoreo: Revisar métricas en Analytics.

Ver:
- `captures-bird-ui/Home Configuration.png`
- `captures-bird-ui/action 2025-09-23 at 10.45.29 PM.png` — `...10.48.18 PM.png`

## Knowledge Base (UI)

- Un tema por archivo; documentos concisos.
- H1 para tema; H2 para preguntas/pasos.
- “Pregunta” y “Respuesta” en 1–3 líneas para FAQs.
- Palabras clave al final para recuperabilidad.
- Revisión cada 60–90 días.

Carga/organiza en `Settings > AI > Knowledge Base` (ver `captures-bird-ui/Screenshot 2025-09-23 at 10.46.08 PM.png`).

## Acciones (UI) – Buenas prácticas

- Main Task: Objetivo principal, disparadores y confirmación.
- Handover: Disparadores (humano, sensibilidad, complejidad) y contexto breve.
- Send Message: Plantillas cortas y revisadas; evitar sobre-mensajería.
- Resolve Conversation: Confirmar cierre; ofrecer ayuda adicional.

Revisar `captures-bird-ui/action *.png`.

## Tono y estilo (UI)

- Define formalidad y uso de emojis consistente con marca.
- Respuestas de 2–6 líneas; usa listas cuando ayude.
- Con frustración/urgencia: empatía, brevedad y siguiente paso claro.

Configura en `Personality > Tone` y “Custom Instructions”.

## Pruebas (UI) – Escenarios mínimos

- Saludo: primer contacto, retorno y derivado.
- Resolución: FAQ, soporte y recomendación.
- Límites: fuera de alcance, sensible, descuentos no autorizados.
- Escalación: petición de humano y casos complejos.

Ejecuta pruebas en el entorno de test y en el canal conectado (WhatsApp sandbox). Guarda evidencias.

## Métricas clave (UI)

- Tiempo de respuesta promedio < 3 s.
- Resolución sin escalación > 80%.
- Satisfacción > 4.5/5.
- Longitud promedio < 8 mensajes.
- Tasa de escalación < 20%.

Ajusta contenido y personalidad según Analytics.

## Seguridad y cumplimiento (UI)

- Evita datos sensibles en plantillas y respuestas.
- Define en “Custom Instructions” lo prohibido (pagos directos, PII, diagnósticos, etc.).
- En Handover, establece protocolos para temas sensibles.

## Mantenimiento continuo (UI)

- Revisión mensual de Personality y plantillas.
- Actualización trimestral de KB crítica.
- Revisión semanal de métricas y registro de mejoras.

---

Esta guía forma parte de la configuración manual para AI Agents en Bird.com y está alineada a las capturas provistas.

