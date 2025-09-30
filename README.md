# 🤖 Google Wallet Loyalty – Control Total (Android)

Un sistema completo de programa de lealtad para **Google Wallet** en Android con control total de tu backend, base de datos y configuración. Diseñado para desplegarse en **Render**, **Railway**, **Fly.io** o VPS con Express.js y MySQL.

## 💰 Costos
- **Google Cloud**: Gratis hasta cierto límite de uso
- **Infraestructura**: Gratis con free tiers (Render + PlanetScale/Railway MySQL)
- **Firebase**: Gratis para push notifications básicas
- **Total**: $0 - $10 USD/mes (según uso)

## 🏗️ Arquitectura

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│ Android User    │    │   Express API    │    │     MySQL       │
│ Google Wallet   │◄──►│  (tu servidor)   │◄──►│   Database      │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                              │
                              ▼
                       ┌──────────────┐
                       │ Firebase FCM │
                       │Push Service  │
                       └──────────────┘
```

## 📂 Estructura del Proyecto

```
google-wallet-loyalty/
├── src/
│   ├── server.js        # API principal Express
│   ├── googlewallet.js  # Integración Google Wallet API
│   ├── fcm.js          # Firebase Cloud Messaging
│   └── db.js           # Conexión MySQL
├── assets/
│   └── README.md       # Guía de imágenes para passes
├── certs/
│   └── README.md       # Guía de certificados Google
├── schema.sql          # Esquema MySQL
├── .env.example        # Variables de entorno
└── package.json
```

## 🚀 Inicio Rápido

### 1. Instalar Dependencias
```bash
npm install
```

### 2. Configurar Base de Datos MySQL
**Opción A: Local**
```bash
# Instalar MySQL localmente
# Crear base de datos: google_wallet_loyalty
# Ejecutar schema.sql
```

**Opción B: Cloud (Recomendado)**
- [PlanetScale](https://planetscale.com) (gratis)
- [Railway MySQL](https://railway.app) (gratis)
- [Aiven MySQL](https://aiven.io) (gratis)

### 3. Configurar Google Cloud & Wallet

#### A. Crear Proyecto Google Cloud:
1. Ir a [Google Cloud Console](https://console.cloud.google.com)
2. Crear nuevo proyecto
3. Habilitar "Google Wallet API"
4. Crear Service Account con rol "Google Pay & Wallet Console"
5. Descargar JSON key → `certs/google-service-account.json`

#### B. Configurar Google Pay & Wallet:
1. Ir a [Google Pay & Wallet Console](https://pay.google.com/business/console)
2. Crear business profile
3. Copiar tu **Issuer ID** (ej: 3388000000000000000)

### 4. Configurar Firebase (Push Notifications)
1. [Firebase Console](https://console.firebase.google.com)
2. Crear proyecto (puede ser el mismo de Google Cloud)
3. Descargar service account key
4. Guardar como `certs/firebase-adminsdk.json`

### 5. Variables de Entorno
```bash
cp .env.example .env
# Editar .env con tus valores:
# - ISSUER_ID
# - MYSQL_HOST, MYSQL_USER, etc.
# - GOOGLE_APPLICATION_CREDENTIALS
```

### 6. Ejecutar Localmente
```bash
npm run dev
```

### 7. Probar
- Health: `http://localhost:3000/health`
- Crear pass: `http://localhost:3000/wallet-link/test123`
- **Nota**: Para Android necesitas HTTPS público

## 🌍 Despliegue en Producción

### Render (Recomendado)
1. Fork este repositorio
2. Crear Web Service en [Render](https://render.com)
3. Variables de entorno en Render:
   ```
   ISSUER_ID=3388000000000000000
   CLASS_ID=loyalty_class
   MYSQL_HOST=tu-mysql-host
   GOOGLE_APPLICATION_CREDENTIALS=./certs/google-service-account.json
   ```
4. Subir certificados de forma segura
5. Deploy automático

### PlanetScale + Render Stack
- **Base de datos**: PlanetScale (MySQL gratis)
- **Backend**: Render (gratis)
- **Push**: Firebase (gratis)
- **Total**: $0/mes

## 📱 API Endpoints

### Principal
- `GET /health` - Estado del servicio
- `GET /wallet-link/:customerId` - Generar enlace "Añadir a Google Wallet"
- `POST /purchase` - Procesar compra y sumar puntos
- `GET /customer/:customerId` - Info del cliente
- `POST /register-device` - Registrar token FCM para push

### Administración
- `POST /admin/adjust-points` - Ajustar puntos manualmente
- `GET /admin/passes` - Listar todos los passes
- `GET /admin/analytics` - Estadísticas del programa

## 🧪 Flujo de Uso

### 1. Generar Pass para Cliente
```bash
curl https://tu-app.com/wallet-link/cliente123
```
**Respuesta:**
```json
{
  "success": true,
  "saveUrl": "https://pay.google.com/gp/v/save/eyJ0eXAi...",
  "objectId": "3388000000000000000.cliente123-1640995200000",
  "points": 0,
  "tier": "Bronce"
}
```

### 2. Cliente Añade a Google Wallet
- Abrir `saveUrl` en navegador Android
- Google Wallet se abre automáticamente
- Pass se añade a la aplicación

### 3. Procesar Compra
```bash
curl -X POST https://tu-app.com/purchase \
  -H "Content-Type: application/json" \
  -d '{"customerId":"cliente123","amountCOP":25000}'
```

### 4. Actualización Automática
- Pass se actualiza en Google Wallet
- Push notification vía FCM
- Cambio de tier automático

## 🎯 Lógica de Negocio

### Sistema de Puntos
- **1 punto** por cada **$1,000 COP**
- Redondeo hacia abajo

### Niveles de Membresía
- **Bronce**: 0-999 puntos
- **Plata**: 1,000-4,999 puntos  
- **Oro**: 5,000+ puntos

### Integración con Android
- **Google Wallet nativo**: Sin app necesaria
- **Push notifications**: Firebase Cloud Messaging
- **Deep links**: Abrir directamente Google Wallet
- **Actualizaciones**: Tiempo real vía Google API

## 🔒 Seguridad

### En Producción:
- ✅ HTTPS obligatorio
- ✅ Service Account con permisos mínimos
- ✅ Rate limiting
- ✅ Validación de datos
- ✅ Logs de auditoría
- ❌ Nunca exponer private keys

### Buenas Prácticas:
```javascript
// ✅ Validación de entrada
if (!customerId || !Number.isInteger(amountCOP)) {
  return res.status(400).json({ error: 'Datos inválidos' });
}

// ✅ Manejo de errores
try {
  await updateLoyaltyObject(...);
} catch (error) {
  console.error('Error actualizando pass:', error);
  return res.status(500).json({ error: 'Error interno' });
}
```

## 📊 Ventajas vs Apple Wallet

| Aspecto | Google Wallet | Apple Wallet |
|---------|---------------|--------------|
| **Costo** | Gratis | $99/año |
| **Plataforma** | Android (70% mercado) | iOS (30% mercado) |
| **Integración** | APIs REST simples | Certificados P12 complejos |
| **Push** | Firebase FCM | APNs |
| **Imágenes** | URLs remotas | Embebidas en .pkpass |
| **Actualización** | API directa | Web Service PassKit |

## 🚨 Troubleshooting

### Pass no se crea:
- ✅ Verificar `ISSUER_ID` válido
- ✅ Service Account con permisos correctos
- ✅ Google Wallet API habilitada

### Push no funciona:
- ✅ Firebase configurado correctamente
- ✅ FCM tokens registrados
- ✅ Permisos de notificación en Android

### Base de datos:
- ✅ Conexión MySQL correcta
- ✅ Esquema ejecutado
- ✅ Credenciales válidas

## 🎯 Roadmap

### Próximas Funcionalidades:
- [ ] Panel admin web (React)
- [ ] Soporte iOS paralelo (Apple Wallet)
- [ ] Geolocalización en passes
- [ ] Sistema de canjes
- [ ] Webhooks para POS
- [ ] Multi-tenant
- [ ] Analytics avanzadas

## 🤝 Ventajas Técnicas

### Simplicidad:
- **No certificados** complejos como Apple
- **APIs REST** estándar
- **JSON** simple vs archivos binarios
- **Menos configuración** de infraestructura

### Escalabilidad:
- **Google Cloud** automáticamente escalable
- **MySQL** bien establecido y confiable
- **Firebase** push notifications masivas
- **Deployment** simple con Docker

## 📄 Stack Tecnológico

```
Frontend: No necesario (Google Wallet nativo)
Backend: Node.js + Express
Database: MySQL (PlanetScale/Railway)
Push: Firebase Cloud Messaging
Hosting: Render/Railway/Fly.io
APIs: Google Wallet API
```

## 🎮 Demo y Testing

### URLs de Prueba:
```bash
# Health check
curl https://tu-app.com/health

# Crear pass demo
curl https://tu-app.com/wallet-link/demo123

# Simular compra
curl -X POST https://tu-app.com/purchase \
  -H "Content-Type: application/json" \
  -d '{"customerId":"demo123","amountCOP":5000}'
```

### Testing en Android:
1. Usar Chrome en Android
2. Abrir `saveUrl` del API
3. Google Wallet se abre automáticamente
4. Confirmar añadir pass
5. Verificar actualización tras compra

---

## 🚀 **¡Empezar Ahora!**

1. **Clonar** repositorio
2. **Configurar** Google Cloud (5 min)
3. **Setup** base de datos MySQL (5 min)
4. **Deploy** en Render (10 min)
5. **Probar** en Android

**Total setup: ~20 minutos**

---

*Construido con ❤️ para dominar el mercado Android (70% share global)*#   w a l l e t 2  
 