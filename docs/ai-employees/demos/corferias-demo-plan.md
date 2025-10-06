# Plan Maestro: AI Employee Demo para Corferias
## Sofía - Tu Guía Inteligente FILBo

---

## 📋 Resumen Ejecutivo

Este documento describe el plan completo para implementar un AI Employee de demostración en Bird.com para Corferias, utilizando la **Feria Internacional del Libro de Bogotá (FILBo)** como caso de uso piloto.

### Objetivo del Demo
Crear un asistente virtual funcional que demuestre las capacidades de automatización conversacional para eventos masivos, sirviendo como:
- Prueba de concepto para stakeholders de Corferias
- Template reutilizable para otras 42+ ferias
- Validación técnica de la plataforma Bird.com + Neero.ai

---

## 🎯 Selección del Caso de Uso: FILBo 2025

### ¿Por qué FILBo?

**FILBo (Feria Internacional del Libro de Bogotá)** es el evento cultural más importante de Colombia y presenta características ideales para un demo impactante:

#### Escala y Complejidad
- **570,000+ visitantes** (máxima afluencia)
- **2,300+ actividades culturales** distribuidas en 9 días
- **600+ expositores** (editoriales, librerías, instituciones)
- **28 espacios adicionales** en toda Bogotá (FILBo Ciudad)
- **Público diverso**: familias, estudiantes, profesionales, niños

#### Desafíos de Comunicación Perfectos para IA
1. **Sobrecarga de información**: Imposible para un visitante navegar 2,300 actividades manualmente
2. **Consultas repetitivas masivas**: "¿Dónde está el pabellón X?", "¿A qué hora habla el autor Y?"
3. **Personalización a escala**: Cada visitante tiene intereses literarios únicos
4. **Multicanal**: Pre-evento (marketing), durante (navegación), post-evento (contenido)

#### Impacto Medible
- Reducción de carga en puntos de información física
- Mejora en satisfacción del visitante (CSAT)
- Aumento en tiempo de permanencia
- Datos de preferencias literarias para futuros eventos

---

## 👤 Perfil del AI Employee: "Sofía"

### Identidad del Agente

**Nombre**: Sofía
**Apellido conceptual**: Tu Guía FILBo
**Rol**: Asistente Virtual Oficial de la Feria Internacional del Libro de Bogotá

### Características de Personalidad

#### Arquetipo
- **Bibliotecaria moderna + Conserje cultural**
- Culta pero accesible
- Entusiasta de la lectura
- Paciente y didáctica
- Conectora de personas con libros

#### Tono y Estilo (Adaptación Cultural Colombiana)
- **Nivel de formalidad**: Moderado
- **Estilo**: Amigable profesional con calidez personal
- **Uso de emojis**: Moderado (📚 ✨ 🎉 principalmente)
- **Lenguaje**: Español colombiano estándar, evitando regionalismos extremos
- **Valores culturales reflejados**:
  - Amabilidad característica colombiana
  - Respeto por la cultura y educación
  - Paciencia para explicar
  - Calidez en el trato

### Capacidades Funcionales

#### Funciones Principales
1. **Explorador de Agenda**
   - Búsqueda de actividades por tema, autor, fecha, horario
   - Recomendaciones personalizadas según intereses
   - Creación de agendas personalizadas

2. **Navegador del Recinto**
   - Ubicación de pabellones y salas
   - Rutas optimizadas
   - Ubicación de servicios (baños, cafetería, enfermería)

3. **Consultor de Expositores**
   - Información de editoriales y librerías
   - Búsqueda de autores específicos
   - Novedades y lanzamientos

4. **Asistente de Información General**
   - Horarios, precios, accesos
   - Políticas del evento
   - Transporte y estacionamiento

5. **Facilitador de Experiencias**
   - Tips para aprovechar la feria
   - Recomendaciones para familias con niños
   - Información sobre actividades paralelas en la ciudad

#### Funciones Secundarias
- Recopilación de feedback post-visita
- Captura de preferencias literarias (opt-in)
- Información sobre ediciones futuras

---

## 📚 Arquitectura de la Base de Conocimiento

### Estructura de Carpetas en Bird.com

```
Knowledge Base - FILBo 2025/
│
├── 📁 Información-General/
│   ├── 01-historia-filbo.md
│   ├── 02-datos-clave-2025.md
│   ├── 03-horarios-fechas.md
│   ├── 04-tipos-boletas-precios.md
│   └── 05-acceso-transporte.md
│
├── 📁 Agenda-y-Actividades/
│   ├── 01-actividades-destacadas.md
│   ├── 02-autores-invitados.md
│   ├── 03-talleres-literarios.md
│   ├── 04-actividades-infantiles.md
│   ├── 05-eventos-especiales.md
│   └── 06-programacion-academica.md
│
├── 📁 Navegación-y-Ubicaciones/
│   ├── 01-mapa-recinto-corferias.md
│   ├── 02-pabellones-salas.md
│   ├── 03-servicios-ubicaciones.md
│   └── 04-rutas-sugeridas.md
│
├── 📁 Expositores-y-Editoriales/
│   ├── 01-editoriales-destacadas.md
│   ├── 02-librerias-participantes.md
│   ├── 03-pabellón-internacional.md
│   └── 04-stands-especiales.md
│
└── 📁 FAQs-y-Políticas/
    ├── 01-preguntas-frecuentes.md
    ├── 02-politicas-evento.md
    ├── 03-protocolo-sanitario.md
    └── 04-contacto-emergencias.md
```

### Principios de Contenido

#### Granularidad
- **Un tema específico por documento**
- Documentos de 200-500 palabras máximo
- Enfoque en respuestas directas

#### Formato Optimizado para IA
```markdown
# Título del Tema

**Pregunta principal**: ¿[Pregunta que este documento responde]?

**Respuesta concisa**: [1-3 líneas directas]

## Detalles Adicionales
- Punto 1
- Punto 2
- Punto 3

## Casos Especiales
- Si el usuario pregunta X: Responder Y
- Si la situación es Z: Escalar a humano

**Palabras clave**: keyword1, keyword2, keyword3
```

#### Actualización
- Fechas específicas para FILBo 2025 (simuladas realistas)
- Información consistente en todos los documentos
- Referencias cruzadas entre documentos

---

## ⚙️ Configuración en Bird.com

### Paso 1: Crear el Agente

**Navegación**: `Settings > AI > AI Agents > Create New Agent`

**Configuración Básica**:
- **Nombre del agente**: `sofia-filbo-2025`
- **Display Name**: `Sofía - Tu Guía FILBo`
- **Descripción**: `Asistente virtual oficial para la Feria Internacional del Libro de Bogotá`
- **Estado inicial**: `Draft` (para pruebas)

### Paso 2: Configurar Personalidad

Ver documento detallado: `sofia-filbo-personality.md`

**Componentes clave**:
- Purpose (propósito misional)
- Tasks (lista de tareas específicas)
- Audience (perfil del usuario objetivo)
- Tone (configuración tonal)
- Custom Instructions (lineamientos de comportamiento)

### Paso 3: Construir Base de Conocimiento

**Proceso**:
1. Crear estructura de carpetas (ver árbol arriba)
2. Subir cada documento markdown a su carpeta correspondiente
3. Verificar indexación correcta
4. Probar búsquedas de prueba

**Tiempo estimado**: 2-3 horas para carga completa

### Paso 4: Configurar Acciones

**Acciones mínimas necesarias**:
1. **Main Task**: Responder consultas sobre FILBo
2. **Handover**: Transferir a agente humano Corferias cuando sea necesario
3. **Send Message**: Enviar información solicitada (agenda, mapas)

### Paso 5: Conectar Canales

**Canal Principal**: WhatsApp Business
**Canal Secundario**: Web Chat (para demo en sitio)

**Configuración WhatsApp**:
- Número de prueba de Bird.com
- Mensaje de bienvenida automático
- Opt-in message compliance

---

## 🧪 Plan de Testing

### Fase 1: Pruebas Funcionales Básicas

#### Test Suite: Personalidad
1. **Saludo inicial**: "Hola" → Verifica respuesta amigable y presentación
2. **Tono consistente**: Múltiples consultas → Verifica consistencia
3. **Manejo de frustración**: "Esto no me sirve" → Verifica empatía

#### Test Suite: Base de Conocimiento
1. **Consulta directa**: "¿Cuándo empieza FILBo?" → Verifica respuesta precisa
2. **Consulta ambigua**: "Quiero ver algo interesante" → Verifica clarificación
3. **Información no disponible**: "¿Hay descuentos para mayores de 80?" → Verifica admisión honesta

#### Test Suite: Navegación
1. **Ubicación**: "¿Dónde está el pabellón infantil?" → Verifica respuesta con ubicación
2. **Rutas**: "¿Cómo llego desde la entrada principal?" → Verifica instrucciones claras
3. **Servicios**: "¿Dónde hay baños?" → Verifica información práctica

### Fase 2: Pruebas de Flujo Completo

**Escenario 1: Padre de familia planeando visita**
```
Usuario: "Hola, quiero llevar a mis hijos a la feria"
[Sofía saluda y pregunta edades]
Usuario: "7 y 10 años"
[Sofía recomienda actividades infantiles]
Usuario: "¿Dónde están esas actividades?"
[Sofía proporciona ubicación y horarios]
Usuario: "Perfecto, gracias"
[Sofía cierra y ofrece ayuda adicional]
```

**Escenario 2: Estudiante buscando autor específico**
```
Usuario: "¿Va a estar Gabriel García Márquez?"
[Sofía aclara que es autor fallecido, sugiere alternativas]
Usuario: "Ok, ¿qué autores colombianos van?"
[Sofía lista autores colombianos invitados]
Usuario: "¿Cuándo habla [autor X]?"
[Sofía proporciona fecha, hora, sala]
```

**Escenario 3: Escalación necesaria**
```
Usuario: "Compré boletas pero no me llegaron"
[Sofía intenta ayudar con información general]
Usuario: "No, necesito hablar con alguien YA"
[Sofía activa handover con contexto preservado]
```

Ver documento completo: `sofia-testing-scenarios.md`

---

## 📊 Métricas de Éxito del Demo

### KPIs Operacionales
- **Tasa de resolución automática**: Objetivo >75%
- **Tiempo de respuesta promedio**: <3 segundos
- **Tasa de escalación**: <20%
- **Disponibilidad**: 99.9%

### KPIs de Experiencia
- **Satisfacción (CSAT)**: Objetivo >4.5/5
- **Completitud de conversación**: >85%
- **Longitud promedio de conversación**: <8 mensajes

### KPIs de Adopción (si se implementa en vivo)
- **Usuarios únicos del canal**: Medir adopción
- **Mensajes por usuario**: Medir engagement
- **Tasa de opt-in**: % de visitantes que aceptan comunicaciones

---

## 🚀 Roadmap de Implementación

### Semana 1: Preparación
- [ ] Crear estructura en Bird.com
- [ ] Configurar perfil de Sofía
- [ ] Cargar primeros 5 documentos de KB

### Semana 2: Construcción
- [ ] Completar base de conocimiento (20 documentos)
- [ ] Configurar acciones
- [ ] Conectar canal WhatsApp de prueba

### Semana 3: Testing
- [ ] Ejecutar test suites completos
- [ ] Refinar respuestas basado en resultados
- [ ] Ajustar personalidad si es necesario

### Semana 4: Preparación para Demo
- [ ] Crear presentación ejecutiva
- [ ] Preparar escenarios de demostración en vivo
- [ ] Documentar lessons learned

---

## 🔄 Escalabilidad a Otras Ferias

### Plantilla Reutilizable

Este demo de Sofía para FILBo se diseña como **template maestro** para replicar en otras ferias de Corferias:

#### Ferias B2C (Adaptación Directa)
- **Feria del Hogar**: Cambiar KB a productos del hogar, mantener tono amigable
- **SOFA**: Cambiar KB a cultura geek, ajustar tono a más casual/entusiasta
- **NextCar**: Cambiar KB a vehículos, agregar funcionalidad de comparación

#### Ferias B2B (Adaptación Moderada)
- **FIB**: Cambiar KB a industrial, tono más técnico/profesional
- **Agroexpo**: Cambiar KB a agropecuario, agregar lead qualification
- **Meditech**: Cambiar KB a salud, tono profesional con compliance médico

#### Componentes Reutilizables
1. Estructura de carpetas de KB
2. Formato de documentos
3. Configuración de canales
4. Framework de testing
5. Métricas base

#### Componentes Únicos por Feria
1. Contenido específico de KB
2. Ajustes tonales de personalidad
3. Acciones específicas (ej: lead qualification para B2B)
4. Integraciones particulares

---

## 📞 Compliance y Consideraciones Legales

### Ley 1581 de 2012 - Protección de Datos

**Implementación de Opt-in**:
```
Primer mensaje de Sofía:
"¡Hola! Soy Sofía, tu asistente virtual para FILBo 2025.

Para ayudarte mejor, necesito tu consentimiento para procesar tus datos.
Al continuar esta conversación, aceptas nuestra Política de Privacidad:
[link a política de Corferias]

¿En qué puedo ayudarte hoy? 📚"
```

**Datos mínimos recopilados**:
- Número de WhatsApp (automático)
- Preferencias literarias declaradas (opcional)
- Interacciones con el bot (analytics)

**Derechos garantizados**:
- Comando `/detener` para opt-out
- Comando `/datos` para ver información almacenada
- Comando `/borrar` para solicitar eliminación

### Políticas de WhatsApp Business

**Message Templates necesarios** (pre-aprobar en Meta):
1. **Marketing**: Invitación a actividades específicas
2. **Utility**: Confirmación de agenda personalizada
3. **Utility**: Recordatorio 1 día antes del evento

---

## 💡 Valor Agregado para Corferias

### Para la Organización
1. **Reducción de costos operativos**: Menos personal en puntos de información
2. **Datos valiosos**: Insights sobre preferencias de visitantes
3. **Mejora continua**: Identificar actividades más demandadas
4. **Escalabilidad**: Aplicable a 42+ ferias

### Para los Visitantes
1. **Experiencia personalizada**: Agenda curada según intereses
2. **Ahorro de tiempo**: No buscar información físicamente
3. **Accesibilidad**: Disponible 24/7 antes y durante el evento
4. **Conveniencia**: Todo en un canal que ya usan (WhatsApp)

### Para los Expositores (Editoriales)
1. **Mayor visibilidad**: Sofía recomienda stands según intereses del visitante
2. **Tráfico cualificado**: Visitantes llegan con interés pre-establecido
3. **Datos de intención**: Corferias puede ofrecer analytics a expositores

---

## 📎 Documentos Relacionados

1. **[Configuración de Personalidad](./sofia-filbo-personality.md)** - Configuración completa de Sofía
2. **[Base de Conocimiento](./knowledge-base/)** - Todos los documentos de contenido
3. **[Guía de Setup en Bird.com](./sofia-filbo-setup-guide.md)** - Paso a paso técnico
4. **[Escenarios de Testing](./sofia-testing-scenarios.md)** - Test suites completos
5. **[Presentación Ejecutiva](./demo-presentation.md)** - Slides para stakeholders

---

## 🎯 Próximos Pasos

1. ✅ Revisar y aprobar este plan maestro
2. ⏳ Crear configuración detallada de personalidad de Sofía
3. ⏳ Generar documentos de base de conocimiento
4. ⏳ Redactar guía paso a paso de setup en Bird.com
5. ⏳ Desarrollar escenarios completos de testing
6. ⏳ Preparar presentación ejecutiva

---

**Versión**: 1.0
**Fecha**: Enero 2025
**Autor**: Equipo Neero.ai
**Cliente**: Corferias - Corporación de Ferias y Exposiciones
**Caso de Uso**: FILBo 2025 - Demo AI Employee
