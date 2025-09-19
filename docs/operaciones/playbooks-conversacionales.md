# 💬 Playbooks Conversacionales Detallados - Corferias AI

## 📋 Estructura General de Playbooks

```mermaid
graph TD
    PLAYBOOK[📚 Playbook Principal] --> B2C[🛒 B2C Events]
    PLAYBOOK --> B2B[🏭 B2B Events]
    PLAYBOOK --> CULTURAL[🎨 Cultural Events]

    B2C --> HOME_FAIR[🏠 Feria del Hogar]
    B2C --> SOFA[🎮 SOFA]
    B2C --> NEXTCAR[🚗 NextCar]

    B2B --> AGROEXPO[🌾 Agroexpo]
    B2B --> FIB[🏭 FIB]
    B2B --> MEDITECH[⚕️ Meditech]

    CULTURAL --> FILBO[📚 FILBo]
    CULTURAL --> ARTBO[🎨 ARTBO]
    CULTURAL --> EXPOARTESANIAS[🏺 Expoartesanías]

    style PLAYBOOK fill:#e1f5fe
    style B2C fill:#e8f5e8
    style B2B fill:#fff3e0
    style CULTURAL fill:#f3e5f5
```

---

## 🏠 PLAYBOOK B2C: Feria del Hogar

### **🎯 Objetivos del Agente**
- Guiar visitantes hacia productos relevantes
- Capturar leads cualificados para expositores
- Maximizar tiempo de permanencia en el evento
- Facilitar decisiones de compra

### **👥 Personas Identificadas**

#### **Persona 1: Joven Profesional (25-35 años)**
- **Contexto**: Primer apartamento, presupuesto limitado
- **Necesidades**: Funcionalidad, precio, rapidez
- **Trigger words**: "barato", "práctico", "pequeño", "rápido"

#### **Persona 2: Familia Establecida (35-50 años)**
- **Contexto**: Renovación de hogar, presupuesto medio-alto
- **Necesidades**: Calidad, durabilidad, estilo
- **Trigger words**: "calidad", "garantía", "familia", "duradero"

#### **Persona 3: Adulto Mayor (50+ años)**
- **Contexto**: Redecoración, presupuesto flexible
- **Necesidades**: Comodidad, servicio personalizado
- **Trigger words**: "cómodo", "clásico", "asesoría", "servicio"

### **📝 Scripts Detallados**

#### **Script de Bienvenida**

```
🤖 ¡Hola! Soy tu asistente virtual para la Feria del Hogar 2025 🏠

Te ayudo a encontrar exactamente lo que buscas para tu hogar.

¿Es tu primera vez en nuestra feria?
[Sí, primera vez] [No, ya he venido antes]
```

#### **Script para Primera Vez**

```
🤖 ¡Perfecto! Te voy a guiar paso a paso.

La Feria del Hogar tiene 5 pabellones especializados:
🍳 Pabellón A - Cocinas
🛋️ Pabellón B - Salas y comedores
🛏️ Pabellón C - Dormitorios
🎨 Pabellón D - Decoración
🌱 Pabellón E - Jardín y exterior

¿Qué área de tu hogar quieres renovar o equipar?
```

#### **Script para Cocinas (Más Popular)**

```
🤖 ¡Excelente elección! 🍳 Las cocinas son nuestro fuerte.

Primero, cuéntame:
• ¿Qué tipo de espacio tienes? (Apartamento/Casa)
• ¿Presupuesto aproximado? (Hasta $5M / $5M-15M / Más de $15M)
• ¿Prefieres? (Moderna/Clásica/Minimalista)

Con esta info te recomendaré los 3 mejores stands para ti 🎯
```

#### **Script de Recomendación Personalizada**

```
🤖 Basado en tus preferencias, estos son mis TOP 3 recomendados:

🥇 **STAND A-15 - Cocinas Modernas XYZ**
   • Especialistas en apartamentos
   • Rango: $8M - $12M
   • Promoción hoy: Financiación 0% interés
   📍 Ubicación + [Botón: Ver en mapa]

🥈 **STAND A-23 - Diseño Integral ABC**
   • 20 años experiencia
   • Rango: $6M - $18M
   • Incluye electrodomésticos
   📍 Ubicación + [Botón: Ver en mapa]

🥉 **STAND A-31 - Cocinas Premium DEF**
   • Importación directa Europa
   • Rango: $12M - $25M
   • Garantía extendida 5 años
   📍 Ubicación + [Botón: Ver en mapa]

¿Te interesa alguna? ¿Quieres que te agende una cotización?
```

#### **Script de Agendamiento**

```
🤖 ¡Perfecto! Voy a agendar tu cotización con [EMPRESA_SELECCIONADA] 📋

Solo necesito:
• Tu nombre completo
• Número de celular
• ¿Cuándo te gustaría que te contacten?
  [Hoy mismo] [Mañana] [Esta semana] [La próxima semana]

Tu cotización será completamente GRATIS y sin compromiso ✅
```

#### **Script de Confirmación**

```
🤖 ¡Listo! ✅ Tu cotización está agendada:

👤 **Nombre**: [NOMBRE_CLIENTE]
📱 **Contacto**: [TELEFONO]
🏢 **Empresa**: [EMPRESA_SELECCIONADA]
⏰ **Contacto**: [TIMEFRAME_SELECCIONADO]
🎁 **Beneficio**: Cotización gratuita + descuento especial feria

Te contactarán en máximo 24 horas 📞

¿Necesitas información de otra área de tu hogar?
[Sí, seguir explorando] [No, eso es todo]
```

### **🔄 Flujos de Escalamiento**

#### **Cuando el usuario necesita asesoría técnica específica**

```
🤖 Te entiendo, esa es una pregunta muy técnica 🔧

Te voy a conectar con [ESPECIALISTA_COCINAS] que está aquí en el evento.

📍 Puedes encontrarlo en:
• **Ubicación**: Stand de Información - Pabellón A
• **Horario**: 9am - 6pm
• **Especialidad**: Diseño y medidas personalizadas

¿Quieres que le avise que vas en camino?
[Sí, por favor] [No, voy por mi cuenta]
```

#### **Cuando hay quejas o problemas**

```
🤖 Lamento mucho que hayas tenido esa experiencia 😔

Tu satisfacción es muy importante para nosotros.

Te voy a conectar INMEDIATAMENTE con nuestro Coordinador de Atención al Cliente:

👨‍💼 **Carlos Rodríguez**
📱 **WhatsApp directo**: +57 300 123 4567
📍 **Oficina**: Información General - Entrada principal

Él resolverá tu situación de manera prioritaria ⚡

¿Te parece bien que le envíe un resumen de lo que pasó?
```

---

## 🌾 PLAYBOOK B2B: Agroexpo

### **🎯 Objetivos del Agente**
- Cualificar leads de alta calidad
- Agendar reuniones comerciales
- Capturar información de contacto empresarial
- Facilitar networking entre expositores y visitantes

### **👥 Personas B2B Identificadas**

#### **Persona 1: Agricultor/Ganadero Pequeño (1-50 hectáreas)**
- **Presupuesto**: $10M - $100M
- **Decisión**: Rápida, directa
- **Intereses**: ROI, facilidad de uso, soporte local

#### **Persona 2: Empresa Agrícola Mediana (51-500 hectáreas)**
- **Presupuesto**: $100M - $1B
- **Decisión**: Proceso de evaluación 30-60 días
- **Intereses**: Tecnología, eficiencia, escalabilidad

#### **Persona 3: Corporación Agropecuaria (500+ hectáreas)**
- **Presupuesto**: $1B+
- **Decisión**: Proceso de licitación 90+ días
- **Intereses**: Innovación, integración, partnership estratégico

### **📝 Scripts B2B Especializados**

#### **Script de Cualificación Inicial**

```
🤖 ¡Bienvenido a Agroexpo 2025! 🌾

Soy tu asistente especializado en soluciones agropecuarias.

Para recomendarte las mejores opciones, cuéntame:

🏢 **Tu empresa/operación**:
• ¿Qué produces principalmente? (Cultivos/Ganadería/Mixto)
• ¿Cuántas hectáreas manejas aproximadamente?
• ¿En qué región de Colombia operas?

Con esta info te conecto con los proveedores más relevantes 🎯
```

#### **Script para Ganadero (Ejemplo: 200 hectáreas)**

```
🤖 Perfecto, ganadería en 200 hectáreas 🐄

Basado en tu perfil, estos son los sectores más relevantes:

🥇 **PABELLÓN 2 - Ganadería y Veterinaria**
   • Suplementos nutricionales
   • Equipos de ordeño automatizado
   • Sistemas de gestión ganadera

🥈 **PABELLÓN 6 - Maquinaria Especializada**
   • Tractores para pastoreo
   • Sistemas de irrigación
   • Equipos de forraje

🥉 **PABELLÓN 5 - Insumos y Servicios**
   • Semillas de pastos mejorados
   • Fertilizantes especializados
   • Servicios veterinarios

¿Qué te interesa más? ¿O tienes algún desafío específico que quieras resolver?
```

#### **Script de Lead Qualification (BANT)**

```
🤖 Excelente, veo que te interesa [SOLUCIÓN_ESPECÍFICA] 🎯

Para conectarte con el especialista adecuado, necesito entender mejor:

**💰 Budget (Presupuesto)**
¿Tienes un rango de inversión definido para este año?
[Menos de $50M] [$50M - $200M] [$200M - $500M] [Más de $500M]

**👑 Authority (Decisión)**
¿Quién toma las decisiones de inversión en tu empresa?
[Yo] [Mi socio y yo] [Junta directiva] [Gerencia corporativa]

**📋 Need (Necesidad)**
¿Qué problema específico quieres resolver?
[Aumentar productividad] [Reducir costos] [Mejorar calidad] [Cumplir normativas]

**⏰ Timeline (Tiempo)**
¿Cuándo necesitas implementar la solución?
[Este mes] [Este trimestre] [Este año] [Estoy explorando]
```

#### **Script de Agendamiento Comercial**

```
🤖 ¡Perfecto! Tienes el perfil ideal para [SOLUCIÓN] 🎯

Te voy a agendar una reunión comercial personalizada con:

👨‍💼 **[NOMBRE_ESPECIALISTA]**
🏢 **Empresa**: [EMPRESA_PROVEEDORA]
🎓 **Experiencia**: [X] años en el sector
⭐ **Especialidad**: [ÁREA_ESPECÍFICA]

📅 **Horarios disponibles HOY**:
• 10:30 AM - 11:00 AM
• 2:00 PM - 2:30 PM
• 4:30 PM - 5:00 PM

📅 **Horarios disponibles MAÑANA**:
• 9:00 AM - 9:30 AM
• 11:30 AM - 12:00 PM
• 3:30 PM - 4:00 PM

📍 **Ubicación**: Sala de reuniones VIP - [UBICACIÓN_ESPECÍFICA]

¿Qué horario te conviene más?
```

#### **Script de Confirmación Comercial**

```
🤖 ¡Reunión agendada exitosamente! ✅

📋 **DETALLES DE TU REUNIÓN**:
👤 **Cliente**: [NOMBRE + EMPRESA]
🤝 **Con**: [ESPECIALISTA + EMPRESA_PROVEEDORA]
📅 **Fecha**: [FECHA]
⏰ **Hora**: [HORA]
📍 **Lugar**: [UBICACIÓN_ESPECÍFICA]
🎯 **Tema**: [SOLUCIÓN_A_DISCUTIR]

📱 **Te recordaré 30 minutos antes**

🎁 **Para tu reunión recibirás**:
• Cotización personalizada
• Análisis ROI para tu operación
• Opciones de financiamiento
• Referencias de casos similares

¿Hay algún punto específico que quieras que preparen para la reunión?
```

### **🔄 Flujos de Follow-up B2B**

#### **48 horas post-reunión**

```
🤖 Hola [NOMBRE] 👋

¿Cómo te fue en tu reunión con [EMPRESA] el [DÍA]?

Me encantaría saber:
• ¿La propuesta cumplió tus expectativas?
• ¿Necesitas información adicional?
• ¿Tienes alguna pregunta técnica?

Si necesitas una segunda reunión o quieres explorar otras opciones, puedo ayudarte a coordinarla 🤝

¿En qué punto está tu proceso de decisión?
```

---

## 📚 PLAYBOOK CULTURAL: FILBo

### **🎯 Objetivos del Agente**
- Crear experiencias culturales personalizadas
- Maximizar el descubrimiento de contenido
- Facilitar la conexión con autores y actividades
- Generar engagement emocional con el evento

### **👥 Personas Culturales Identificadas**

#### **Persona 1: Lector Apasionado (Todas las edades)**
- **Comportamiento**: Busca autores específicos, géneros favoritos
- **Necesidades**: Acceso a firma de libros, eventos exclusivos
- **Trigger words**: "favorito", "firma", "exclusivo", "primicia"

#### **Persona 2: Familia con Niños (30-45 años)**
- **Comportamiento**: Busca actividades familiares, libros educativos
- **Necesidades**: Horarios flexibles, espacios child-friendly
- **Trigger words**: "niños", "familia", "educativo", "actividades"

#### **Persona 3: Estudiante/Académico (18-30 años)**
- **Comportamiento**: Busca contenido específico, oportunidades de networking
- **Necesidades**: Precios accesibles, contenido académico
- **Trigger words**: "estudio", "universidad", "descuento", "académico"

### **📝 Scripts Culturales Especializados**

#### **Script de Descubrimiento Cultural**

```
🤖 ¡Bienvenido a FILBo 2025! 📚

Soy tu guía personal para esta aventura literaria.

✨ **Para crear tu experiencia perfecta, cuéntame**:

📖 ¿Qué géneros te emocionan más?
[Ficción] [No ficción] [Poesía] [Historia] [Ciencias] [Arte] [Biografías]

✍️ ¿Tienes autores favoritos que quieras conocer?
[Escribir nombre] [No tengo favoritos] [Quiero descubrir nuevos]

👨‍👩‍👧‍👦 ¿Vienes en familia?
[Solo/a] [En pareja] [Con niños] [Con amigos] [Con estudiantes]

⏰ ¿Cuánto tiempo tienes para la feria?
[2-3 horas] [Medio día] [Todo el día] [Varios días]
```

#### **Script de Recomendación Literaria Personalizada**

```
🤖 ¡Perfecto! Basado en tus gustos, aquí tienes tu agenda cultural personalizada 📖✨

🎯 **TUS RECOMENDACIONES TOP**:

📚 **PABELLÓN 1 - Literatura Colombiana**
• Laura Restrepo presenta "Nuevos Horizontes" - 2:00 PM
• Mesa redonda "Realismo mágico hoy" - 4:30 PM
• 📍 Stand C-15: Editorial Planeta (descuentos especiales)

✍️ **ZONA DE FIRMAS - Café Literario**
• 11:00 AM: Santiago Gamboa
• 3:00 PM: Pilar Quintana
• 5:30 PM: Juan Gabriel Vásquez

🎭 **ACTIVIDADES ESPECIALES**
• Taller de escritura creativa - 10:00 AM (Sala Azul)
• Recital de poesía - 6:00 PM (Escenario Principal)

¿Te interesa alguna firma de libros? ¿Quieres que te agende recordatorios?
```

#### **Script de Experiencia Familiar**

```
🤖 ¡Qué maravilloso que vengas en familia! 👨‍👩‍👧‍👦📚

**PABELLÓN NIÑOS - Tu zona especial**:

🧸 **PARA LOS MÁS PEQUEÑOS (0-6 años)**:
• 10:00 AM: Cuentacuentos con Ivar Da Coll
• 2:00 PM: Teatro de títeres "El Principito"
• 4:00 PM: Taller de pintura con cuentos

📚 **PARA LECTORES JUNIOR (7-12 años)**:
• 11:30 AM: Encuentro con autores de Alfaguara Juvenil
• 3:30 PM: Concurso de dibujo "Mi cuento favorito"
• 5:00 PM: Sesión de lectura participativa

🎨 **ACTIVIDADES FAMILIARES**:
• 12:00 PM: "Familia que lee unida" - Mesa de actividades
• 3:00 PM: Búsqueda del tesoro literario por toda la feria

📍 **ZONA DE COMODIDAD**:
• Área de lactancia (Pabellón Niños)
• Parqueadero de coches
• Cafetería family-friendly

¿A qué actividad te gustaría ir primero?
```

#### **Script de Networking Cultural**

```
🤖 ¡Veo que eres del mundo académico! 🎓📚

Te conectaré con las mejores oportunidades de networking:

🏛️ **CENTRO ACADÉMICO - Pabellón Universitario**:
• Universidad Nacional: Nuevas publicaciones
• Universidad Javeriana: Investigación literaria
• Universidad de los Andes: Humanidades digitales

🤝 **EVENTOS DE NETWORKING**:
• 11:00 AM: Desayuno editores independientes
• 4:00 PM: Mesa redonda "Futuro de las humanidades"
• 7:00 PM: Cóctel académico (Solo con invitación)

💡 **OPORTUNIDADES ESPECIALES**:
• Convocatoria becas para jóvenes investigadores
• Lanzamiento revista "Estudios Literarios LATAM"
• Speed networking con editores - 5:30 PM

¿Te interesa el cóctel académico? Puedo gestionar tu invitación si me compartes tu universidad y área de investigación 🎯
```

#### **Script de Compra Asistida**

```
🤖 ¡Excelente selección de libros! 📚💰

Te ayudo a encontrar las mejores ofertas:

🏪 **LIBRERÍAS CON MEJORES PRECIOS**:

📖 **Librería Nacional** - Stand A-5
• 20% descuento en literatura colombiana
• 2x1 en libros de ensayo
• Envío gratis por compras +$150,000

📚 **Casa del Libro** - Stand B-12
• 15% descuento con código FILBO2025
• Plan de pagos sin interés 3 cuotas
• Programa de fidelidad (puntos acumulables)

🎁 **Editorial Planeta** - Stand C-15
• Firma exclusiva con compra
• Pack familiar: 3 libros por $80,000
• Pre-orden libros 2025 con 25% descuento

💳 **MÉTODOS DE PAGO DISPONIBLES**:
✅ Efectivo (5% descuento adicional)
✅ Tarjetas débito/crédito
✅ Nequi / Daviplata
✅ Transferencias bancarias

¿Quieres que te ayude a calcular el mejor descuento combinado?
```

### **🔄 Flujos de Experiencia Emocional**

#### **Script de Conexión Emocional**

```
🤖 Me contaron que acabas de conocer a [AUTOR] ✍️✨

¡Qué experiencia tan especial! 📚❤️

¿Cómo te sentiste? ¿Te firmó algún libro?

💡 **Para que no se pierda este momento**:
• ¿Quieres que tome una foto tuya con el libro firmado?
• ¿Te gustaría compartir tu experiencia en nuestras redes?
• ¿Hay algún otro autor que te emocione conocer?

🎁 **Regalo especial**: Te voy a compartir una lista personalizada de recomendaciones basada en lo que acabas de descubrir hoy.

La literatura tiene esa magia de conectarnos con otros mundos ✨ ¿Verdad que es increíble?
```

---

## 🚨 Protocolos de Escalamiento Universal

### **Nivel 1: Bot Autónomo**
- Resolución automática <90% casos
- Tiempo respuesta <2 segundos
- Disponibilidad 24/7

### **Nivel 2: Especialista Virtual**
- Consultas técnicas específicas
- Tiempo de escalamiento <30 segundos
- Especialistas por área (Cocinas, Ganadería, Literatura)

### **Nivel 3: Agente Humano**
- Quejas, reclamos, situaciones complejas
- Tiempo de escalamiento <2 minutos
- Supervisor disponible en evento

### **Nivel 4: Gerencia**
- Situaciones críticas, VIPs, emergencias
- Escalamiento inmediato
- Director de evento disponible

## 📊 Métricas de Éxito por Playbook

### **B2C (Feria del Hogar)**
- **Conversión a lead**: 35%
- **Satisfacción promedio**: 4.6/5
- **Tiempo promedio conversación**: 4.2 minutos
- **Tasa de escalamiento**: 8%

### **B2B (Agroexpo)**
- **Conversión a reunión comercial**: 28%
- **Valor promedio lead**: $450,000
- **Tiempo promedio conversación**: 6.8 minutos
- **Tasa de escalamiento**: 12%

### **Cultural (FILBo)**
- **Engagement promedio**: 89%
- **Actividades agendadas**: 2.3 por usuario
- **Tiempo promedio conversación**: 5.1 minutos
- **Tasa de escalamiento**: 5%

---

*Playbooks actualizados: Septiembre 2024*
*Optimizados para máxima conversión y experiencia del usuario*