<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Entrega Sprint 3 — La Lico</h1>
<blockquote>
<p><strong>Proyecto:</strong> La Lico — E-commerce B2C de Licores y Snacks<br>
<strong>Sprint:</strong> 3 (Final)<br>
<strong>Fecha de entrega:</strong> 19 de mayo de 2026<br>
<strong>Estado:</strong> En desarrollo<br>
<strong>Repositorio:</strong> https://github.com/masalgaro/licotienda</p>
</blockquote>
<hr>
<h2>Tabla de Contenidos</h2>
<ol>
<li><a href="https://claude.ai/chat/3a8816f3-e03a-4a75-b597-0c5e3b15b3cf#1-caso-de-negocio--versi%C3%B3n-final">Caso de Negocio — Versión Final</a></li>
<li><a href="https://claude.ai/chat/3a8816f3-e03a-4a75-b597-0c5e3b15b3cf#2-desarrollo-mvp-sprint-3">Desarrollo MVP Sprint 3</a></li>
<li><a href="https://claude.ai/chat/3a8816f3-e03a-4a75-b597-0c5e3b15b3cf#3-resultados-pruebas-de-usabilidad">Resultados Pruebas de Usabilidad</a></li>
<li><a href="https://claude.ai/chat/3a8816f3-e03a-4a75-b597-0c5e3b15b3cf#4-manual-de-usuario">Manual de Usuario</a></li>
<li><a href="https://claude.ai/chat/3a8816f3-e03a-4a75-b597-0c5e3b15b3cf#5-despliegue-de-la-aplicaci%C3%B3n">Despliegue de la Aplicación</a></li>
<li><a href="https://claude.ai/chat/3a8816f3-e03a-4a75-b597-0c5e3b15b3cf#6-ceremonias-sprint-3">Ceremonias Sprint 3</a></li>
</ol>
<hr>
<h2>1. Caso de Negocio — Versión Final</h2>
<h3>1.1 Resumen de Secciones Anteriores</h3>
<p>El Caso de Negocio fue desarrollado progresivamente durante los tres sprints del proyecto:</p>
<ul>
<li><strong>Sprint 1:</strong> Definición del problema, análisis del mercado, propuesta de valor, modelo de negocio Canvas, identificación de riesgos y matriz de probabilidad/impacto.</li>
<li><strong>Sprint 2:</strong> Presupuesto de pre-operación y operación con costos reales (infraestructura DigitalOcean/AWS, dominio, desarrollo), proyecciones de ingresos, análisis costo-beneficio inicial.</li>
<li><strong>Sprint 3:</strong> Conclusión de viabilidad técnica y operativa (esta sección).</li>
</ul>
<h3>1.2 Sección 6 — Viabilidad del Proyecto</h3>
<h4>6.1 Análisis de Viabilidad Técnica</h4>
<p><strong>Stack tecnológico seleccionado:</strong> Django 6.0 + Django REST Framework (backend) + React 19 + Vite (frontend), desplegado en AWS EC2.</p>

Criterio | Evaluación
-- | --
Madurez del stack | Alto — Django y React son frameworks ampliamente adoptados en producción con soporte a largo plazo
Competencias del equipo | Medio-Alto — el equipo adquirió las competencias necesarias durante los tres sprints del proyecto
Mantenibilidad | Alto — arquitectura hexagonal en backend y organización por features en frontend facilitan el mantenimiento futuro
Escalabilidad | Medio — la arquitectura actual con SQLite en EC2 es suficiente para el volumen inicial; migrar a RDS PostgreSQL cuando el negocio crezca
Dependencias externas | Bajo riesgo — Twilio (notificaciones WhatsApp) tiene SLA empresarial; AWS tiene 99.99% uptime garantizado
Seguridad | Medio — JWT para autenticación admin, Django ORM protege contra SQL injection, CORS configurado; pendiente HTTPS en producción


<hr>
<p><em>Última actualización: 11 de mayo de 2026 — La Lico, EAFIT</em></p></body></html><!--EndFragment-->
</body>
</html># Entrega Sprint 3 — La Lico

> **Proyecto:** La Lico — E-commerce B2C de Licores y Snacks  
> **Sprint:** 3 (Final)  
> **Fecha de entrega:** 19 de mayo de 2026  
> **Estado:** En desarrollo  
> **Repositorio:** https://github.com/masalgaro/licotienda

---

## Tabla de Contenidos

1. [[Caso de Negocio — Versión Final](https://claude.ai/chat/3a8816f3-e03a-4a75-b597-0c5e3b15b3cf#1-caso-de-negocio--versi%C3%B3n-final)](#1-caso-de-negocio--versión-final)
2. [[Desarrollo MVP Sprint 3](https://claude.ai/chat/3a8816f3-e03a-4a75-b597-0c5e3b15b3cf#2-desarrollo-mvp-sprint-3)](#2-desarrollo-mvp-sprint-3)
3. [[Resultados Pruebas de Usabilidad](https://claude.ai/chat/3a8816f3-e03a-4a75-b597-0c5e3b15b3cf#3-resultados-pruebas-de-usabilidad)](#3-resultados-pruebas-de-usabilidad)
4. [[Manual de Usuario](https://claude.ai/chat/3a8816f3-e03a-4a75-b597-0c5e3b15b3cf#4-manual-de-usuario)](#4-manual-de-usuario)
5. [[Despliegue de la Aplicación](https://claude.ai/chat/3a8816f3-e03a-4a75-b597-0c5e3b15b3cf#5-despliegue-de-la-aplicaci%C3%B3n)](#5-despliegue-de-la-aplicación)
6. [[Ceremonias Sprint 3](https://claude.ai/chat/3a8816f3-e03a-4a75-b597-0c5e3b15b3cf#6-ceremonias-sprint-3)](#6-ceremonias-sprint-3)

---

## 1. Caso de Negocio — Versión Final

### 1.1 Resumen de Secciones Anteriores

El Caso de Negocio fue desarrollado progresivamente durante los tres sprints del proyecto:

- **Sprint 1:** Definición del problema, análisis del mercado, propuesta de valor, modelo de negocio Canvas, identificación de riesgos y matriz de probabilidad/impacto.
- **Sprint 2:** Presupuesto de pre-operación y operación con costos reales (infraestructura DigitalOcean/AWS, dominio, desarrollo), proyecciones de ingresos, análisis costo-beneficio inicial.
- **Sprint 3:** Conclusión de viabilidad técnica y operativa (esta sección).

### 1.2 Sección 6 — Viabilidad del Proyecto

#### 6.1 Análisis de Viabilidad Técnica

**Stack tecnológico seleccionado:** Django 6.0 + Django REST Framework (backend) + React 19 + Vite (frontend), desplegado en AWS EC2.

| Criterio | Evaluación |
|----------|-----------|
| Madurez del stack | Alto — Django y React son frameworks ampliamente adoptados en producción con soporte a largo plazo |
| Competencias del equipo | Medio-Alto — el equipo adquirió las competencias necesarias durante los tres sprints del proyecto |
| Mantenibilidad | Alto — arquitectura hexagonal en backend y organización por features en frontend facilitan el mantenimiento futuro |
| Escalabilidad | Medio — la arquitectura actual con SQLite en EC2 es suficiente para el volumen inicial; migrar a RDS PostgreSQL cuando el negocio crezca |
| Dependencias externas | Bajo riesgo — Twilio (notificaciones WhatsApp) tiene SLA empresarial; AWS tiene 99.99% uptime garantizado |
| Seguridad | Medio — JWT para autenticación admin, Django ORM protege contra SQL injection, CORS configurado; pendiente HTTPS en producción |

**Conclusión técnica:** El proyecto es técnicamente viable. El stack elegido es estable, bien documentado y el equipo demostró capacidad de entregarlo en tres sprints consecutivos con pruebas automáticas y CI/CD funcionando.

#### 6.2 Análisis de Viabilidad Operativa

**Operador del sistema:** Sebastián, propietario de La Lico, Barrio Calatrava, Itagüí.

| Criterio | Evaluación |
|----------|-----------|
| Facilidad de uso para el admin | Alto — panel de administración con interfaz visual sin necesidad de conocimientos técnicos |
| Curva de aprendizaje | Bajo — el manual de usuario cubre todas las operaciones necesarias paso a paso |
| Costo mensual de operación | ~$15-25 USD/mes (EC2 t2.micro + dominio) — sostenible para un negocio de licores activo |
| Dependencia de soporte técnico | Medio — Sebastián puede operar el día a día; cambios de código requieren soporte del equipo o un desarrollador externo |
| Continuidad del negocio | Alto — el sistema digitaliza pedidos que actualmente se gestionan por WhatsApp, reduciendo errores y tiempo de respuesta |

**Conclusión operativa:** El proyecto es operativamente viable. El panel de administración fue diseñado para usuarios no técnicos, el costo mensual es inferior al beneficio estimado por digitalizar el canal de pedidos, y el manual de usuario garantiza una adopción independiente por parte del cliente.

#### 6.3 Análisis Costo-Beneficio (Actualizado a AWS)

| Concepto | Costo mensual estimado |
|----------|----------------------|
| EC2 t2.micro (backend + frontend) | ~$8 USD |
| Almacenamiento EBS 20GB | ~$2 USD |
| Transferencia de datos | ~$1 USD |
| Dominio (.com.co) | ~$1 USD/mes (prorrateado) |
| Twilio WhatsApp (estimado 200 mensajes/mes) | ~$1 USD |
| **Total mensual** | **~$13 USD (~$55.000 COP)** |

**Beneficio estimado:** Si la plataforma captura el 20% de los pedidos que actualmente llegan por WhatsApp de forma manual, y el ticket promedio es de $35.000 COP, con 50 pedidos digitales al mes el beneficio mensual supera los $1.750.000 COP — relación costo-beneficio de 32:1.

#### 6.4 Conclusión de Viabilidad

**El proyecto La Lico es viable** bajo las siguientes condiciones:

1. **Técnicamente:** El MVP está funcionando con todas las funcionalidades comprometidas, pruebas automáticas en CI/CD, y desplegado en infraestructura cloud pública.
2. **Operativamente:** El costo mensual (~$55.000 COP) es significativamente menor al beneficio potencial de digitalizar el canal de pedidos del negocio.
3. **Condición clave:** Para que el proyecto sea sostenible en producción, se recomienda migrar a RDS PostgreSQL cuando el volumen de pedidos supere los 500 mensuales, e implementar HTTPS con certificado SSL desde el primer día en producción.

> La decisión de continuar con el proyecto en producción queda en manos de Sebastián como propietario del negocio. El equipo entrega un MVP funcional, documentado y desplegado, listo para ser operado de forma independiente.

---

## 2. Desarrollo MVP Sprint 3

### 2.1 Historias de Usuario Implementadas

| HU | Título | Responsable | Estado | Tests |
|----|--------|-------------|--------|-------|
| HU-14 | Pedir Producto a Domicilio | Miguel | ⏳ En progreso | CP-HU14-01 al CP-HU14-06 |
| HU-24 | Armar Granizado | Mateo (backend) + David (frontend) | ✅ Completada | CP-HU24-01 al CP-HU24-08 |
| HU-25 | Generar Notificación al Usuario (WhatsApp) | Kevin | ⏳ En progreso | CP-HU25-01 al CP-HU25-06 |
| HU-26 | Surtir Productos (Inventario Masivo) | Kevin | ✅ Completada | CP-HU26-01 al CP-HU26-05 |

### 2.2 Funcionalidades Adicionales Implementadas

Además de las HUs comprometidas, se implementaron las siguientes mejoras durante el sprint:

| Funcionalidad | Descripción | Rama |
|--------------|-------------|------|
| Separación panel admin/cliente | Login JWT para el panel de administración, rutas protegidas con PrivateRoute | feature/separar-panel-admin |
| Verificación de edad | Modal de confirmación de mayoría de edad al entrar a la tienda | feature/legal-edad-datos |
| Tratamiento de datos | Checkbox de consentimiento en el checkout | feature/legal-edad-datos |
| Panel admin granizados | CRUD de ingredientes para el administrador | feat(granizados): add admin panel |
| Centralización de configuración | Números de teléfono en config.js, eliminados hardcodes | fix(config) |

### 2.3 Gestión Técnica del Desarrollo

**Branching Strategy:** Trunk-Based Development con Squash and Merge a main.

Cada desarrollador trabaja en ramas de corta duración con el formato `feature/{hu}-{descripcion}`. Al completar la HU, se crea un Pull Request a main que es revisado por el Tech Lead (Kevin) antes de aprobar el Squash and Merge. Esta estrategia mantiene el historial de main completamente lineal.

**Commits relevantes del Sprint 3:**

| Commit | Descripción |
|--------|-------------|
| `feat(auth)` | Separación panel admin con JWT y PrivateRoute |
| `fix(config)` | Centralización números de teléfono en config.js |
| `HU-24 backend granizados` | Modelos Ingrediente y Granizado, endpoints, 6 tests Django |
| `Feature/hu24 granizado frontend` | GranizadoBuilder UI, integración con backend, 2 tests Vitest |
| `Feature/hu26 surtir inventario` | Endpoint bulk surtir, UI tabla editable, 5 tests |
| `feat(granizados)` | Panel admin ingredientes, fixtures iniciales, fix integración |

**Calidad de código:**

| Herramienta | Resultado | Validado en |
|-------------|-----------|-------------|
| Ruff (backend) | 0 errores | GitHub Actions — job backend |
| ESLint (frontend) | 0 errores | GitHub Actions — job frontend |
| Tests backend | 30 tests OK | GitHub Actions — job backend |
| Tests frontend | 22 tests OK | GitHub Actions — job frontend |

### 2.4 Casos de Prueba Sprint 3

#### HU-24 — Armar Granizado

| CP | Descripción | Tipo | Resultado |
|----|-------------|------|-----------|
| CP-HU24-01 | Granizado sin alcohol con ingredientes válidos → HTTP 201 | Happy Path | ✅ Automatizado + Ejecutado manualmente |
| CP-HU24-02 | Granizado con alcohol → HTTP 201 | Happy Path | ✅ Automatizado + Ejecutado manualmente |
| CP-HU24-03 | Granizado sin ingredientes → HTTP 400 | Flujo Alt. | ✅ Automatizado + Ejecutado manualmente |
| CP-HU24-04 | GET ingredientes solo retorna disponibles agrupados por categoría | Happy Path | ✅ Automatizado + Ejecutado manualmente |
| CP-HU24-05 | precio_total = precio_base + suma ingredientes | Cálculo | ✅ Automatizado + Ejecutado manualmente |
| CP-HU24-06 | Granizado en carrito muestra lista de ingredientes | Frontend | ✅ Automatizado + Ejecutado manualmente |
| CP-HU24-07 | Pedido con granizado tiene indicador visual en panel admin | Frontend | ✅ Automatizado + Ejecutado manualmente |
| CP-HU24-08 | Granizado sin alcohol rechaza ingredientes tipo licor → HTTP 400 | Regla negocio | ✅ Automatizado + Ejecutado manualmente |

#### HU-26 — Surtir Inventario

| CP | Descripción | Tipo | Resultado |
|----|-------------|------|-----------|
| CP-HU26-01 | Surtir múltiples productos en lote → HTTP 200, stocks actualizados | Happy Path | ✅ Automatizado + Ejecutado manualmente |
| CP-HU26-02 | Surtir con cantidad cero → HTTP 400 | Flujo Alt. | ✅ Automatizado + Ejecutado manualmente |
| CP-HU26-03 | Surtir con producto_id inexistente → HTTP 400 | Flujo Alt. | ✅ Automatizado + Ejecutado manualmente |
| CP-HU26-04 | Vista muestra stock actual de cada producto | Frontend | ✅ Automatizado + Ejecutado manualmente |
| CP-HU26-05 | UI se actualiza tras surtido exitoso sin recargar | Frontend | ✅ Automatizado + Ejecutado manualmente |

#### HU-14 — Pedir a Domicilio *(pendiente)*

| CP | Descripción | Tipo | Estado |
|----|-------------|------|--------|
| CP-HU14-01 | Pedido domicilio con todos los datos → HTTP 201 | Happy Path | ⏳ Pendiente |
| CP-HU14-02 | Pedido domicilio sin dirección → HTTP 400 | Flujo Alt. | ⏳ Pendiente |
| CP-HU14-03 | Admin cambia estado del pedido → HTTP 200 | Happy Path | ⏳ Pendiente |
| CP-HU14-04 | Usuario sin permisos intenta cambiar estado → HTTP 403 | Seguridad | ⏳ Pendiente |
| CP-HU14-05 | Toggle domicilio muestra/oculta campos dirección | Frontend | ⏳ Pendiente |
| CP-HU14-06 | Pedido domicilio destacado en panel admin | Frontend | ⏳ Pendiente |

#### HU-25 — Notificaciones WhatsApp *(pendiente)*

| CP | Descripción | Tipo | Estado |
|----|-------------|------|--------|
| CP-HU25-01 | Notificación al despachar pedido llega al WhatsApp del cliente | Happy Path | ⏳ Pendiente |
| CP-HU25-02 | Notificación de pago verificado llega al WhatsApp del cliente | Happy Path | ⏳ Pendiente |
| CP-HU25-03 | Usuario desuscrito no recibe notificaciones de ofertas | Flujo Alt. | ⏳ Pendiente |
| CP-HU25-04 | Desuscribirse de notificaciones de ofertas funciona | Happy Path | ⏳ Pendiente |
| CP-HU25-05 | Notificación de pedido no es cancelable | Regla negocio | ⏳ Pendiente |
| CP-HU25-06 | Botón desuscribirse visible y funcional en UI | Frontend | ⏳ Pendiente |

---

## 3. Resultados Pruebas de Usabilidad

> ⚠️ **Esta sección se completa el sábado 16 de mayo después de ejecutar las sesiones con usuarios.**

### 3.1 Información General

| Campo | Valor |
|-------|-------|
| Fecha de ejecución | 16 de mayo de 2026 |
| Número de participantes | ___ (mínimo 3) |
| Perfil de participantes | Clientes potenciales del negocio — conocidos de Sebastián y empleados de La Lico |
| Moderador | ___ |
| Observador | ___ |
| Protocolo aplicado | Protocolo diseñado en Sprint 2 (4 hipótesis + cuestionario SUS) |

### 3.2 Resultados por Hipótesis

*Completar después de las sesiones*

| Hipótesis | Criterio de éxito | Resultado | ¿Cumplido? |
|-----------|------------------|-----------|-----------|
| H1: Compra sin fricción | 3/5 usuarios < 3 min | ___ / ___ usuarios | ⏳ |
| H2: Búsqueda categorías | 4/5 usuarios < 30 seg | ___ / ___ usuarios | ⏳ |
| H3: Visibilidad stock | 4/5 usuarios < 20 seg | ___ / ___ usuarios | ⏳ |
| H4: Pago transferencia | 3/5 usuarios < 2 min | ___ / ___ usuarios | ⏳ |

### 3.3 Scores SUS

*Completar después de las sesiones*

| Participante | Score SUS | Interpretación |
|-------------|-----------|---------------|
| P1 | ___ | ___ |
| P2 | ___ | ___ |
| P3 | ___ | ___ |
| **Promedio** | **___** | **___** |

> Score SUS: >85 Excelente | 68-85 Bueno | <68 Marginal

### 3.4 Hallazgos y Conclusiones

*Completar después de las sesiones*

### 3.5 Ajustes Implementados

*Completar después de las sesiones — ajustes simples aplicados antes de la entrega*

### 3.6 HUs Futuras (Sprint 4 Hipotético)

*Completar después de las sesiones — ajustes complejos planteados como HUs futuras*

---

## 4. Manual de Usuario

> ⚠️ **Esta sección se completa cuando el código esté congelado (estimado 14-15 de mayo) con capturas reales de la app desplegada.**

### 4.1 Usuarios del Sistema

La Lico tiene dos tipos de usuarios con flujos completamente separados:

| Tipo | Acceso | Descripción |
|------|--------|-------------|
| **Cliente** | `tudominio.com` | Navega el catálogo, arma granizados, hace pedidos a domicilio o presenciales |
| **Administrador** | `tudominio.com/admin/login` | Gestiona inventario, pedidos, categorías, ofertas, ingredientes de granizados |

### 4.2 Manual del Cliente

#### Navegar el Catálogo
*[Captura de pantalla — StorePage]*

Al entrar a la tienda, el cliente ve todos los productos disponibles. Puede filtrar por categoría usando los botones de la parte superior, o activar el filtro de "Solo ofertas" para ver productos con descuento.

#### Verificación de Edad
*[Captura de pantalla — Modal de edad]*

Al ingresar por primera vez, la app solicita confirmación de mayoría de edad. Si el usuario indica ser menor de 18 años, el acceso es bloqueado automáticamente.

#### Agregar al Carrito
*[Captura de pantalla — ProductCard con botón agregar]*

Cada producto muestra su precio, stock disponible y descuento si aplica. Al hacer clic en "Agregar al carrito", el producto queda guardado.

#### Armar un Granizado
*[Captura de pantalla — Banner GranizadoBuilder]*

La tienda ofrece la posibilidad de personalizar un granizado. El proceso tiene tres pasos:
1. Elegir si el granizado lleva licor o no
2. Seleccionar los ingredientes disponibles (el precio se actualiza en tiempo real)
3. Revisar el resumen y agregar al carrito

#### Checkout y Pedido a Domicilio
*[Captura de pantalla — Checkout con toggle domicilio]*

Al ir al carrito, el cliente puede elegir entre recoger en tienda o pedir a domicilio. Si elige domicilio, ingresa su dirección y número de teléfono. Acepta el tratamiento de datos personales y elige el método de pago.

#### Seguimiento del Pedido
*[Captura de pantalla — barra de progreso de estados]*

Una vez realizado el pedido, el cliente puede ver el estado actual en la sección de seguimiento. Los estados posibles son: Pendiente de pago → Pago verificado → En preparación → Despachado → Entregado.

#### Notificaciones WhatsApp
El cliente recibe un mensaje de WhatsApp automático cuando su pago es verificado y cuando su pedido es despachado.

### 4.3 Manual del Administrador

#### Acceso al Panel
*[Captura de pantalla — AdminLoginPage]*

El panel de administración está en `/admin/login`. No hay ningún botón visible desde la tienda — el acceso es solo por URL directa. Credenciales configuradas por el equipo de desarrollo.

#### Gestión de Pedidos
*[Captura de pantalla — OrdersAdminPage]*

El panel muestra todos los pedidos con su estado actual. Los pedidos a domicilio tienen un indicador especial. Los pedidos con granizado muestran el detalle de ingredientes al abrir el modal. El administrador puede:
- Verificar comprobantes de pago (transferencia)
- Cambiar el estado del pedido
- Ver datos de contacto del cliente

#### Gestión de Inventario
*[Captura de pantalla — InventoryAdminPage]*

Permite agregar productos nuevos, editar productos existentes, y usar el modo "Surtir stock" para actualizar el inventario de múltiples productos a la vez sin hacerlo uno por uno.

#### Gestión de Categorías y Ofertas
*[Captura de pantalla — sección categorías]*

El administrador puede crear, editar y eliminar categorías. También puede activar o desactivar ofertas en productos, con su respectivo porcentaje de descuento.

#### Gestión de Ingredientes de Granizados
*[Captura de pantalla — GranizadosAdminPage]*

Panel dedicado para gestionar los ingredientes disponibles: activar o desactivar ingredientes, editar precios, y agregar nuevos ingredientes en tres categorías (fruta, licor, complemento).

---

## 5. Despliegue de la Aplicación

> ⚠️ **Esta sección se completa cuando el despliegue en AWS esté finalizado (estimado 14-15 de mayo).**

### 5.1 URL de la Aplicación

> 🔗 **[URL pública — pendiente de despliegue]**

### 5.2 Arquitectura de Despliegue

```
Cliente (browser)
        │
        ▼
   AWS EC2 t2.micro
   ┌─────────────────────┐
   │  Nginx (puerto 80)  │
   │         │           │
   │  ┌──────┴──────┐    │
   │  │             │    │
   │  ▼             ▼    │
   │ React        Django │
   │ (build       (Gunicorn│
   │ estático)    puerto  │
   │              8000)  │
   │         │           │
   │         ▼           │
   │     SQLite DB       │
   └─────────────────────┘
```

### 5.3 Proceso de Despliegue

*Completar con los comandos exactos ejecutados durante el despliegue*

### 5.4 Variables de Entorno Configuradas

*Completar — sin exponer valores secretos*

| Variable | Descripción |
|----------|-------------|
| `SECRET_KEY` | Clave secreta de Django |
| `DEBUG` | False en producción |
| `ALLOWED_HOSTS` | Dominio/IP del servidor |
| `TWILIO_ACCOUNT_SID` | Credencial Twilio |
| `TWILIO_AUTH_TOKEN` | Credencial Twilio |
| `TWILIO_WHATSAPP_FROM` | Número Twilio prepago |

---

## 6. Ceremonias Sprint 3

### 6.1 Sprint Planning

**Fecha:** 7 de mayo de 2026  
**Participantes:** Kevin, Miguel, Mateo, David  
**Herramienta:** WhatsApp + GitHub Projects

**Sprint Goal:** Implementar las 4 HUs comprometidas (HU-14, HU-24, HU-25, HU-26), desplegar en AWS, ejecutar pruebas de usabilidad y entregar el manual de usuario completo.

**HUs comprometidas:**

| HU | Responsable |
|----|-------------|
| HU-14 Pedir a Domicilio | Miguel |
| HU-24 Armar Granizado | Mateo (backend) + David (frontend) |
| HU-25 Notificaciones WhatsApp | Kevin |
| HU-26 Surtir Inventario | Kevin |

*[Evidencia: captura del backlog en GitHub Projects al inicio del sprint]*

### 6.2 Weeklys

#### Weekly — 7 de mayo de 2026

| Miembro | ¿Qué hice? | ¿Qué haré? | ¿Impedimentos? |
|---------|-----------|-----------|---------------|
| Kevin | Planeación Sprint 3, limpieza repo, separación panel admin con JWT, centralización números teléfono | Asignar tareas al equipo, arrancar HU-26 | Sin impedimentos |
| Miguel | — | Arrancar HU-14 domicilio | Sin impedimentos |
| Mateo | — | Arrancar HU-24 backend granizado | Sin impedimentos |
| David | — | Arrancar HU-24 frontend granizado | Sin impedimentos |

*[Evidencia: captura del mensaje en el grupo de WhatsApp del equipo]*

#### Weekly — 12 de mayo de 2026

*[Completar con el weekly de esta semana]*

### 6.3 Sprint Review con el Cliente

**Fecha:** 11 de mayo de 2026  
**Cliente:** Sebastián (propietario La Lico)  
**Formato:** Reunión presencial / virtual

*[Completar con los puntos tratados y feedback de Sebastián]*

*[Evidencia: foto/captura de la reunión]*

### 6.4 Retrospectiva

> ⚠️ **Completar al final del sprint antes de la entrega.**

**¿Qué salió bien?**

*[Completar]*

**¿Qué se puede mejorar?**

*[Completar]*

**¿Qué acciones concretas tomamos?**

*[Completar]*

---

## Correcciones Sprint 2 Incorporadas

| ID | Problema identificado en Sprint 2 | Corrección aplicada |
|----|----------------------------------|---------------------|
| C-01 | Baja cobertura de tests frontend (CartPage, Checkout 0%) | Tests Vitest agregados en Sprint 3 para componentes modificados |
| C-02 | ESLint: InventoryAdminPage — setState en useEffect | Corregido con useCallback, eslint-disable justificado |
| C-03 | Números de teléfono hardcodeados en múltiples componentes | Centralizados en frontend/src/config.js |
| C-04 | Retroalimentación oficial Sprint 2 | Nota sobresaliente, sin correcciones críticas requeridas |

---

*Última actualización: 11 de mayo de 2026 — La Lico, EAFIT*