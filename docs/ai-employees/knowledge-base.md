# Base de Conocimiento - AI Employees en Bird.com

## ⚠️ Configuración Manual Únicamente

Esta guía detalla cómo crear y mantener la Base de Conocimiento (KB) para AI Agents en Bird.com exclusivamente a través de la interfaz de usuario. La KB es fundamental para que el agente proporcione respuestas precisas y relevantes. Referencia: [AI Agents – Bird Documentation](https://docs.bird.com/applications/ai-features/ai-agents).

## Acceso a la Base de Conocimiento

1. **Inicie sesión en el Dashboard de Bird.com**
2. **Navegue a**: `Settings > AI > Knowledge Base`
3. **Seleccione**: "Add New" o "Create Folder"

## Estructura Recomendada

### Jerarquía de Carpetas

Organice su conocimiento en carpetas y subcarpetas para una mejor gestión y recuperación por parte del AI:

**Carpetas Principales**:
- **Información-Empresa**: Datos generales de la empresa
- **Productos-Servicios**: Catálogo y características
- **Políticas**: Términos, condiciones, devoluciones
- **Preguntas-Frecuentes**: FAQs organizadas por tema
- **Guías-Tutoriales**: Procedimientos y tutoriales
- **Respuestas-Conversacionales**: Plantillas de respuesta

**Subcarpetas Recomendadas**:
- **Productos-Servicios**:
  - Características
  - Precios
  - Disponibilidad
  - Especificaciones
- **Políticas**:
  - Devoluciones
  - Garantías
  - Términos de servicio
  - Privacidad

### Principios de Organización

- **Granularidad**: Un tema específico por archivo
- **Especificidad**: La información debe ser detallada y precisa
- **Actualización**: Mantenga el contenido siempre al día
- **Relevancia**: Enfóquese en las necesidades y preguntas más frecuentes de sus usuarios
- **Consistencia**: Utilice un formato y estilo uniformes en todos los documentos

## Formato de Documentos

### Creación y Edición de Contenido

1. **Seleccione una carpeta** y haga clic en "Add New" para crear un nuevo documento
2. **Utilice el editor de texto** en la interfaz de Bird.com para ingresar su contenido
3. **Formato Markdown**: Aunque es una UI, el contenido se beneficia de una estructura clara similar a Markdown para que el AI lo interprete mejor

### Template Estándar Sugerido

Para cada documento, considere incluir los siguientes elementos para optimizar la recuperación por parte del AI:

#### Metadata (Opcional pero Recomendado)
- **Tipo**: FAQ, Política, Guía, Respuesta
- **Categoría**: La categoría principal a la que pertenece el documento
- **Tags**: Palabras clave relevantes para el documento (ej., `[devoluciones, cambios, reembolsos]`)
- **Última Actualización**: Fecha en formato `YYYY-MM-DD`
- **Prioridad**: Alta, Media, Baja (para indicar importancia)
- **Frecuencia de Uso**: Alta, Media, Baja (para indicar qué tan común es la consulta)

#### Sección Principal
- **Título Principal (H1)**: Claro y conciso
- **Subsecciones (H2, H3)**: Para organizar la información
- **Pregunta Clave**: Formule la pregunta que este documento responde
- **Respuesta**: Proporcione una respuesta clara y concisa, idealmente en 2-3 líneas
- **Listas**: Use listas para pasos o detalles específicos

#### Información Adicional
- **Notas importantes**: Notas importantes o contexto extra
- **Casos Especiales**:
  - `Si el cliente pregunta X`: Indique cómo debe responder el AI
  - `Si la situación es Z`: Indique cuándo escalar a un humano
- **Palabras Clave**: Una lista de palabras y frases que podrían activar este documento

### Ejemplo Práctico - Política de Devoluciones

**Título**: `Política de Devoluciones y Cambios`

**Metadata**: 
- Tipo: `Política`
- Categoría: `Servicio al Cliente`
- Tags: `[devoluciones, cambios, reembolsos]`
- Última Actualización: `2024-01-15`
- Prioridad: `Alta`

**Contenido**:
- **Tiempo Límite**: "Tienes 30 días calendario desde la fecha de recepción para solicitar una devolución."
- **Condiciones del Producto**: Listar requisitos (nuevo, empaque original, accesorios, factura)
- **Proceso de Devolución**: Pasos numerados (Solicitud, Autorización, Empaque, Envío, Inspección, Reembolso)
- **Casos Especiales**: `Si el producto llegó dañado`: "Devolución inmediata sin costo."
- **Respuestas Conversacionales**: Ejemplos de cómo el AI debe responder a preguntas comunes sobre el tema
- **Palabras Clave**: `devolución, devolver, regresar, cambio, reembolso, garantía`

## Optimización para AI

### Estructura de Respuestas

- **Respuestas Directas**: Formule las respuestas de manera que el AI pueda extraer la información clave rápidamente. Use el formato **Pregunta**: ¿X? **Respuesta**: Y.
- **Contexto Situacional**: Incluya instrucciones como `Si el cliente pregunta por descuentos`: Mencionar promoción actual.
- **Escalación Clara**: Defina cuándo el AI debe escalar, por ejemplo: `Escalar si`: El cliente solicita reembolso mayor a $5,000 MXN.

### Palabras Clave Estratégicas

- Asegúrese de que cada documento tenga una sección de "Palabras Clave" relevante
- Incluya sinónimos, términos relacionados y frases comunes que los usuarios podrían usar
- Considere palabras clave de intención (compra, soporte), emoción (frustración, urgencia) y producto

## Tipos de Contenido por Categoría

### Información de Empresa
**Objetivo**: Proporcionar información general sobre la empresa
**Contenido Típico**:
- Historia de la empresa
- Misión y valores
- Ubicaciones y horarios
- Información de contacto
- Certificaciones y premios

**Formato Recomendado**:
- Título: "Acerca de [Nombre de la Empresa]"
- Secciones: Historia, Misión, Valores, Ubicaciones
- Palabras clave: empresa, historia, misión, valores, ubicación

### Productos y Servicios
**Objetivo**: Proporcionar información detallada sobre productos y servicios
**Contenido Típico**:
- Características y especificaciones
- Precios y promociones
- Disponibilidad y stock
- Comparaciones entre productos
- Guías de uso

**Formato Recomendado**:
- Título: "[Nombre del Producto] - Información Completa"
- Secciones: Características, Precios, Disponibilidad, Uso
- Palabras clave: producto, precio, características, disponibilidad

### Políticas y Términos
**Objetivo**: Explicar políticas, términos y condiciones
**Contenido Típico**:
- Política de devoluciones
- Términos de servicio
- Política de privacidad
- Garantías y soporte
- Términos de pago

**Formato Recomendado**:
- Título: "Política de [Tema]"
- Secciones: Condiciones, Proceso, Excepciones
- Palabras clave: política, términos, condiciones, garantía

### Preguntas Frecuentes
**Objetivo**: Responder preguntas comunes de manera rápida
**Contenido Típico**:
- Preguntas sobre productos
- Preguntas sobre servicios
- Preguntas sobre políticas
- Preguntas técnicas
- Preguntas de soporte

**Formato Recomendado**:
- Título: "FAQ - [Tema]"
- Formato: Pregunta y Respuesta
- Palabras clave: pregunta, respuesta, FAQ, frecuente

### Guías y Tutoriales
**Objetivo**: Proporcionar instrucciones paso a paso
**Contenido Típico**:
- Guías de instalación
- Tutoriales de uso
- Procedimientos
- Mejores prácticas
- Solución de problemas

**Formato Recomendado**:
- Título: "Guía de [Proceso]"
- Secciones: Pasos numerados, Notas importantes, Solución de problemas
- Palabras clave: guía, tutorial, paso, procedimiento

## Mantenimiento de la Base de Conocimiento

### Monitoreo Continuo

- **Revisiones Periódicas**: Establezca un calendario para revisar y actualizar los documentos, especialmente aquellos con alta prioridad o frecuencia de uso
- **Feedback del AI**: Utilice los reportes de rendimiento del AI para identificar áreas donde la base de conocimiento podría ser deficiente o desactualizada

### Proceso de Actualización

- **Edición en UI**: Realice todas las actualizaciones directamente en el editor de la Base de Conocimiento de Bird.com
- **Validación**: Después de cada actualización importante, realice pruebas para asegurar que el AI sigue respondiendo correctamente

### Frecuencia de Actualización

**Alta Frecuencia (Semanal)**:
- Precios y promociones
- Disponibilidad de productos
- Políticas de devolución
- Información de contacto

**Media Frecuencia (Mensual)**:
- Características de productos
- Procedimientos internos
- FAQs generales
- Información de la empresa

**Baja Frecuencia (Trimestral)**:
- Historia de la empresa
- Términos de servicio
- Políticas de privacidad
- Información legal

## Validación Funcional

### Pruebas de Búsqueda

- **Términos de Usuario**: Pruebe búsquedas con términos que los usuarios realmente usarían
- **Sinónimos**: Verifique que el AI encuentre información usando diferentes palabras
- **Errores Comunes**: Pruebe con errores de ortografía y variaciones de términos
- **Contexto**: Asegúrese de que el AI proporcione respuestas contextualmente apropiadas

### Simulación de Conversaciones

- **Escenarios Reales**: Simule conversaciones típicas de usuarios
- **Preguntas Complejas**: Pruebe con preguntas que requieren información de múltiples documentos
- **Casos Edge**: Pruebe con situaciones inusuales o excepcionales
- **Escalación**: Verifique que el AI sepa cuándo escalar apropiadamente

## Seguridad y Límites

### Protección de Datos

- **Información Personal**: Evite incluir información personal identificable (PII)
- **Datos Sensibles**: No incluya datos de tarjetas de crédito, contraseñas, o información financiera
- **Información Confidencial**: Mantenga información confidencial de la empresa fuera de la KB pública

### Límites de Contenido

- **Consejos Médicos**: En industrias de salud, evite dar consejos médicos específicos
- **Asesoría Legal**: Evite proporcionar asesoría legal específica
- **Información Financiera**: Sea cuidadoso con información financiera sensible
- **Políticas Internas**: No exponga políticas internas que no sean relevantes para clientes

## Checklist de Calidad

### Antes de Publicar

- [ ] El título es claro y descriptivo
- [ ] La información está actualizada
- [ ] Las respuestas son concisas (1-3 líneas para FAQs)
- [ ] Los pasos están numerados (4-6 pasos máximo)
- [ ] Las palabras clave son relevantes (5-15 términos)
- [ ] No hay información personal identificable
- [ ] El documento está en la carpeta correcta
- [ ] Se han incluido casos especiales y reglas de escalación

### Revisión Periódica

- [ ] Revisar documentos de alta prioridad mensualmente
- [ ] Actualizar precios y promociones semanalmente
- [ ] Verificar que los enlaces sigan funcionando
- [ ] Eliminar información obsoleta
- [ ] Agregar nuevas preguntas frecuentes basadas en feedback

## Métricas de Efectividad

### Indicadores de Calidad

- **Tasa de Recuperación**: Porcentaje de consultas que encuentran información relevante
- **Precisión de Respuestas**: Porcentaje de respuestas correctas
- **Satisfacción del Usuario**: Calificaciones de satisfacción con las respuestas
- **Tiempo de Búsqueda**: Tiempo promedio para encontrar información

### Análisis de Uso

- **Documentos Más Consultados**: Identificar qué información se busca más
- **Búsquedas Sin Resultados**: Identificar gaps en la KB
- **Patrones de Preguntas**: Identificar nuevos tipos de consultas
- **Feedback de Usuarios**: Recopilar feedback sobre la utilidad de la información

## Navegación Recomendada

- **Configuración General**: `configuration.md`
- **Personalidad**: `personality-setup.md`
- **Acciones**: `actions-setup-guide.md`
- **Canales**: `channels-setup-guide.md`
- **Mejores Prácticas**: `best-practices.md`
- **Pruebas y Despliegue**: `testing-and-deployment.md`

---

**Referencia**: Para más detalles sobre la configuración de AI Agents, consulte la documentación oficial de Bird.com: [AI Agents – Bird Documentation](https://docs.bird.com/applications/ai-features/ai-agents)
