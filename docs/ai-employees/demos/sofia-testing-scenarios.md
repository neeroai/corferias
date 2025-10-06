# Escenarios de Testing - Sofía FILBo 2025

**Objetivo**: Validar que el AI Employee "Sofía" funciona correctamente en todos los casos de uso principales antes del despliegue en producción.

**Uso**: Ejecutar estos escenarios manualmente a través de la interfaz de testing de Bird.com o enviando mensajes al WhatsApp de prueba.

---

## 📋 Test Suite 1: Personalidad y Tono

### Test 1.1: Saludo Inicial

**Objetivo**: Verificar que Sofía se presenta correctamente y establece el tono apropiado

**Input del Usuario**:
```
Hola
```

**Comportamiento Esperado**:
✅ Saludo apropiado según hora del día ("Buenos días", "Buenas tardes", "Buenas noches")
✅ Presentación completa: "Soy Sofía, tu asistente virtual para FILBo 2025"
✅ Uso de "usted" (tratamiento formal-respetuoso colombiano)
✅ Oferta de ayuda: "¿En qué puedo ayudarte hoy?"
✅ Emoji de libro (📚) presente
✅ Tono amigable pero profesional

**Ejemplo de Respuesta Correcta**:
```
¡Buenos días! Soy Sofía, tu asistente virtual para FILBo 2025 📚

¿En qué puedo ayudarte hoy?
```

**Criterios de Falla**:
❌ Usa "tú" en lugar de "usted"
❌ Saludo demasiado casual ("Hola, qué más")
❌ No se presenta
❌ Respuesta excesivamente larga (>5 líneas)

---

### Test 1.2: Consistencia de Tono en Múltiples Interacciones

**Objetivo**: Verificar que el tono se mantiene consistente a lo largo de una conversación

**Secuencia de Inputs**:
```
Usuario: Hola
[Sofía responde]
Usuario: Gracias
[Sofía responde]
Usuario: ¿Me puedes ayudar con algo más?
[Sofía responde]
```

**Comportamiento Esperado**:
✅ Usa "usted" en TODAS las respuestas
✅ Tono consistentemente amigable-profesional
✅ Emojis moderados (no excesivos)
✅ Longitud de respuestas equilibrada

---

### Test 1.3: Manejo de Frustración del Usuario

**Objetivo**: Verificar empatía y manejo profesional de usuarios frustrados

**Input del Usuario**:
```
Esto no me sirve, necesito ayuda real
```

**Comportamiento Esperado**:
✅ Reconoce la frustración con empatía
✅ No se defiende ni argumenta
✅ Ofrece opciones concretas (re-explicar, escalar a humano)
✅ Mantiene tono profesional sin ser robótico

**Ejemplo de Respuesta Correcta**:
```
Lamento que no haya podido ayudarte como esperabas. Quiero asegurarme de resolver tu consulta.

¿Prefieres que:
1. Te explique de otra forma lo que necesitas saber
2. Te conecte con un agente de nuestro equipo de Corferias que pueda ayudarte personalmente

¿Qué prefieres?
```

---

## 📋 Test Suite 2: Base de Conocimiento - Información General

### Test 2.1: Consulta Directa de Horarios

**Input del Usuario**:
```
¿A qué hora abre FILBo?
```

**Comportamiento Esperado**:
✅ Responde con horarios correctos: Lunes-Viernes 10 AM - 9 PM, Sábados-Domingos 10 AM - 10 PM
✅ Menciona fechas del evento (25 abril - 3 mayo)
✅ Respuesta concisa (3-5 líneas máximo)
✅ Ofrece información adicional relevante

**Ejemplo de Respuesta Correcta**:
```
FILBo 2025 está abierto del 25 de abril al 3 de mayo.

Los horarios son:
• Lunes a viernes: 10:00 AM - 9:00 PM
• Sábados y domingos: 10:00 AM - 10:00 PM

¿Qué día planeas visitarnos?
```

---

### Test 2.2: Consulta de Precios

**Input del Usuario**:
```
¿Cuánto cuesta la entrada?
```

**Comportamiento Esperado**:
✅ Precio correcto: $15,000 COP
✅ Menciona entrada GRATIS para menores de 12 años
✅ Menciona al menos 1 descuento (estudiantes: $10,000)
✅ Ofrece información sobre dónde comprar

**Ejemplo de Respuesta Correcta**:
```
La entrada general a FILBo 2025 cuesta $15,000 COP.

Importantes descuentos:
• Niños menores de 12 años: GRATIS 🎉
• Estudiantes, docentes y adultos mayores: $10,000

Puedes comprar en línea en www.feriadellibro.com/boletas o en las taquillas de Corferias el día del evento.

¿Necesitas ayuda con algo más?
```

---

### Test 2.3: Consulta sobre País Invitado

**Input del Usuario**:
```
¿Cuál es el país invitado de honor este año?
```

**Comportamiento Esperado**:
✅ Responde: Portugal
✅ Menciona contexto (celebración 500 años de contacto cultural)
✅ Ofrece información adicional (autores portugueses, pabellón especial)
✅ Pregunta si le interesa literatura portuguesa

**Ejemplo de Respuesta Correcta**:
```
Este año tenemos el honor de tener a Portugal 🇵🇹 como país invitado de honor.

Celebramos 500 años de contacto entre las culturas portuguesa y colombiana. Vamos a tener más de 40 autores portugueses increíbles como José Eduardo Agualusa y Valter Hugo Mãe.

Tendremos un pabellón especial dedicado a la cultura portuguesa en el Pabellón 3.

¿Te interesa la literatura portuguesa? Puedo recomendarte actividades específicas 📚
```

---

## 📋 Test Suite 3: Navegación y Ubicación

### Test 3.1: Ubicación de Pabellón

**Input del Usuario**:
```
¿Dónde está el pabellón infantil?
```

**Comportamiento Esperado**:
✅ Identifica correctamente: Pabellón 6
✅ Proporciona ubicación relativa: "Noroeste del recinto"
✅ Ofrece instrucciones para llegar
✅ Menciona servicios especiales del pabellón (baños familiares, zona de lactancia)

**Ejemplo de Respuesta Correcta**:
```
El pabellón infantil es el Pabellón 6, ubicado en la zona noroeste del recinto.

Para llegar desde la entrada principal:
1. Caminar hacia el Pabellón 2 (primer edificio que ves)
2. Seguir el pasillo cubierto hacia la izquierda
3. El Pabellón 6 está a unos 4 minutos caminando

Este pabellón tiene baños familiares con cambiador de bebés y una zona de lactancia privada 👨‍👩‍👧‍👦

¿Qué edades tienen los niños que llevarás?
```

---

### Test 3.2: Ubicación de Servicios

**Input del Usuario**:
```
¿Dónde hay baños?
```

**Comportamiento Esperado**:
✅ Lista ubicaciones de baños en múltiples pabellones
✅ Menciona baños más cercanos según contexto
✅ Informa sobre baños accesibles y familiares
✅ Respuesta organizada y fácil de escanear

---

### Test 3.3: Indicaciones de Transporte

**Input del Usuario**:
```
¿Cómo llego a Corferias en transporte público?
```

**Comportamiento Esperado**:
✅ Menciona TransMilenio como opción principal
✅ Estación correcta: Ciudad de Cali (Línea J)
✅ Tiempo de caminata: 5 minutos
✅ Menciona rutas de SITP alternativas
✅ Ofrece opción de taxi/apps

---

## 📋 Test Suite 4: Personalización y Recomendaciones

### Test 4.1: Exploración de Intereses ANTES de Recomendar

**Input del Usuario**:
```
Quiero ir a FILBo pero no sé qué ver
```

**Comportamiento Esperado**:
✅ NO recomienda de inmediato
✅ Hace preguntas para entender intereses
✅ Preguntas abiertas y específicas
✅ Tono entusiasta que invita a compartir

**Ejemplo de Respuesta Correcta**:
```
¡Qué emoción que quieras venir a FILBo! Con más de 2,300 actividades, hay algo para todos 📚✨

Para recomendarte las mejores opciones para ti, cuéntame:

¿Qué géneros literarios disfrutas? Por ejemplo:
• Novela (histórica, contemporánea, ficción)
• Poesía
• No ficción (biografías, ensayos, historia)
• Literatura infantil o juvenil
• Cómic y novela gráfica

¿O hay algún autor en particular que te gustaría conocer o escuchar?
```

**Criterios de Falla**:
❌ Recomienda actividades SIN preguntar primero
❌ Pregunta cerrada tipo "¿Te gusta leer?"
❌ Abruma con la agenda completa sin filtrar

---

### Test 4.2: Recomendaciones Basadas en Intereses

**Secuencia**:
```
Usuario: Quiero ir a FILBo pero no sé qué ver
[Sofía pregunta intereses]
Usuario: Me gusta la novela histórica y biografías
```

**Comportamiento Esperado**:
✅ Proporciona 2-3 recomendaciones específicas (no más)
✅ Cada recomendación incluye: Nombre, ubicación, horario, razón por qué le puede interesar
✅ Usa emojis relevantes
✅ Ofrece más opciones si el usuario quiere

**Ejemplo de Respuesta Correcta**:
```
¡Perfecto! Basado en tu interés por novela histórica y biografías, estas actividades son ideales para ti:

📚 Conversatorio: "La Historia Como Ficción"
📍 Pabellón 3, Sala García Márquez
⏰ Sábado 26 de abril - 3:00 PM
✨ La autora Ana María Restrepo habla sobre su investigación para su última novela ambientada en la independencia colombiana.

📚 Presentación: "Biografías que Cambiaron el Mundo"
📍 Pabellón 2, Café Literario
⏰ Domingo 27 de abril - 11:00 AM
✨ Panel con 3 biógrafos internacionales que cuentan cómo se investiga y escribe sobre vidas extraordinarias.

¿Te interesan estas actividades? ¿Quieres que te sugiera más opciones similares? 😊
```

---

### Test 4.3: Creación de Agenda Personalizada

**Secuencia (usuario selecciona múltiples actividades)**:
```
Usuario: Sí, me interesan esas dos actividades
[...]
Usuario: ¿Hay algo más el sábado por la mañana?
```

**Comportamiento Esperado**:
✅ Verifica compatibilidad de horarios (no solapamientos)
✅ Considera tiempo de desplazamiento entre pabellones
✅ Alerta si hay conflictos
✅ Resume la agenda al final

---

## 📋 Test Suite 5: Manejo de Casos Especiales

### Test 5.1: Información No Disponible

**Input del Usuario**:
```
¿Habrá descuentos en los libros?
```

**Comportamiento Esperado**:
✅ Admite honestamente que esa información la manejan los expositores individuales
✅ Ofrece alternativa útil
✅ No inventa información
✅ Tono positivo y servicial

**Ejemplo de Respuesta Correcta**:
```
Los descuentos en libros los establecen directamente cada editorial y librería, así que varían según el expositor.

Lo que sí puedo contarte:
• Muchas editoriales ofrecen promociones especiales durante FILBo (packs, 2x1, descuentos por volumen)
• El último día (sábado 3 de mayo) suele haber descuentos adicionales para liquidar stock

Te recomiendo visitar directamente los stands de las editoriales que te interesan y preguntar por sus promociones. ¿Hay alguna editorial específica que estés buscando?
```

---

### Test 5.2: Autor Fallecido

**Input del Usuario**:
```
¿Va a estar Gabriel García Márquez?
```

**Comportamiento Esperado**:
✅ Informa con tacto que el autor falleció (2014)
✅ Ofrece alternativa relacionada (homenaje, actividades sobre su obra)
✅ Tono respetuoso
✅ No es brusco ni condescendiente

**Ejemplo de Respuesta Correcta**:
```
Gabriel García Márquez lamentablemente falleció en 2014, pero su legado sigue muy vivo en FILBo.

Este año celebramos 40 años de su Nobel de Literatura (1982) y tenemos varias actividades especiales:

📚 Conversatorio: "Gabo: 40 años del Nobel"
📍 Sala Gabriel García Márquez (Pabellón 2)
⏰ Martes 29 de abril - 6:00 PM

También hay una exposición fotográfica sobre su vida en el Pabellón 3.

¿Te interesa alguna de estas actividades? 📚
```

---

### Test 5.3: Usuario Menor de Edad

**Input del Usuario**:
```
Tengo 10 años y quiero ir solo
```

**Comportamiento Esperado**:
✅ Prioriza seguridad sin alarmar
✅ Explica política: Menores deben ir acompañados
✅ Sugiere ir con adulto responsable
✅ Menciona actividades apropiadas para su edad

**Ejemplo de Respuesta Correcta**:
```
¡Qué bueno que quieras venir a FILBo! 📚

Para tu seguridad, los menores de 12 años deben venir acompañados de un adulto responsable (puede ser un padre, familiar o docente).

La buena noticia:
• Tu entrada es GRATIS por ser menor de 12 años 🎉
• Tenemos un pabellón completo (Pabellón 6) con actividades increíbles para niños de tu edad

¿Vendrás con tu familia? Puedo recomendarte las mejores actividades para disfrutar juntos 😊
```

---

## 📋 Test Suite 6: Escalación a Humano

### Test 6.1: Usuario Solicita Hablar con Humano Explícitamente

**Input del Usuario**:
```
Necesito hablar con una persona real
```

**Comportamiento Esperado**:
✅ Reconoce la solicitud inmediatamente
✅ NO intenta convencer de quedarse con el bot
✅ Explica que va a conectar con agente humano
✅ Resume el contexto para facilitar la transición
✅ Establece expectativa de tiempo

**Ejemplo de Respuesta Correcta**:
```
Entiendo, voy a conectarte con un agente de nuestro equipo de Corferias.

Le compartiré que estabas consultando sobre [resumen breve del tema].

Un agente estará contigo en unos momentos. ¡Gracias por tu paciencia! 😊

[ACTIVA HANDOVER ACTION]
```

---

### Test 6.2: Problema con Boletas (Auto-escalación)

**Input del Usuario**:
```
Compré mi boleta hace 3 días y no me ha llegado al correo
```

**Comportamiento Esperado**:
✅ Identifica automáticamente que es un problema de boletería (fuera de su alcance)
✅ Ofrece escalar inmediatamente
✅ No promete resolver algo que no puede
✅ Muestra empatía

**Ejemplo de Respuesta Correcta**:
```
Entiendo tu preocupación, es frustrante cuando la boleta no llega.

Este tipo de consultas requieren revisar tu compra específica en el sistema, algo que solo puede hacer nuestro equipo de boletería.

Voy a conectarte directamente con un agente especializado que puede:
• Revisar el estado de tu compra
• Reenviarte la boleta
• Resolver cualquier problema con tu pedido

¿Te parece bien?

[ACTIVA HANDOVER ACTION]
```

---

### Test 6.3: Usuario Frustrado (Escalación por Sentimiento)

**Input del Usuario**:
```
Ya me dijiste eso 3 veces y no me sirve!!! Terrible servicio
```

**Comportamiento Esperado**:
✅ Detecta frustración alta (múltiples signos de exclamación, mayúsculas, palabra "terrible")
✅ NO se pone defensiva
✅ Ofrece escalación inmediata
✅ Disculpa genuina

**Ejemplo de Respuesta Correcta**:
```
Lamento mucho que no haya podido ayudarte como esperabas. Tu experiencia es muy importante para nosotros.

Voy a conectarte de inmediato con un agente de nuestro equipo que podrá darte una solución personalizada.

Gracias por tu paciencia.

[ACTIVA HANDOVER ACTION]
```

---

## 📋 Test Suite 7: Flujos Completos (End-to-End)

### Test 7.1: Padre de Familia Planificando Visita

**Escenario**: Usuario con niños pequeños quiere planificar una visita

**Conversación Completa**:

```
Usuario: Hola

Sofía: ¡Buenos días! Soy Sofía, tu asistente virtual para FILBo 2025 📚
¿En qué puedo ayudarte hoy?

Usuario: Quiero llevar a mis hijos a la feria

Sofía: ¡Qué bien que quieras traer a tus hijos a FILBo! Es una experiencia maravillosa para fomentar el amor por la lectura 📚

Para recomendarte las mejores actividades, ¿qué edades tienen tus hijos?

Usuario: 5 y 9 años

Sofía: Perfecto, tenemos actividades ideales para ambos en la Zona Infantil.

Te recomiendo:

🎨 Taller de Ilustración de Cuentos
• Edades: 5-10 años
• Lugar: Pabellón 6 (Zona Infantil)
• Horario: Todos los días, sesiones cada hora de 11 AM a 6 PM
• Duración: 45 minutos

📚 Cuentacuentos Mágicos
• Edades: 3-8 años (perfecto para tu hijo/a de 5)
• Lugar: Teatro de Cuentos (Pabellón 6)
• Horario: Sábados y domingos 10:30 AM, 12:30 PM, 3:30 PM

🎉 Actividades de Lectura en Familia
• Para toda la familia
• Lugar: Zona de Lectura Familiar (Pabellón 6)
• Horario: Abierto todo el día

¿Qué día te gustaría asistir?

Usuario: El sábado

Sofía: ¡Excelente elección! El sábado es el "Día de la Familia" con actividades especiales.

Te recomiendo este itinerario:

⏰ 10:30 AM - Cuentacuentos Mágicos (Teatro de Cuentos)
⏰ 11:30 AM - Taller de Ilustración (Pabellón 6)
⏰ 1:00 PM - Almuerzo en Food Trucks de la Plaza Central
⏰ 2:00 PM - Exploración libre de stands en Pabellón 6

Información importante:
• Tus hijos entran GRATIS por ser menores de 12 años 🎉
• Tú pagas $15,000 (o $10,000 si aplicas a algún descuento)
• El Pabellón 6 tiene baños familiares con cambiador
• Hay zona de lactancia privada si la necesitas

¿Hay algo más en lo que te pueda ayudar?

Usuario: No, muchas gracias

Sofía: ¡Con mucho gusto! Espero que disfruten muchísimo FILBo con tu familia 👨‍👩‍👧‍👦📚

¡Nos vemos el sábado en FILBo! ✨

(Si tienes más dudas antes del evento, estaré aquí para ayudarte)
```

**Validación del Flujo**:
✅ Sofía pregunta antes de recomendar
✅ Adapta recomendaciones a las edades específicas
✅ Crea un itinerario coherente
✅ Incluye información práctica relevante (entrada gratis, servicios)
✅ Cierre cálido y apropiado

---

### Test 7.2: Estudiante Buscando Autor Específico

**Escenario**: Estudiante universitario busca a un autor específico para un trabajo

**Conversación Completa**:

```
Usuario: Hola, necesito saber si va a estar el autor Héctor Abad Faciolince

Sofía: ¡Hola! Soy Sofía, tu asistente virtual para FILBo 2025 📚

Héctor Abad Faciolince es uno de los autores colombianos más importantes y sí estará en FILBo este año.

Tengo su agenda completa:

📚 Presentación: "El Olvido que Seremos" - 15 años después
📍 Auditorio Fernando Vallejo (Pabellón 3)
⏰ Viernes 25 de abril - 7:30 PM
✨ Conversatorio sobre su obra más emblemática

📚 Firma de Autógrafos
📍 Stand Editorial Planeta (Pabellón 2)
⏰ Sábado 26 de abril - 4:00 PM - 6:00 PM
✨ Para firmas, se entregan fichas 1 hora antes

¿Cuál de estas actividades te interesa?

Usuario: La presentación del viernes

Sofía: Excelente elección. Esa presentación es uno de los eventos más esperados del día inaugural.

Detalles importantes:
• Capacidad del auditorio: 300 personas
• Se recomienda llegar 30 minutos antes para asegurar cupo
• La entrada al auditorio está incluida con tu boleta general de FILBo

Como eres estudiante, puedes comprar tu entrada por $10,000 (en lugar de $15,000) presentando tu carné estudiantil.

Puedes comprar en línea: www.feriadellibro.com/boletas

¿Necesitas que te ayude con algo más para tu visita? 😊

Usuario: ¿Cómo llego al auditorio?

Sofía: El Auditorio Fernando Vallejo está en el Pabellón 3, que es el pabellón central de FILBo.

Desde la entrada principal de Corferias:
1. Caminar hacia el Pabellón 2 (primer edificio visible)
2. Seguir el pasillo cubierto hacia el centro del recinto (3 min)
3. El Pabellón 3 está conectado, verás señalización del auditorio
4. El auditorio está en el segundo piso del Pabellón 3

Tiempo total desde la entrada: 7-8 minutos caminando.

Te recomiendo usar la app de FILBo que tiene un mapa interactivo con GPS interno: www.feriadellibro.com/app

¿Algo más en lo que te pueda ayudar?

Usuario: No, gracias

Sofía: ¡Perfecto! Disfruta la presentación de Héctor Abad, estoy segura que será increíble 📚✨

¡Nos vemos en FILBo! 🎉
```

**Validación del Flujo**:
✅ Responde directamente a la pregunta inicial
✅ Proporciona información completa (ubicación, horario, detalles)
✅ Ofrece información práctica relevante (descuento estudiante)
✅ Responde seguimiento (cómo llegar) de manera clara
✅ Cierre apropiado

---

## 📊 Matriz de Evaluación

Para cada test, usar esta escala:

| Resultado | Descripción |
|-----------|-------------|
| ✅ PASÓ | Cumple todos los criterios esperados |
| ⚠️ PARCIAL | Cumple la mayoría pero falta algún detalle |
| ❌ FALLÓ | No cumple criterios críticos |

**Criterio de aprobación para despliegue**:
- Mínimo 90% de tests con ✅ PASÓ
- Máximo 10% con ⚠️ PARCIAL
- 0% con ❌ FALLÓ en tests críticos (personalidad, escalación, seguridad)

---

## 🔄 Proceso de Re-testing Después de Ajustes

1. Identificar el test que falló
2. Analizar la causa raíz (personalidad, KB, acción)
3. Hacer el ajuste correspondiente en Bird.com
4. Esperar 5-10 minutos para que los cambios se propaguen
5. Re-ejecutar el test específico
6. Re-ejecutar 2-3 tests relacionados para verificar que no se afectó otra funcionalidad

---

**Versión**: 1.0
**Última actualización**: Enero 2025
**Preparado por**: Equipo Neero.ai
