# 💬 Flujos Conversacionales por Tipo de Evento

## 🎪 B2C - Feria del Hogar (Visitante Masivo)

```mermaid
graph TD
    START[👋 Inicio Conversación] --> WELCOME{🏠 Bienvenida Feria del Hogar}

    WELCOME --> FIRST_TIME{Primera vez en Feria del Hogar?}

    FIRST_TIME -->|Sí| ONBOARDING[📋 Onboarding: Qué buscas para tu hogar?]
    FIRST_TIME -->|No| RETURNING[🔄 Bienvenido de vuelta! Qué necesitas hoy?]

    ONBOARDING --> CATEGORY_SELECT{🏠 Selecciona categoría}
    RETURNING --> CATEGORY_SELECT

    CATEGORY_SELECT -->|Cocina| KITCHEN[🍳 Sección Cocinas - Pabellón A]
    CATEGORY_SELECT -->|Sala| LIVING[🛋️ Sección Salas - Pabellón B]
    CATEGORY_SELECT -->|Dormitorio| BEDROOM[🛏️ Sección Dormitorios - Pabellón C]
    CATEGORY_SELECT -->|Decoración| DECOR[🎨 Sección Decoración - Pabellón D]
    CATEGORY_SELECT -->|Jardín| GARDEN[🌱 Sección Jardín - Pabellón E]

    KITCHEN --> KITCHEN_OPTIONS{🍳 Qué tipo de cocina?}
    KITCHEN_OPTIONS -->|Integral| KITCHEN_INTEGRAL[📍 Stands A-15, A-23, A-31]
    KITCHEN_OPTIONS -->|Modular| KITCHEN_MODULAR[📍 Stands A-7, A-18, A-25]
    KITCHEN_OPTIONS -->|Electrodomésticos| KITCHEN_APPLIANCES[📍 Stands A-3, A-12, A-28]

    LIVING --> LIVING_OPTIONS{🛋️ Qué buscas para tu sala?}
    LIVING_OPTIONS -->|Sofás| SOFAS[📍 Stands B-5, B-14, B-22]
    LIVING_OPTIONS -->|Mesas| TABLES[📍 Stands B-8, B-17, B-26]
    LIVING_OPTIONS -->|Entretenimiento| ENTERTAINMENT[📍 Stands B-11, B-19, B-29]

    KITCHEN_INTEGRAL --> MAP[🗺️ Enviar mapa interactivo]
    KITCHEN_MODULAR --> MAP
    KITCHEN_APPLIANCES --> MAP
    SOFAS --> MAP
    TABLES --> MAP
    ENTERTAINMENT --> MAP

    MAP --> ADDITIONAL{Necesitas algo más?}

    ADDITIONAL -->|Cotización| QUOTE[💰 Agendar cotización personalizada]
    ADDITIONAL -->|Información| INFO[ℹ️ Más detalles del producto]
    ADDITIONAL -->|Ubicación| LOCATION[📍 Cómo llegar al stand]
    ADDITIONAL -->|Horarios| SCHEDULE[🕐 Horarios y disponibilidad]
    ADDITIONAL -->|No| SATISFACTION[⭐ Califica tu experiencia]

    QUOTE --> QUOTE_FORM[📋 Formulario: Nombre, teléfono, presupuesto]
    QUOTE_FORM --> QUOTE_CONFIRM[✅ Cotización agendada! Te contactarán en 24h]

    INFO --> PRODUCT_DETAILS[📄 Catálogo y especificaciones]
    PRODUCT_DETAILS --> ADDITIONAL

    LOCATION --> GPS_DIRECTIONS[🧭 Direcciones GPS + mapa del recinto]
    GPS_DIRECTIONS --> ADDITIONAL

    SCHEDULE --> TIMETABLE[📅 Horarios: 9am-7pm | Demos: 10am, 2pm, 5pm]
    TIMETABLE --> ADDITIONAL

    SATISFACTION --> RATING[🌟 1-5 estrellas + comentario opcional]
    RATING --> THANK_YOU[🙏 Gracias! Que disfrutes tu visita]

    QUOTE_CONFIRM --> FOLLOW_UP[📱 Follow-up post-evento en 7 días]
    THANK_YOU --> END[🔚 Fin conversación]
    FOLLOW_UP --> END

    style START fill:#e1f5fe
    style WELCOME fill:#e8f5e8
    style MAP fill:#fff3e0
    style SATISFACTION fill:#f3e5f5
```

## 🏭 B2B - Agroexpo (Visitante Profesional)

```mermaid
graph TD
    START[👋 Bienvenido a Agroexpo 2025] --> PROFILE{👨‍💼 Perfil de visitante}

    PROFILE -->|Agricultor| FARMER[🌾 Agricultor/Ganadero]
    PROFILE -->|Distribuidor| DISTRIBUTOR[🚛 Distribuidor/Comercializador]
    PROFILE -->|Inversor| INVESTOR[💰 Inversor/Comprador]
    PROFILE -->|Estudiante| STUDENT[🎓 Estudiante/Académico]

    FARMER --> FARM_TYPE{🌱 Tipo de cultivo/actividad}
    DISTRIBUTOR --> DISTRIB_INTEREST{📦 Qué productos distribuyes?}
    INVESTOR --> INVEST_FOCUS{💼 Sector de interés para inversión}
    STUDENT --> ACADEMIC_AREA{📚 Área de estudio}

    FARM_TYPE -->|Cultivos| CROPS[🌽 Tecnología agrícola - Pabellón 1]
    FARM_TYPE -->|Ganadería| LIVESTOCK[🐄 Ganadería y veterinaria - Pabellón 2]
    FARM_TYPE -->|Avicultura| POULTRY[🐔 Avicultura - Pabellón 3]
    FARM_TYPE -->|Acuicultura| AQUACULTURE[🐟 Acuicultura - Pabellón 4]

    DISTRIB_INTEREST -->|Insumos| INPUTS[🧪 Insumos agrícolas - Pabellón 5]
    DISTRIB_INTEREST -->|Maquinaria| MACHINERY[🚜 Maquinaria - Pabellón 6]
    DISTRIB_INTEREST -->|Alimentos| FOOD[🥛 Alimentos procesados - Pabellón 7]

    INVEST_FOCUS -->|Tecnología| AGTECH[💻 AgTech y startups - Pabellón 8]
    INVEST_FOCUS -->|Infraestructura| INFRASTRUCTURE[🏗️ Infraestructura - Pabellón 9]
    INVEST_FOCUS -->|Exportación| EXPORT[🌍 Exportación - Pabellón 10]

    ACADEMIC_AREA -->|Investigación| RESEARCH[🔬 Zona académica y research]
    ACADEMIC_AREA -->|Conferencias| CONFERENCES[🎤 Agenda de conferencias]

    CROPS --> LEAD_QUALIFY{🎯 Cualificación de lead}
    LIVESTOCK --> LEAD_QUALIFY
    POULTRY --> LEAD_QUALIFY
    INPUTS --> LEAD_QUALIFY
    MACHINERY --> LEAD_QUALIFY
    AGTECH --> LEAD_QUALIFY

    LEAD_QUALIFY --> COMPANY_SIZE{👥 Tamaño de operación}
    COMPANY_SIZE -->|Pequeño| SMALL[🏠 1-50 hectáreas/animales]
    COMPANY_SIZE -->|Mediano| MEDIUM[🏭 51-500 hectáreas/animales]
    COMPANY_SIZE -->|Grande| LARGE[🏢 500+ hectáreas/animales]

    SMALL --> BUDGET_SMALL{💰 Presupuesto disponible}
    MEDIUM --> BUDGET_MEDIUM{💰 Presupuesto disponible}
    LARGE --> BUDGET_ENTERPRISE{💰 Presupuesto disponible}

    BUDGET_SMALL --> RECOMMENDATIONS_SMALL[💡 Recomendaciones para pequeños productores]
    BUDGET_MEDIUM --> RECOMMENDATIONS_MEDIUM[💡 Recomendaciones para medianos productores]
    BUDGET_ENTERPRISE --> RECOMMENDATIONS_LARGE[💡 Soluciones enterprise]

    RECOMMENDATIONS_SMALL --> MEETING_SMALL[🤝 Agendar reunión con especialista]
    RECOMMENDATIONS_MEDIUM --> MEETING_MEDIUM[🤝 Agendar reunión con account manager]
    RECOMMENDATIONS_LARGE --> MEETING_ENTERPRISE[🤝 Agendar reunión con director comercial]

    MEETING_SMALL --> CALENDAR_SMALL[📅 Agenda disponible: Hoy 2pm, 4pm | Mañana 10am]
    MEETING_MEDIUM --> CALENDAR_MEDIUM[📅 Reuniones disponibles en sala VIP]
    MEETING_ENTERPRISE --> CALENDAR_ENTERPRISE[📅 Reunión ejecutiva - Suite empresarial]

    CALENDAR_SMALL --> CONFIRM_MEETING[✅ Reunión confirmada! Te esperamos]
    CALENDAR_MEDIUM --> CONFIRM_MEETING
    CALENDAR_ENTERPRISE --> CONFIRM_MEETING

    CONFIRM_MEETING --> LEAD_CAPTURED[📊 Lead capturado en CRM]
    LEAD_CAPTURED --> ADDITIONAL_SERVICES{Otros servicios?}

    ADDITIONAL_SERVICES -->|Financiamiento| FINANCING[💳 Opciones de financiamiento]
    ADDITIONAL_SERVICES -->|Capacitación| TRAINING[🎓 Programas de capacitación]
    ADDITIONAL_SERVICES -->|Networking| NETWORKING[🤝 Eventos de networking]
    ADDITIONAL_SERVICES -->|No| FOLLOW_UP_SCHEDULE[📱 Follow-up programado 48h]

    FINANCING --> FINANCE_INFO[ℹ️ Tasas preferenciales y requisitos]
    TRAINING --> TRAINING_CATALOG[📚 Catálogo de cursos disponibles]
    NETWORKING --> NETWORKING_EVENTS[🍷 Cocktail empresarial 6pm - Terraza]

    FINANCE_INFO --> FOLLOW_UP_SCHEDULE
    TRAINING_CATALOG --> FOLLOW_UP_SCHEDULE
    NETWORKING_EVENTS --> FOLLOW_UP_SCHEDULE

    FOLLOW_UP_SCHEDULE --> END[🔚 Fin conversación]

    style START fill:#e1f5fe
    style LEAD_QUALIFY fill:#f3e5f5
    style CONFIRM_MEETING fill:#e8f5e8
    style LEAD_CAPTURED fill:#fff3e0
```

## 📚 Cultural - FILBo (Visitante Cultural)

```mermaid
graph TD
    START[👋 Bienvenido a FILBo 2025] --> VISITOR_TYPE{📖 Tipo de visitante}

    VISITOR_TYPE -->|Lector casual| CASUAL[😊 Lector casual]
    VISITOR_TYPE -->|Estudiante| STUDENT[🎓 Estudiante/Académico]
    VISITOR_TYPE -->|Profesional| PROFESSIONAL[📚 Profesional del libro]
    VISITOR_TYPE -->|Familia| FAMILY[👨‍👩‍👧‍👦 Visita familiar]

    CASUAL --> INTERESTS{❤️ Géneros de interés}
    STUDENT --> ACADEMIC_NEEDS{📝 Área de estudio}
    PROFESSIONAL --> BUSINESS_TYPE{💼 Tipo de negocio}
    FAMILY --> FAMILY_AGES{👶 Edades de los niños}

    INTERESTS -->|Ficción| FICTION[📖 Literatura y ficción - Pabellón 1]
    INTERESTS -->|No ficción| NONFICTION[📚 Ensayo y biografías - Pabellón 2]
    INTERESTS -->|Autoayuda| SELFHELP[💪 Desarrollo personal - Pabellón 3]
    INTERESTS -->|Historia| HISTORY[🏛️ Historia y política - Pabellón 4]
    INTERESTS -->|Arte| ART[🎨 Arte y fotografía - Pabellón 5]

    ACADEMIC_NEEDS -->|Humanidades| HUMANITIES[📜 Literatura y filosofía]
    ACADEMIC_NEEDS -->|Ciencias| SCIENCES[🔬 Ciencias y tecnología]
    ACADEMIC_NEEDS -->|Sociales| SOCIAL[👥 Ciencias sociales]

    BUSINESS_TYPE -->|Librero| BOOKSTORE[📚 Libreros independientes]
    BUSINESS_TYPE -->|Editor| PUBLISHER[📝 Editores y agentes]
    BUSINESS_TYPE -->|Autor| AUTHOR[✍️ Autores y escritores]

    FAMILY_AGES -->|0-5 años| PRESCHOOL[🧸 Literatura infantil - Pabellón Niños]
    FAMILY_AGES -->|6-12 años| CHILDREN[📚 Literatura juvenil - Pabellón Niños]
    FAMILY_AGES -->|13+ años| TEENS[📖 Young Adult - Pabellón Jóvenes]

    FICTION --> RECOMMENDATIONS{📋 Recomendaciones personalizadas}
    NONFICTION --> RECOMMENDATIONS
    SELFHELP --> RECOMMENDATIONS
    HISTORY --> RECOMMENDATIONS
    ART --> RECOMMENDATIONS

    RECOMMENDATIONS --> AUTHORS_PRESENT{✍️ Autores presentes hoy}
    AUTHORS_PRESENT -->|Gabriel García Márquez tribute| GGM[🌹 Homenaje GGM - 2pm Auditorio Principal]
    AUTHORS_PRESENT -->|Laura Restrepo| RESTREPO[📖 Laura Restrepo - 4pm Sala Azul]
    AUTHORS_PRESENT -->|Santiago Gamboa| GAMBOA[✍️ Santiago Gamboa - 6pm Café Literario]

    GGM --> BOOK_SIGNING{✍️ Quieres agenda para firma?}
    RESTREPO --> BOOK_SIGNING
    GAMBOA --> BOOK_SIGNING

    BOOK_SIGNING -->|Sí| SIGNING_SCHEDULE[📅 Firma de libros - 7pm Stand B-15]
    BOOK_SIGNING -->|No| ACTIVITIES{🎭 Otras actividades}

    SIGNING_SCHEDULE --> REMINDER[⏰ Te recordaré 30 min antes]
    REMINDER --> ACTIVITIES

    ACTIVITIES -->|Talleres| WORKSHOPS[🎨 Talleres creativos - Zona Workshop]
    ACTIVITIES -->|Niños| KIDS_AREA[👶 Actividades infantiles - Pabellón Niños]
    ACTIVITIES -->|Música| MUSIC[🎵 Conciertos y recitales - Escenario Principal]
    ACTIVITIES -->|Gastronomía| FOOD[🍽️ Zona gastronómica - Plaza de comidas]

    WORKSHOPS --> WORKSHOP_LIST[📝 Taller de escritura 11am | Ilustración 3pm | Poesía 5pm]
    KIDS_AREA --> KIDS_SCHEDULE[🎪 Cuentacuentos 10am | Teatro 2pm | Pintura 4pm]
    MUSIC --> MUSIC_LINEUP[🎼 Concierto de cámara 1pm | Folk 5pm | Jazz 7pm]
    FOOD --> RESTAURANT_MAP[🍴 Mapa de restaurantes y food trucks]

    WORKSHOP_LIST --> BOOK_PURCHASE{📚 Quieres comprar libros?}
    KIDS_SCHEDULE --> BOOK_PURCHASE
    MUSIC_LINEUP --> BOOK_PURCHASE
    RESTAURANT_MAP --> BOOK_PURCHASE

    BOOK_PURCHASE -->|Sí| BOOKSTORE_FINDER[🏪 Librerías participantes y descuentos]
    BOOK_PURCHASE -->|No| NAVIGATION{🗺️ Necesitas orientación?}

    BOOKSTORE_FINDER --> DISCOUNTS[💰 15% descuento con código FILBO2025]
    DISCOUNTS --> PAYMENT_OPTIONS[💳 Pago: Efectivo, tarjetas, Nequi, Daviplata]
    PAYMENT_OPTIONS --> NAVIGATION

    NAVIGATION -->|Sí| MAP_INTERACTIVE[🗺️ Mapa interactivo del recinto]
    NAVIGATION -->|No| SATISFACTION[⭐ Cómo va tu experiencia?]

    MAP_INTERACTIVE --> ACCESSIBILITY[♿ Información de accesibilidad]
    ACCESSIBILITY --> SATISFACTION

    SATISFACTION --> RATING[🌟 Califica tu visita 1-5 estrellas]
    RATING --> NEWSLETTER{📧 Suscríbete al newsletter FILBo}

    NEWSLETTER -->|Sí| EMAIL_CAPTURE[📧 Déjanos tu email para novedades]
    NEWSLETTER -->|No| THANK_YOU[🙏 Gracias por visitarnos!]

    EMAIL_CAPTURE --> PREFERENCES[📚 Géneros de interés para recomendaciones]
    PREFERENCES --> THANK_YOU

    THANK_YOU --> POST_EVENT[📱 Follow-up con recomendaciones de libros]
    POST_EVENT --> END[🔚 Fin conversación]

    style START fill:#e1f5fe
    style RECOMMENDATIONS fill:#f3e5f5
    style BOOK_SIGNING fill:#e8f5e8
    style SATISFACTION fill:#fff3e0
```

## 🎪 Flujo General de Escalamiento

```mermaid
graph TD
    BOT_RESPONSE[🤖 Respuesta automática] --> USER_SATISFIED{😊 Usuario satisfecho?}

    USER_SATISFIED -->|Sí| CONTINUE_BOT[✅ Continuar con bot]
    USER_SATISFIED -->|No| ESCALATE_INTENT{🎯 Tipo de escalamiento}

    ESCALATE_INTENT -->|Consulta técnica| TECHNICAL[🔧 Especialista técnico]
    ESCALATE_INTENT -->|Consulta comercial| COMMERCIAL[💼 Asesor comercial]
    ESCALATE_INTENT -->|Queja/Reclamo| COMPLAINT[📞 Agente de atención]
    ESCALATE_INTENT -->|Emergencia| EMERGENCY[🚨 Seguridad/Emergencias]

    TECHNICAL --> TECH_QUEUE[⏳ Cola especialistas técnicos]
    COMMERCIAL --> SALES_QUEUE[⏳ Cola asesores comerciales]
    COMPLAINT --> SUPPORT_QUEUE[⏳ Cola atención al cliente]
    EMERGENCY --> IMMEDIATE[🚨 Transferencia inmediata]

    TECH_QUEUE --> TECH_AGENT[👨‍🔧 Especialista disponible]
    SALES_QUEUE --> SALES_AGENT[👨‍💼 Asesor disponible]
    SUPPORT_QUEUE --> SUPPORT_AGENT[👨‍💻 Agente de soporte]

    TECH_AGENT --> RESOLUTION[✅ Resolución especializada]
    SALES_AGENT --> NEGOTIATION[🤝 Negociación comercial]
    SUPPORT_AGENT --> COMPLAINT_RESOLUTION[📝 Resolución de queja]
    IMMEDIATE --> EMERGENCY_RESPONSE[🚑 Respuesta de emergencia]

    RESOLUTION --> SATISFACTION_CHECK[⭐ Verificación satisfacción]
    NEGOTIATION --> SATISFACTION_CHECK
    COMPLAINT_RESOLUTION --> SATISFACTION_CHECK
    EMERGENCY_RESPONSE --> INCIDENT_REPORT[📋 Reporte de incidente]

    SATISFACTION_CHECK --> FEEDBACK[📝 Retroalimentación para mejorar bot]
    INCIDENT_REPORT --> FEEDBACK

    FEEDBACK --> END[🔚 Fin conversación]
    CONTINUE_BOT --> END

    style BOT_RESPONSE fill:#e1f5fe
    style ESCALATE_INTENT fill:#fff3e0
    style IMMEDIATE fill:#ffcdd2
    style SATISFACTION_CHECK fill:#e8f5e8
```

## 📊 Métricas de Conversación

```mermaid
graph LR
    subgraph "Métricas de Entrada"
        SESSIONS[👥 Sesiones Iniciadas]
        USERS[👤 Usuarios Únicos]
        MESSAGES[💬 Mensajes Totales]
    end

    subgraph "Métricas de Engagement"
        RESOLUTION[✅ Tasa Resolución]
        SATISFACTION[⭐ Satisfacción]
        ESCALATION[📞 Tasa Escalamiento]
    end

    subgraph "Métricas de Conversión"
        LEADS[🎯 Leads Capturados]
        MEETINGS[🤝 Reuniones Agendadas]
        SALES[💰 Ventas Atribuidas]
    end

    subgraph "Métricas Operacionales"
        RESPONSE_TIME[⚡ Tiempo Respuesta]
        COMPLETION[📋 Tasa Completación]
        RETENTION[🔄 Retención]
    end

    SESSIONS --> RESOLUTION
    USERS --> SATISFACTION
    MESSAGES --> ESCALATION

    RESOLUTION --> LEADS
    SATISFACTION --> MEETINGS
    ESCALATION --> SALES

    LEADS --> RESPONSE_TIME
    MEETINGS --> COMPLETION
    SALES --> RETENTION

    style SESSIONS fill:#e1f5fe
    style RESOLUTION fill:#e8f5e8
    style LEADS fill:#f3e5f5
    style RESPONSE_TIME fill:#fff3e0
```

---

## 📋 Configuración de Intents y Entidades

### **Intents Principales por Evento**

#### **B2C (Feria del Hogar)**
- `event_info_home_fair`
- `navigation_help`
- `product_recommendation`
- `stand_location`
- `schedule_quote`
- `price_inquiry`

#### **B2B (Agroexpo)**
- `lead_qualification`
- `product_demo_request`
- `meeting_scheduling`
- `financing_options`
- `technical_specs`
- `partnership_inquiry`

#### **Cultural (FILBo)**
- `book_recommendation`
- `author_events`
- `book_signing`
- `workshop_registration`
- `navigation_cultural`
- `purchase_assistance`

### **Entidades Comunes**
- `@evento` (FILBo, Agroexpo, Feria_del_Hogar)
- `@categoria` (cocina, sala, jardín, literatura, ficción)
- `@ubicacion` (pabellón, stand, sala, auditorio)
- `@horario` (mañana, tarde, fecha específica)
- `@presupuesto` (bajo, medio, alto, rango específico)

---

*Flujos conversacionales actualizados: Septiembre 2024*
*Optimizados para Corferias + Neero.ai*