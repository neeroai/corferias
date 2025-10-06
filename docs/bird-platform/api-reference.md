# Bird Platform - API Reference

## 🔗 APIs REST

### **Autenticación**
- **OAuth 2.0**: Para aplicaciones web y móviles
- **API Keys**: Para integraciones server-to-server
- **Rate Limiting**: 1000 requests/minuto (plan básico)

```javascript
// Ejemplo de autenticación
const headers = {
  'Authorization': 'Bearer YOUR_ACCESS_TOKEN',
  'Content-Type': 'application/json'
}
```

### **Endpoints Principales**

#### **Contacts API**
```javascript
// Crear contacto
POST /contacts
{
  "firstName": "Juan",
  "lastName": "Pérez",
  "email": "juan@example.com",
  "phone": "+34612345678",
  "customAttributes": {
    "segment": "premium",
    "lastPurchase": "2024-01-15"
  }
}

// Obtener contacto
GET /contacts/{contactId}

// Actualizar contacto
PUT /contacts/{contactId}
{
  "customAttributes": {
    "segment": "vip"
  }
}
```

#### **Messages API**
```javascript
// Enviar mensaje de WhatsApp
POST /messages
{
  "to": "+34612345678",
  "type": "text",
  "content": {
    "text": "¡Hola! Tenemos una oferta especial para ti."
  },
  "channelId": "whatsapp_channel_id"
}

// Enviar mensaje con botones
POST /messages
{
  "to": "+34612345678",
  "type": "interactive",
  "content": {
    "type": "button",
    "body": {
      "text": "¿Te interesa nuestro nuevo producto?"
    },
    "action": {
      "buttons": [
        {
          "type": "reply",
          "reply": {
            "id": "yes",
            "title": "Sí, me interesa"
          }
        },
        {
          "type": "reply",
          "reply": {
            "id": "no",
            "title": "No, gracias"
          }
        }
      ]
    }
  }
}
```

#### **Campaigns API**
```javascript
// Crear campaña
POST /campaigns
{
  "name": "Campaña Black Friday",
  "type": "marketing",
  "channels": ["email", "sms", "whatsapp"],
  "audience": {
    "segmentId": "premium_customers"
  },
  "content": {
    "email": {
      "subject": "¡Black Friday ha llegado!",
      "template": "black_friday_template"
    },
    "sms": {
      "text": "Black Friday: 50% descuento. Código: BF50"
    },
    "whatsapp": {
      "templateName": "black_friday_wa",
      "parameters": ["50", "BF50"]
    }
  },
  "schedule": {
    "sendAt": "2024-11-29T10:00:00Z"
  }
}

// Obtener estadísticas de campaña
GET /campaigns/{campaignId}/stats
```

#### **AI Employees API**
```javascript
// Obtener configuración de AI Employee
GET /ai-employees/{employeeId}

// Actualizar knowledge base
PUT /ai-employees/{employeeId}/knowledge-base
{
  "documents": [
    {
      "title": "Política de devoluciones",
      "content": "Las devoluciones se aceptan dentro de 30 días...",
      "tags": ["policy", "returns"]
    }
  ]
}

// Entrenar AI Employee
POST /ai-employees/{employeeId}/train
{
  "conversations": [
    {
      "input": "¿Cuál es su política de devoluciones?",
      "output": "Aceptamos devoluciones dentro de 30 días de la compra..."
    }
  ]
}
```

### **Webhooks**

#### **Configuración de Webhooks**
```javascript
// Registrar webhook
POST /webhooks
{
  "url": "https://mi-servidor.com/webhook",
  "events": [
    "message.received",
    "message.delivered",
    "conversation.started",
    "ai.response.generated"
  ],
  "secret": "mi_secreto_webhook"
}
```

#### **Eventos de Webhook**
```javascript
// Ejemplo de evento message.received
{
  "event": "message.received",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "messageId": "msg_123456",
    "conversationId": "conv_789012",
    "from": "+34612345678",
    "to": "your_business_number",
    "type": "text",
    "content": {
      "text": "Hola, ¿tienen disponible el producto X?"
    },
    "channel": "whatsapp"
  }
}

// Ejemplo de evento ai.response.generated
{
  "event": "ai.response.generated",
  "timestamp": "2024-01-15T10:30:05Z",
  "data": {
    "conversationId": "conv_789012",
    "aiEmployeeId": "ai_emp_456",
    "query": "¿tienen disponible el producto X?",
    "response": "Sí, tenemos el producto X disponible. ¿Te gustaría ver más detalles?",
    "confidence": 0.95,
    "actions": [
      {
        "type": "search_product",
        "parameters": {
          "query": "producto X"
        }
      }
    ]
  }
}
```

### **SDKs Disponibles**

#### **JavaScript/Node.js**
```javascript
const Bird = require('@bird/api');

const client = new Bird({
  apiKey: 'your_api_key'
});

// Enviar mensaje
await client.messages.send({
  to: '+34612345678',
  type: 'text',
  content: { text: 'Hola desde Bird!' }
});

// Crear contacto
await client.contacts.create({
  firstName: 'María',
  email: 'maria@example.com'
});
```

#### **Python**
```python
from bird_api import BirdClient

client = BirdClient(api_key='your_api_key')

# Enviar mensaje
client.messages.send(
    to='+34612345678',
    type='text',
    content={'text': 'Hola desde Bird!'}
)

# Crear contacto
client.contacts.create(
    first_name='María',
    email='maria@example.com'
)
```

#### **PHP**
```php
<?php
use Bird\BirdClient;

$client = new BirdClient('your_api_key');

// Enviar mensaje
$client->messages->send([
    'to' => '+34612345678',
    'type' => 'text',
    'content' => ['text' => 'Hola desde Bird!']
]);

// Crear contacto
$client->contacts->create([
    'firstName' => 'María',
    'email' => 'maria@example.com'
]);
?>
```

### **Rate Limits**

```yaml
rate_limits:
  default:
    requests_per_minute: 1000
    burst_limit: 100

  messages:
    whatsapp: 80/second
    sms: 100/second
    email: 1000/second

  api_endpoints:
    contacts: 500/minute
    campaigns: 100/minute
    ai_employees: 200/minute
```

### **Error Handling**

```javascript
// Códigos de error comunes
const errorCodes = {
  400: "Bad Request - Parámetros inválidos",
  401: "Unauthorized - API key inválida",
  403: "Forbidden - Sin permisos",
  404: "Not Found - Recurso no encontrado",
  429: "Too Many Requests - Rate limit excedido",
  500: "Internal Server Error - Error del servidor"
}

// Ejemplo de manejo de errores
try {
  const response = await client.messages.send(messageData);
} catch (error) {
  if (error.status === 429) {
    // Esperar y reintentar
    await sleep(1000);
    return retry();
  } else if (error.status === 400) {
    // Validar parámetros
    console.error('Parámetros inválidos:', error.details);
  }
}
```

### **Testing y Sandbox**

```javascript
// Configurar entorno de testing
const client = new Bird({
  apiKey: 'test_api_key',
  baseUrl: 'https://sandbox-api.bird.com'
});

// Simular mensaje de WhatsApp
await client.testing.simulateMessage({
  from: '+34612345678',
  content: { text: 'Mensaje de prueba' },
  channel: 'whatsapp'
});
```