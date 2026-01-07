# ⚡ EventSync: Arquitectura Serverless en Android
<div align="center">Gestión de Eventos Reactiva • Sincronización Realtime • Notificaciones Inteligentes</div>

# 📡 Sobre el ProyectoEsta aplicación no es solo un gestor de eventos; es una demostración técnica de una arquitectura Clean + MVVM robusta, potenciada por un backend Serverless.
El sistema orquesta la comunicación bidireccional entre Usuarios y Administradores eliminando la necesidad de un servidor REST tradicional, delegando la lógica de negocio a Cloud Functions y la persistencia a Firestore.
#🔄 Flujo de Trabajo y RolesEl sistema implementa una lógica de permisos estricta dividida en dos experiencias de usuario:
## Característica
- 👤 Usuario Estándar
- 🛡️ Administrador (Master)AccesoRegistro Email/Pass (Req. Verificación)Protegido por Master PasswordGestiónSolicitar
- Creación de eventosAprobar/Rechazar solicitudesVisibilidadSolo sus propios eventos y estadosDashboard global de controlComunicaciónRecibe feedback de sus eventosBroadcasting:
-  Push a todos los usuarios
-  ⚡ Automatización Reactiva (Backend)El sistema "escucha" cambios en la base de datos para disparar acciones sin intervención humana:Solicitud Creada (App)
-   ➔ Firestore Trigger ➔ Notificación al Admin (FCM).Decisión Admin (App) ➔ Firestore Update ➔ Function Trigger ➔ Notificación al Usuario + Historial.Mensaje Masivo (Admin) ➔ Callable Function (Secure) ➔ Push Global.🧬
-    ADN Tecnológico📱 Cliente Android (Modern Android Development)UI Toolkit: 100% Jetpack Compose (Material Design 3).
  
-    Inyección de Dependencias: Koin (Ligero y pragmático).Arquitectura: Clean Architecture (Domain / Data / Presentation) + MVVM.Concurrencia: Kotlin Coroutines & StateFlow.☁️ Infraestructura (Firebase)Auth: Gestión de identidad y claims.Firestore: NoSQL Database (Fuente de la verdad).Cloud Messaging (FCM): Motor de entrega de notificaciones.Cloud Functions (Gen 2 - Node.js 20): Cerebro lógico del backend.🔌 Guía de IntegraciónSigue estos pasos para replicar el entorno de desarrollo y producción.Fase 1: El Cliente (Android)Configuración de Firebase:Crea tu proyecto en la consola de Firebase.Descarga el google-services.json y colócalo en: app/Secretos:Define la contraseña para dar privilegios de administrador en tu gradle.properties global o del proyecto:PropertiesADMIN_MASTER_PASSWORD="Tu_Contraseña_Super_Segura"

```bash
docker run --rm -it \
  -v ${PWD}:/app \
  -v /app/functions/node_modules \
  -w /app \
  node:20-slim bash
```
Una vez dentro del contenedor, ejecuta npm install y firebase deploy.<div align="center">Hecho con ❤️, Kotlin y Café.</div>
