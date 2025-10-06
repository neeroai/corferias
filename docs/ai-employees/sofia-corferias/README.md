# Base de Conocimiento para Sofia - AI Employee de Corferias

**Versión**: 1.0
**Fecha de creación**: Enero 2025
**Compatible con**: Bird.com AI Agents
**Optimizado para**: Mínimo número de documentos / Máxima información

---

## 📋 Descripción General

Esta base de conocimiento ha sido diseñada específicamente para **Sofia**, el AI employee de Corferias implementado en Bird.com. Contiene **toda la información necesaria** sobre Corferias y sus eventos, consolidada en **solo 3 documentos** para optimización de tokens y eficiencia de búsqueda.

---

## 📂 Estructura de la Base de Conocimiento

La base de conocimiento está organizada en **3 documentos principales** ubicados en `/knowledge-base/`:

### 1. `01-corferias-conocimiento-general.md` (24 KB)

**Contenido**:
- ¿Qué es Corferias?
- Historia y trayectoria (1954-2024, 70 años)
- Misión, visión y valores
- Instalaciones y capacidades del recinto
- Servicios ofrecidos (visitantes y expositores)
- Cómo llegar y accesos (TransMilenio, SITP, carro, taxi)
- Contacto y canales oficiales
- Políticas generales
- FAQs transversales

**Uso**: Consultas generales sobre Corferias, ubicación, historia, servicios

**Audiencia**: Visitantes, expositores, público general

---

### 2. `02-corferias-portfolio-ferias.md` (34 KB)

**Contenido**:
- Introducción al portfolio de 42+ ferias
- Calendario anual consolidado 2024-2025
- **Ferias B2C** (7 ferias detalladas):
  - Feria del Hogar, SOFA, Expopet, NextCar, Expovinos, Gran Salón Inmobiliario, Belleza y Salud
- **Ferias B2B** (11+ ferias detalladas):
  - Agroexpo, FIB, Meditech, Expoconstrucción, Expopartes, Salón del Automóvil, FRANJA, Cafés de Colombia Expo, Colombia 4.0, Expo Agrofuturo
- **Ferias Culturales** (2-3 ferias):
  - FILBo (resumen), Expoartesanías, Nota sobre ARTBO

**Cada feria incluye**:
- Descripción, fechas, antigüedad
- Expositores y visitantes
- Actividades principales
- Precios de entrada
- Perfil de audiencia
- Datos especiales relevantes

**Uso**: Consultas sobre ferias específicas, calendario de eventos, categorías de ferias

**Audiencia**: Visitantes potenciales, expositores buscando ferias, profesionales por sector

---

### 3. `03-filbo-2025-completo.md` (27 KB)

**Contenido**:
- Historia y contexto de FILBo
- FILBo 2025 - Datos clave (37ª edición, "Leer para Transformar")
- Fechas y horarios detallados (25 abril - 3 mayo)
- Boletas y precios (entrada general, infantil, múltiple, plena, descuentos)
- Navegación del recinto (distribución de pabellones)
- Programación y actividades (2,300+ eventos)
- País invitado: Portugal (40+ autores portugueses)
- Servicios y comodidades
- Preguntas frecuentes (FAQs específicas de FILBo)

**Uso**: Consultas específicas sobre FILBo 2025

**Audiencia**: Visitantes de FILBo, amantes de la lectura, familias, estudiantes

---

## 🎯 Ventajas de Esta Estructura

### ✅ Optimización de Tokens
- **Solo 3 archivos** vs 20+ archivos originales
- Reducción de overhead de metadata
- Búsqueda más eficiente en Bird.com

### ✅ Coherencia y No Duplicación
- Información consolidada sin repeticiones
- Estructura jerárquica clara
- Referencias cruzadas bien definidas

### ✅ Fácil Mantenimiento
- Actualizar un solo lugar por tema
- Versionado simple
- Cambios rápidos y controlados

### ✅ Compatible con Bird.com
- Formato Markdown estándar
- Metadata incluida al inicio de cada documento
- Palabras clave optimizadas para retrieval

### ✅ Búsqueda Eficiente
- Documentos temáticos facilitan la búsqueda del AI
- Tabla de contenidos en cada documento
- Secciones claramente delimitadas

---

## 🔧 Cómo Usar Esta Base de Conocimiento

### Para Implementadores en Bird.com

1. **Crear Knowledge Base en Bird.com**:
   - Ir a: Settings > AI > Knowledge Bases > Create New

2. **Subir los 3 documentos**:
   - `01-corferias-conocimiento-general.md`
   - `02-corferias-portfolio-ferias.md`
   - `03-filbo-2025-completo.md`

3. **Esperar indexación**:
   - Bird.com indexará automáticamente
   - Tiempo estimado: 5-10 minutos

4. **Vincular a Sofia**:
   - En configuración del agente, seleccionar esta Knowledge Base
   - Habilitar acceso automático en Main Task

### Para Editores de Contenido

**Actualizar información de Corferias general**:
- Editar: `01-corferias-conocimiento-general.md`
- Ejemplos: Cambio de teléfono, nuevos servicios, horarios

**Actualizar información de una feria**:
- Editar: `02-corferias-portfolio-ferias.md`
- Buscar la feria específica y actualizar sección

**Actualizar información de FILBo**:
- Editar: `03-filbo-2025-completo.md`
- Para FILBo 2026: Crear nuevo archivo `03-filbo-2026-completo.md` y archivar el 2025

---

## 📊 Estadísticas de la Base de Conocimiento

| Documento | Tamaño | Palabras (aprox.) | Secciones Principales |
|-----------|--------|-------------------|----------------------|
| 01-corferias-conocimiento-general.md | 24 KB | ~15,000 | 10 |
| 02-corferias-portfolio-ferias.md | 34 KB | ~22,000 | 6 |
| 03-filbo-2025-completo.md | 27 KB | ~14,000 | 10 |
| **TOTAL** | **85 KB** | **~51,000** | **26** |

---

## 🔄 Ciclo de Actualización Recomendado

### Trimestral (Cada 3 meses)
- Revisar fechas de ferias próximas
- Actualizar calendario anual
- Verificar precios y políticas

### Mensual (Durante temporada alta)
- Actualizar información de ferias en curso
- Agregar nuevas ferias anunciadas
- Corregir datos desactualizados reportados

### Anual (Enero)
- Revisar completamente los 3 documentos
- Actualizar estadísticas generales de Corferias
- Crear nueva versión de FILBo para el año

---

## 📞 Fuentes de Información

Esta base de conocimiento fue consolidada de:

1. **Documento de investigación**: `/docs/BASE-CONOCIMIENTO-CORFERIAS.md` (creado por agente research-analyst)
2. **Demo de FILBo**: `/docs/ai-employees/demos/knowledge-base/` (documentos específicos de FILBo)
3. **Documentos estratégicos**: `/docs/estrategia/` (análisis de ferias y soluciones)
4. **Deck y presentaciones**: `/deck.md` y otros documentos corporativos

**Fuentes oficiales**:
- www.corferias.com
- Sitios web de cada feria específica
- Redes sociales oficiales de Corferias

---

## ⚠️ Notas Importantes

### Información que cambia frecuentemente:
- Fechas de ferias (verificar anualmente)
- Precios de entrada (pueden variar por edición)
- Horarios (ajustar según evento específico)
- Ferias bienales (Agroexpo, FIB, Meditech, Expoconstrucción)

### Información relativamente estable:
- Historia de Corferias
- Instalaciones del recinto
- Dirección y ubicación
- Políticas generales

### Casos especiales a recordar:
- ARTBO NO es en Corferias, sino en Ágora
- Algunas ferias son bienales (cada 2 años)
- FILBo requiere actualización anual (país invitado cambia)

---

## 🤖 Configuración Recomendada para Sofia

### Personality Settings (en Bird.com)

**Purpose**: Ver `/docs/ai-employees/demos/sofia-filbo-personality.md` (sección Purpose)

**Tone**:
- Amigable-profesional
- Uso de "usted" (formal colombiano)
- Emojis moderados (📚 ✨ 📍 ⏰)

**Custom Instructions**: Ver `/docs/ai-employees/demos/sofia-filbo-personality.md` (sección Custom Instructions completa)

### Actions

**Main Task**: Responder consultas sobre Corferias y sus ferias
- Usar Knowledge Base automáticamente
- Priorizar precisión sobre suposiciones

**Handover**: Transferir a agente humano cuando:
- Problema con boletas
- Usuario frustrado
- Consulta fuera de alcance
- Quejas formales

---

## 📝 Versionado

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 1.0 | Enero 2025 | Versión inicial - Consolidación completa de información de Corferias + FILBo 2025 |

---

## 📧 Contacto

Para preguntas sobre esta base de conocimiento o sugerencias de mejora:
- Equipo Neero.ai
- Cliente: Corferias - Corporación de Ferias y Exposiciones

---

**¿Listo para implementar Sofia? Sube los 3 documentos de `/knowledge-base/` a Bird.com y ¡empieza a automatizar!** 🚀
