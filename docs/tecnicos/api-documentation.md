# 🔌 API Documentation - Neero.ai para Corferias

## 📋 Documentación Técnica Completa

### **Base URL**
```
Production: https://api.neero.ai/v1
Staging: https://staging-api.neero.ai/v1
Development: https://dev-api.neero.ai/v1
```

### **Autenticación**
```http
Authorization: Bearer {API_TOKEN}
Content-Type: application/json
X-Client-ID: corferias
X-API-Version: 1.0
```

---

## 🎯 Core APIs - Gestión de Conversaciones

### **1. Iniciar Conversación**

```http
POST /conversations
```

**Request Body:**
```json
{
  "phone_number": "+573001234567",
  "event_id": "filbo-2025",
  "user_profile": {
    "name": "María García",
    "email": "maria@email.com",
    "visitor_type": "casual_reader",
    "preferences": ["ficcion", "historia"]
  },
  "context": {
    "entry_point": "qr_code",
    "location": "pabellon_1",
    "timestamp": "2025-04-15T10:30:00Z"
  }
}
```

**Response:**
```json
{
  "conversation_id": "conv_abc123def456",
  "status": "active",
  "agent": {
    "id": "agent_filbo_cultural",
    "name": "Asistente Cultural FILBo",
    "specialization": "literatura_eventos"
  },
  "welcome_message": {
    "text": "¡Hola María! Soy tu guía personal para FILBo 2025 📚",
    "quick_replies": [
      "Busco autores específicos",
      "Quiero agenda personalizada",
      "Información general"
    ]
  },
  "created_at": "2025-04-15T10:30:01Z"
}
```

### **2. Enviar Mensaje**

```http
POST /conversations/{conversation_id}/messages
```

**Request Body:**
```json
{
  "message": {
    "type": "text",
    "content": "Hola, busco libros de Gabriel García Márquez"
  },
  "sender": {
    "type": "user",
    "phone": "+573001234567"
  },
  "metadata": {
    "timestamp": "2025-04-15T10:31:00Z",
    "location": "pabellon_1"
  }
}
```

**Response:**
```json
{
  "message_id": "msg_xyz789abc123",
  "conversation_id": "conv_abc123def456",
  "response": {
    "type": "rich_message",
    "content": {
      "text": "¡Excelente elección! Tenemos varios eventos sobre García Márquez:",
      "attachments": [
        {
          "type": "card",
          "title": "Homenaje a GGM",
          "subtitle": "Hoy 2:00 PM - Auditorio Principal",
          "image_url": "https://cdn.neero.ai/events/ggm-tribute.jpg",
          "buttons": [
            {
              "type": "postback",
              "title": "Más información",
              "payload": "event_details_ggm_tribute"
            },
            {
              "type": "postback",
              "title": "Agendar recordatorio",
              "payload": "reminder_ggm_tribute"
            }
          ]
        }
      ]
    },
    "quick_replies": [
      "Ver otros autores",
      "Buscar libros específicos",
      "Agenda completa del día"
    ]
  },
  "processing_time_ms": 1247,
  "confidence_score": 0.94
}
```

### **3. Obtener Historial de Conversación**

```http
GET /conversations/{conversation_id}/history
```

**Query Parameters:**
```
limit=50          # Máximo 100
offset=0          # Para paginación
include_metadata=true
format=chronological
```

**Response:**
```json
{
  "conversation_id": "conv_abc123def456",
  "messages": [
    {
      "id": "msg_001",
      "type": "system",
      "content": "Conversación iniciada",
      "timestamp": "2025-04-15T10:30:01Z"
    },
    {
      "id": "msg_002",
      "type": "agent",
      "content": "¡Hola María! Soy tu guía personal para FILBo 2025 📚",
      "timestamp": "2025-04-15T10:30:02Z"
    },
    {
      "id": "msg_003",
      "type": "user",
      "content": "Hola, busco libros de Gabriel García Márquez",
      "timestamp": "2025-04-15T10:31:00Z"
    }
  ],
  "metadata": {
    "total_messages": 15,
    "duration_seconds": 342,
    "user_satisfaction": 4.8,
    "resolution_status": "resolved"
  },
  "pagination": {
    "current_page": 1,
    "total_pages": 1,
    "has_more": false
  }
}
```

---

## 🎪 Event Management APIs

### **4. Obtener Información de Evento**

```http
GET /events/{event_id}
```

**Response:**
```json
{
  "event": {
    "id": "filbo-2025",
    "name": "Feria Internacional del Libro de Bogotá 2025",
    "type": "cultural",
    "status": "active",
    "dates": {
      "start": "2025-04-15",
      "end": "2025-04-28"
    },
    "location": {
      "venue": "Corferias Bogotá",
      "address": "Carrera 40 # 22C-67, Bogotá",
      "coordinates": {
        "lat": 4.6533,
        "lng": -74.1234
      }
    },
    "pavilions": [
      {
        "id": "pabellon_1",
        "name": "Literatura Colombiana",
        "stands": 45,
        "categories": ["ficcion", "poesia", "ensayo"]
      },
      {
        "id": "pabellon_ninos",
        "name": "Literatura Infantil",
        "stands": 25,
        "categories": ["infantil", "juvenil", "educativo"]
      }
    ],
    "featured_authors": [
      {
        "name": "Laura Restrepo",
        "events": [
          {
            "title": "Presentación 'Nuevos Horizontes'",
            "datetime": "2025-04-15T15:00:00Z",
            "location": "Sala Azul"
          }
        ]
      }
    ],
    "statistics": {
      "expected_visitors": 600000,
      "participating_countries": 23,
      "exhibitors": 450
    }
  }
}
```

### **5. Listar Actividades**

```http
GET /events/{event_id}/activities
```

**Query Parameters:**
```
date=2025-04-15    # Filtrar por fecha
category=literatura # Filtrar por categoría
pavilion=pabellon_1 # Filtrar por pabellón
time_from=10:00    # Hora inicio
time_to=18:00      # Hora fin
```

**Response:**
```json
{
  "activities": [
    {
      "id": "activity_001",
      "title": "Presentación Laura Restrepo",
      "description": "Presentación del nuevo libro 'Nuevos Horizontes'",
      "category": "presentacion_autor",
      "datetime": {
        "start": "2025-04-15T15:00:00Z",
        "end": "2025-04-15T16:00:00Z"
      },
      "location": {
        "pavilion": "pabellon_1",
        "specific_location": "Sala Azul",
        "capacity": 200,
        "available_seats": 45
      },
      "author": {
        "name": "Laura Restrepo",
        "bio": "Escritora colombiana, Premio Alfaguara 2004",
        "photo_url": "https://cdn.neero.ai/authors/laura-restrepo.jpg"
      },
      "registration_required": true,
      "registration_url": "https://filbo.co/events/laura-restrepo",
      "tags": ["ficcion", "literatura_colombiana", "nuevos_lanzamientos"]
    }
  ],
  "total_count": 156,
  "filters_applied": {
    "date": "2025-04-15",
    "category": "literatura"
  }
}
```

---

## 🎯 Lead Management APIs

### **6. Capturar Lead**

```http
POST /leads
```

**Request Body:**
```json
{
  "conversation_id": "conv_abc123def456",
  "event_id": "feria-hogar-2025",
  "lead_data": {
    "personal_info": {
      "name": "Carlos Rodríguez",
      "email": "carlos@email.com",
      "phone": "+573001234567",
      "city": "Bogotá"
    },
    "interest": {
      "category": "cocinas",
      "specific_product": "cocina_integral",
      "budget_range": "8M-12M",
      "timeline": "este_mes"
    },
    "source": {
      "channel": "whatsapp",
      "campaign": "qr_stand_a15",
      "referrer": "stand_cocinas_xyz"
    }
  },
  "lead_score": 85,
  "assigned_to": {
    "exhibitor_id": "cocinas_xyz",
    "contact_person": "María González",
    "contact_method": "whatsapp_priority"
  }
}
```

**Response:**
```json
{
  "lead_id": "lead_789xyz456abc",
  "status": "captured",
  "score": 85,
  "qualification": "hot_lead",
  "next_actions": [
    {
      "action": "immediate_contact",
      "assignee": "cocinas_xyz",
      "due_date": "2025-04-15T12:00:00Z",
      "priority": "high"
    }
  ],
  "crm_integration": {
    "salesforce_id": "00356A00004C9ABC",
    "sync_status": "completed",
    "sync_timestamp": "2025-04-15T10:32:15Z"
  },
  "created_at": "2025-04-15T10:32:00Z"
}
```

### **7. Actualizar Lead**

```http
PUT /leads/{lead_id}
```

**Request Body:**
```json
{
  "status": "contacted",
  "interactions": [
    {
      "type": "phone_call",
      "timestamp": "2025-04-15T14:30:00Z",
      "duration_minutes": 15,
      "outcome": "quote_scheduled",
      "notes": "Cliente interesado, solicita cotización para apartamento 2 alcobas"
    }
  ],
  "qualification_update": {
    "score": 92,
    "stage": "quote_requested",
    "estimated_value": 9500000
  }
}
```

### **8. Obtener Analytics de Leads**

```http
GET /analytics/leads
```

**Query Parameters:**
```
event_id=feria-hogar-2025
date_from=2025-04-15
date_to=2025-04-15
group_by=hour
include_conversion=true
```

**Response:**
```json
{
  "summary": {
    "total_leads": 1456,
    "qualified_leads": 1024,
    "conversion_rate": 0.35,
    "average_score": 78.3,
    "revenue_attributed": 450000000
  },
  "breakdown_by_hour": [
    {
      "hour": "10:00",
      "leads_captured": 67,
      "avg_score": 82.1,
      "top_category": "cocinas"
    },
    {
      "hour": "11:00",
      "leads_captured": 89,
      "avg_score": 76.5,
      "top_category": "salas"
    }
  ],
  "conversion_funnel": {
    "conversation_started": 4200,
    "information_provided": 2800,
    "interest_expressed": 1800,
    "contact_captured": 1456,
    "quote_requested": 892,
    "purchase_completed": 312
  }
}
```

---

## 📊 Analytics & Reporting APIs

### **9. Métricas en Tiempo Real**

```http
GET /analytics/realtime
```

**Response:**
```json
{
  "timestamp": "2025-04-15T10:35:00Z",
  "active_conversations": 2847,
  "metrics": {
    "response_time": {
      "avg_seconds": 1.3,
      "p95_seconds": 2.1,
      "p99_seconds": 3.8
    },
    "satisfaction": {
      "average_rating": 4.7,
      "total_ratings": 1234,
      "distribution": {
        "5_stars": 856,
        "4_stars": 267,
        "3_stars": 89,
        "2_stars": 15,
        "1_star": 7
      }
    },
    "resolution": {
      "auto_resolved": 0.92,
      "escalated_to_human": 0.08,
      "average_turns": 6.2
    },
    "leads": {
      "captured_today": 1456,
      "conversion_rate": 0.35,
      "estimated_revenue": 450000000
    }
  },
  "top_intents": [
    {
      "intent": "product_information",
      "count": 856,
      "percentage": 30.1
    },
    {
      "intent": "schedule_quote",
      "count": 623,
      "percentage": 21.9
    },
    {
      "intent": "location_assistance",
      "count": 445,
      "percentage": 15.6
    }
  ]
}
```

### **10. Generar Reporte**

```http
POST /reports/generate
```

**Request Body:**
```json
{
  "report_type": "daily_summary",
  "event_id": "filbo-2025",
  "date_range": {
    "start": "2025-04-15",
    "end": "2025-04-15"
  },
  "format": "pdf",
  "sections": [
    "executive_summary",
    "conversation_metrics",
    "lead_analytics",
    "satisfaction_scores",
    "revenue_impact"
  ],
  "delivery": {
    "method": "email",
    "recipients": [
      "director@corferias.com",
      "marketing@corferias.com"
    ]
  }
}
```

**Response:**
```json
{
  "report_id": "rpt_daily_20250415_001",
  "status": "generating",
  "estimated_completion": "2025-04-15T10:40:00Z",
  "download_url": null,
  "delivery_status": "pending"
}
```

---

## 🔧 Configuration APIs

### **11. Configurar Agente**

```http
PUT /agents/{agent_id}/config
```

**Request Body:**
```json
{
  "agent_config": {
    "personality": {
      "tone": "friendly_professional",
      "formality_level": "casual",
      "emoji_usage": "moderate",
      "local_expressions": true
    },
    "capabilities": {
      "languages": ["es-CO", "en-US"],
      "max_conversation_turns": 50,
      "escalation_triggers": [
        "user_frustration",
        "complex_technical_query",
        "complaint_keywords"
      ]
    },
    "business_rules": {
      "working_hours": {
        "timezone": "America/Bogota",
        "monday_friday": "06:00-22:00",
        "weekend": "08:00-20:00"
      },
      "lead_qualification_threshold": 70,
      "auto_escalation_threshold": 3
    },
    "integrations": {
      "crm": {
        "provider": "salesforce",
        "sync_frequency": "real_time",
        "field_mapping": {
          "phone": "Phone",
          "email": "Email",
          "name": "FirstName LastName"
        }
      },
      "calendar": {
        "provider": "google_calendar",
        "calendar_id": "corferias-eventos@gmail.com"
      }
    }
  }
}
```

### **12. Webhook Configuration**

```http
POST /webhooks
```

**Request Body:**
```json
{
  "url": "https://crm.corferias.com/webhooks/neero",
  "events": [
    "conversation.started",
    "lead.captured",
    "escalation.triggered",
    "satisfaction.rated"
  ],
  "authentication": {
    "type": "bearer_token",
    "token": "webhook_token_abc123"
  },
  "retry_policy": {
    "max_retries": 3,
    "retry_delay_seconds": 30
  }
}
```

**Webhook Payload Example:**
```json
{
  "event": "lead.captured",
  "timestamp": "2025-04-15T10:32:00Z",
  "data": {
    "lead_id": "lead_789xyz456abc",
    "conversation_id": "conv_abc123def456",
    "event_id": "feria-hogar-2025",
    "lead_score": 85,
    "contact_info": {
      "name": "Carlos Rodríguez",
      "phone": "+573001234567",
      "email": "carlos@email.com"
    },
    "interest": {
      "category": "cocinas",
      "budget_range": "8M-12M"
    }
  },
  "signature": "sha256=abc123def456..."
}
```

---

## 🚨 Error Handling

### **Standard Error Response**

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "El campo 'phone_number' es requerido",
    "details": {
      "field": "phone_number",
      "received": null,
      "expected": "string in E.164 format"
    },
    "request_id": "req_abc123def456",
    "timestamp": "2025-04-15T10:30:00Z"
  }
}
```

### **Error Codes**

| Code | HTTP Status | Description |
|------|------------|-------------|
| `INVALID_REQUEST` | 400 | Parámetros de request inválidos |
| `UNAUTHORIZED` | 401 | Token de autenticación inválido |
| `FORBIDDEN` | 403 | Acceso denegado al recurso |
| `NOT_FOUND` | 404 | Recurso no encontrado |
| `RATE_LIMITED` | 429 | Límite de rate excedido |
| `INTERNAL_ERROR` | 500 | Error interno del servidor |
| `SERVICE_UNAVAILABLE` | 503 | Servicio temporalmente no disponible |

---

## 🔧 Rate Limiting

### **Límites por Plan**

| Plan | Requests/minute | Conversations/hour | Burst |
|------|-----------------|-------------------|-------|
| **Pilot** | 1,000 | 500 | 1,500 |
| **Expansion** | 5,000 | 2,000 | 7,500 |
| **Enterprise** | 15,000 | 10,000 | 25,000 |

### **Headers de Rate Limiting**

```http
X-RateLimit-Limit: 5000
X-RateLimit-Remaining: 4847
X-RateLimit-Reset: 1682347200
X-RateLimit-Burst: 7500
```

---

## 📚 SDKs y Bibliotecas

### **JavaScript/Node.js**

```javascript
npm install @neero/api-client

const NeeroClient = require('@neero/api-client');

const client = new NeeroClient({
  apiKey: 'your_api_key',
  clientId: 'corferias',
  environment: 'production'
});

// Iniciar conversación
const conversation = await client.conversations.create({
  phoneNumber: '+573001234567',
  eventId: 'filbo-2025',
  userProfile: {
    name: 'María García',
    visitorType: 'casual_reader'
  }
});

// Enviar mensaje
const response = await client.conversations.sendMessage(
  conversation.id,
  {
    type: 'text',
    content: 'Hola, busco libros de historia'
  }
);
```

### **Python**

```python
pip install neero-api

from neero_api import NeeroClient

client = NeeroClient(
    api_key='your_api_key',
    client_id='corferias',
    environment='production'
)

# Iniciar conversación
conversation = client.conversations.create(
    phone_number='+573001234567',
    event_id='filbo-2025',
    user_profile={
        'name': 'María García',
        'visitor_type': 'casual_reader'
    }
)

# Enviar mensaje
response = client.conversations.send_message(
    conversation.id,
    message={
        'type': 'text',
        'content': 'Hola, busco libros de historia'
    }
)
```

### **PHP**

```php
composer require neero/api-client

use Neero\ApiClient;

$client = new ApiClient([
    'api_key' => 'your_api_key',
    'client_id' => 'corferias',
    'environment' => 'production'
]);

// Iniciar conversación
$conversation = $client->conversations()->create([
    'phone_number' => '+573001234567',
    'event_id' => 'filbo-2025',
    'user_profile' => [
        'name' => 'María García',
        'visitor_type' => 'casual_reader'
    ]
]);
```

---

## 🔒 Seguridad

### **Autenticación API Keys**

```http
# Cada request debe incluir
Authorization: Bearer neero_sk_live_abc123def456...
X-Client-ID: corferias
```

### **Webhook Security**

```javascript
// Verificar signature del webhook
const crypto = require('crypto');

function verifyWebhookSignature(payload, signature, secret) {
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(payload)
    .digest('hex');

  return `sha256=${expectedSignature}` === signature;
}
```

### **IP Whitelisting**

```
Producción: 52.87.145.123, 54.210.156.89
Staging: 34.201.45.67
```

---

## 🔄 Versionado

### **Versiones Soportadas**

| Versión | Status | Deprecation | EOL |
|---------|--------|-------------|-----|
| **v1.0** | ✅ Actual | - | - |
| **v0.9** | ⚠️ Deprecated | 2025-06-01 | 2025-09-01 |

### **Breaking Changes v1.0**

- `user_profile.type` renombrado a `user_profile.visitor_type`
- `response.message` movido a `response.content.text`
- Rate limiting headers actualizados

---

*API Documentation v1.0*
*Última actualización: Septiembre 2024*