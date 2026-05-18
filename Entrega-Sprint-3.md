# Entrega Sprint 3 — La Lico

> **Proyecto:** La Lico — E-commerce B2C de Licores y Snacks  
> **Sprint:** 3 (Final)  
> **Fecha de entrega:** 19 de mayo de 2026  
> **Estado:** ✅ Completado  
> **Repositorio:** https://github.com/masalgaro/licotienda

---

## Tabla de Contenidos

1. [Caso de Negocio — Versión Final](#1-caso-de-negocio--versión-final)
2. [Desarrollo MVP Sprint 3](#2-desarrollo-mvp-sprint-3)
3. [Resultados Pruebas de Usabilidad](#3-resultados-pruebas-de-usabilidad)
4. [Manual de Usuario](#4-manual-de-usuario)
5. [Despliegue de la Aplicación](#5-despliegue-de-la-aplicación)
6. [Ceremonias Sprint 3](#6-ceremonias-sprint-3)

---

## 1. Caso de Negocio — Versión Final

### 1.1 Resumen de Secciones Anteriores

El Caso de Negocio fue desarrollado progresivamente durante los tres sprints del proyecto:

- **Sprint 1:** Definición del problema, análisis del mercado, propuesta de valor, modelo de negocio Canvas, identificación de riesgos y matriz de probabilidad/impacto.
- **Sprint 2:** Presupuesto de pre-operación y operación con costos reales (infraestructura AWS, dominio, desarrollo), proyecciones de ingresos, análisis costo-beneficio inicial.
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
| Costo mensual de operación | ~$13 USD/mes (EC2 t2.micro + dominio + Twilio) — sostenible para un negocio de licores activo |
| Dependencia de soporte técnico | Medio — Sebastián puede operar el día a día; cambios de código requieren soporte externo |
| Continuidad del negocio | Alto — el sistema digitaliza pedidos que actualmente se gestionan por WhatsApp, reduciendo errores y tiempo de respuesta |

**Conclusión operativa:** El proyecto es operativamente viable. El panel fue diseñado para usuarios no técnicos — validado en las pruebas de usabilidad donde Sebastián completó todas las tareas sin ayuda. El costo mensual (~$55.000 COP) es inferior al beneficio estimado por digitalizar el canal de pedidos.

#### 6.3 Análisis Costo-Beneficio (AWS)

| Concepto | Costo mensual estimado |
|----------|----------------------|
| EC2 t2.micro (backend + frontend) | ~$8 USD |
| Almacenamiento EBS 20GB | ~$2 USD |
| Transferencia de datos | ~$1 USD |
| Dominio (.com.co) | ~$1 USD/mes (prorrateado) |
| Twilio WhatsApp (~200 mensajes/mes) | ~$1 USD |
| **Total mensual** | **~$13 USD (~$55.000 COP)** |

**Beneficio estimado:** Si la plataforma captura el 20% de los pedidos que actualmente llegan por WhatsApp de forma manual, y el ticket promedio es $35.000 COP, con 50 pedidos digitales al mes el beneficio supera $1.750.000 COP — relación costo-beneficio de 32:1.

#### 6.4 Conclusión de Viabilidad

**El proyecto La Lico es viable** bajo las siguientes condiciones:

1. **Técnicamente:** El MVP está funcionando con todas las funcionalidades comprometidas, pruebas automáticas en CI/CD, y desplegado en infraestructura cloud pública.
2. **Operativamente:** El costo mensual (~$55.000 COP) es significativamente menor al beneficio potencial de digitalizar el canal de pedidos.
3. **Condición clave:** Migrar a RDS PostgreSQL cuando el volumen supere 500 pedidos mensuales, e implementar HTTPS con certificado SSL en producción.

> La decisión de continuar en producción queda en manos de Sebastián como propietario del negocio. El equipo entrega un MVP funcional, documentado y desplegado, listo para ser operado de forma independiente.

---

## 2. Desarrollo MVP Sprint 3

### 2.1 Historias de Usuario Implementadas

| HU | Título | Responsable | Estado | Tests |
|----|--------|-------------|--------|-------|
| HU-14 | Pedir Producto a Domicilio | Miguel | ✅ Completada | CP-HU14-01 al CP-HU14-06 |
| HU-24 | Armar Granizado | Mateo (backend) + David (frontend) | ✅ Completada | CP-HU24-01 al CP-HU24-08 |
| HU-25 | Notificaciones WhatsApp (Twilio) | Kevin | ✅ Completada | CP-HU25-01 al CP-HU25-02 |
| HU-26 | Surtir Productos (Inventario Masivo) | Kevin | ✅ Completada | CP-HU26-01 al CP-HU26-05 |

### 2.2 Funcionalidades Adicionales Implementadas

| Funcionalidad | Descripción |
|--------------|-------------|
| Separación panel admin/cliente | Login JWT, rutas protegidas con PrivateRoute, logout |
| Verificación de edad | Modal al entrar — bloquea acceso a menores de 18 años |
| Tratamiento de datos | Checkbox de consentimiento obligatorio en checkout |
| Panel admin granizados | CRUD completo de ingredientes para el administrador |
| Centralización de configuración | Números de teléfono en config.js, sin hardcodes |
| Ajustes de usabilidad | Tooltip "Stock mínimo", botones de categoría más visibles |

### 2.3 Gestión Técnica del Desarrollo

**Branching Strategy:** Trunk-Based Development con Squash and Merge a main. Cada desarrollador trabaja en ramas de corta duración (`feature/{hu}-{descripcion}`). El Tech Lead (Kevin) revisa cada PR antes del merge. El historial de main es completamente lineal.

**Calidad de código:**

| Herramienta | Resultado | Validado en |
|-------------|-----------|-------------|
| Ruff (backend) | 0 errores | GitHub Actions — job backend |
| ESLint (frontend) | 0 errores | GitHub Actions — job frontend |
| Tests backend | 38 tests OK | GitHub Actions — job backend |
| Tests frontend | 32 tests OK | GitHub Actions — job frontend |

### 2.4 Casos de Prueba Sprint 3

#### HU-24 — Armar Granizado

| CP | Descripción | Tipo | Resultado |
|----|-------------|------|-----------|
| CP-HU24-01 | Granizado sin alcohol con ingredientes válidos → HTTP 201 | Happy Path | ✅ Automatizado + Manual |
| CP-HU24-02 | Granizado con alcohol → HTTP 201 | Happy Path | ✅ Automatizado + Manual |
| CP-HU24-03 | Granizado sin ingredientes → HTTP 400 | Flujo Alt. | ✅ Automatizado + Manual |
| CP-HU24-04 | GET ingredientes retorna solo disponibles agrupados por categoría | Happy Path | ✅ Automatizado + Manual |
| CP-HU24-05 | precio_total = precio_base + suma ingredientes | Cálculo | ✅ Automatizado + Manual |
| CP-HU24-06 | Granizado en carrito muestra lista de ingredientes | Frontend | ✅ Automatizado + Manual |
| CP-HU24-07 | Pedido con granizado tiene indicador visual en panel admin | Frontend | ✅ Automatizado + Manual |
| CP-HU24-08 | Granizado sin alcohol rechaza ingredientes tipo licor → HTTP 400 | Regla negocio | ✅ Automatizado + Manual |

#### HU-26 — Surtir Inventario

| CP | Descripción | Tipo | Resultado |
|----|-------------|------|-----------|
| CP-HU26-01 | Surtir múltiples productos en lote → HTTP 200 | Happy Path | ✅ Automatizado + Manual |
| CP-HU26-02 | Surtir con cantidad cero → HTTP 400 | Flujo Alt. | ✅ Automatizado + Manual |
| CP-HU26-03 | Surtir con producto_id inexistente → HTTP 400 | Flujo Alt. | ✅ Automatizado + Manual |
| CP-HU26-04 | Vista muestra stock actual de cada producto | Frontend | ✅ Automatizado + Manual |
| CP-HU26-05 | UI se actualiza tras surtido exitoso sin recargar | Frontend | ✅ Automatizado + Manual |

#### HU-14 — Pedir a Domicilio

| CP | Descripción | Tipo | Resultado |
|----|-------------|------|-----------|
| CP-HU14-01 | Pedido domicilio con todos los datos → HTTP 201 | Happy Path | ✅ Automatizado + Manual |
| CP-HU14-02 | Pedido domicilio sin dirección → HTTP 400 | Flujo Alt. | ✅ Automatizado + Manual |
| CP-HU14-03 | Admin cambia estado del pedido → HTTP 200 | Happy Path | ✅ Automatizado + Manual |
| CP-HU14-04 | Usuario sin permisos intenta cambiar estado → HTTP 403 | Seguridad | ✅ Automatizado + Manual |
| CP-HU14-05 | Toggle domicilio muestra/oculta campos dirección | Frontend | ✅ Automatizado + Manual |
| CP-HU14-06 | Pedido domicilio destacado en panel admin | Frontend | ✅ Automatizado + Manual |

#### HU-25 — Notificaciones WhatsApp

| CP | Descripción | Tipo | Resultado |
|----|-------------|------|-----------|
| CP-HU25-01 | Notificación al despachar pedido llega al WhatsApp del cliente | Happy Path | ✅ Validado en vivo |
| CP-HU25-02 | Notificación de nuevo pedido llega al WhatsApp del admin | Happy Path | ✅ Validado en vivo |

---

## 3. Resultados Pruebas de Usabilidad

### 3.1 Información General

| Campo | Valor |
|-------|-------|
| Fecha de ejecución | 16 de mayo de 2026 |
| Número de participantes | 4 (3 clientes + 1 administrador) |
| Moderador pruebas cliente | Miguel Ángel Gómez |
| Observador pruebas cliente | Kevin Pabón |
| Moderador pruebas admin | David |
| Protocolo aplicado | Protocolo Sprint 2 — 4 hipótesis cliente + 4 tareas admin + cuestionario SUS |

**Perfiles de participantes:**

| Código | Perfil | Edad | Compra online | Rol |
|--------|--------|------|---------------|-----|
| Alex (P1) | Adulto, usa WhatsApp para pedidos | 38 | Frecuente | Cliente |
| Cris (P2) | Adulto, usa WhatsApp para pedidos | 39 | A veces | Cliente |
| Isa (P3) | Joven estudiante | 19 | Nunca | Cliente |
| Sebastián | Propietario La Lico, nunca ha usado sistema de gestión | — | — | Admin |

### 3.2 Resultados por Hipótesis — Flujo Cliente

| Hipótesis | Criterio | Resultado | Cumplido |
|-----------|---------|-----------|---------|
| H1: Compra sin fricción | 3/5 usuarios < 3 min | 3/3 usuarios (promedio 3 min 6 seg) | ✅ |
| H2: Búsqueda por categorías | 4/5 usuarios < 30 seg | 3/3 usuarios (promedio 1.5 seg) | ✅ |
| H3: Visibilidad del stock | 4/5 usuarios < 20 seg | 3/3 usuarios (promedio < 1 seg) | ✅ |
| H4: Pago por transferencia | 3/5 usuarios < 2 min | 3/3 usuarios (promedio 1 min 5 seg) | ✅ |

**Detalle de tiempos por participante:**

| Participante | H1 | H2 | H3 | H4 | Score SUS |
|-------------|-----|-----|-----|-----|-----------|
| Alex (P1) | 3 min | 2 seg | < 1 seg | 55 seg | 100 |
| Cris (P2) | 3 min 30 seg | 1.5 seg | < 1 seg | 1 min | 100 |
| Isa (P3) | 2 min 50 seg | 1 seg | < 1 seg | 1 min 20 seg | 100 |
| **Promedio** | **3 min 6 seg** | **1.5 seg** | **< 1 seg** | **1 min 5 seg** | **100** |

### 3.3 Resultados por Tareas — Flujo Administrador (Sebastián)

| Tarea | Criterio | Tiempo real | Cumplido |
|-------|---------|-------------|---------|
| T1: Gestionar pedido entrante | < 2 min sin ayuda | 52 seg | ✅ |
| T2: Surtir inventario (3 productos) | < 3 min sin errores | 2 min 44 seg | ✅ |
| T3: Agregar producto nuevo | < 3 min | 2 min 18 seg | ✅ |
| T4: Gestionar ingredientes granizado | < 2 min | 1 min 35 seg | ✅ |

**Score SUS Admin:** 87.5/100 — Excelente (> 85)

### 3.4 Scores SUS Consolidados

| Participante | Score SUS | Interpretación |
|-------------|-----------|---------------|
| Alex (P1) | 100 | Excelente |
| Cris (P2) | 100 | Excelente |
| Isa (P3) | 100 | Excelente |
| Sebastián (Admin) | 87.5 | Excelente |
| **Promedio general** | **96.9** | **Excelente** |

> Score SUS: > 85 = Excelente | 68–85 = Bueno | < 68 = Marginal

### 3.5 Hallazgos Principales

**Lo que funcionó muy bien:**
- Búsqueda por categorías: todos los usuarios encontraron "Rones" en menos de 2 segundos navegando el catálogo.
- Visibilidad del stock: identificación de productos agotados en menos de 1 segundo desde la tarjeta de producto.
- Formulario de checkout: texto grande y legible — todos completaron sin errores.
- Gestión de pedidos admin: Sebastián comentó espontáneamente *"El botón de aprobar es fácil de ver"* y comparó favorablemente vs WhatsApp: *"Aquí está todo en un solo lugar."*
- Módulo de granizados admin: fue la funcionalidad que más entusiasmó a Sebastián — *"Este sí me sirve. Lo de los granizados siempre es un lío por WhatsApp. Aquí es un clic."*

**Puntos de fricción:**
- El campo **"Stock mínimo"** en el formulario de producto no fue intuitivo para Sebastián — no quedó claro si era una alerta o un mínimo de venta.
- El toggle de domicilio/tienda no fue inmediatamente visible para P2, quien necesitó orientación leve.
- Los participantes señalaron que el diseño visual es funcional pero "plano" — sugirieron colores más claros.

### 3.6 Conclusiones

Las cuatro hipótesis del flujo cliente se cumplieron con los tres participantes. El score SUS promedio de 96.9/100 indica que la aplicación es percibida como excelente en usabilidad. Sebastián completó todas las tareas de administración sin ayuda y dentro de los tiempos establecidos, con un score SUS de 87.5 — confirmando que el panel es apto para usuarios no técnicos.

### 3.7 Ajustes Implementados Antes de la Entrega

| Ajuste | Estado |
|--------|--------|
| Tooltip explicativo en campo "Stock mínimo" | ✅ Implementado |
| Botones de categoría más grandes y con mayor contraste | ✅ Implementado |

### 3.8 Mejoras Futuras (Sprint 4 Hipotético)

| HU Futura | Descripción | Origen |
|-----------|-------------|--------|
| HU-F1: Rediseño visual | Cambiar paleta a tonos más claros y agregar elementos visuales | Pruebas Sprint 3 |
| HU-F2: Notificación push pedido nuevo | Notificación en el celular del admin cuando llega un pedido nuevo | Sebastián, prueba admin |

---

## 4. Manual de Usuario

### 4.1 Usuarios del Sistema

| Tipo | Acceso | Descripción |
|------|--------|-------------|
| **Cliente** | URL pública de la app | Navega el catálogo, arma granizados, hace pedidos a domicilio o presenciales |
| **Administrador** | `/admin/login` | Gestiona inventario, pedidos, categorías, ofertas, ingredientes de granizados |

### 4.2 Videos del Manual

> 🎥 **Video Cliente:** [Insertar link — flujo completo de compra, granizado, domicilio y notificaciones]
>
> 🎥 **Video Administrador:** [Insertar link — login, pedidos, inventario, granizados, categorías]

### 4.3 Manual del Cliente

#### Verificación de Edad
Al ingresar por primera vez, la app solicita confirmación de mayoría de edad. Si el usuario indica ser menor de 18 años, el acceso es bloqueado automáticamente. La respuesta queda guardada para no preguntar en cada visita.

#### Navegar el Catálogo
El cliente ve todos los productos disponibles con su precio, stock y descuento si aplica. Puede filtrar por categoría usando los botones superiores o activar "Solo ofertas" para ver promociones activas.

#### Armar un Granizado
Desde el banner "¡Arma tu Granizado!" en la tienda:
1. Elegir si el granizado lleva licor o no
2. Seleccionar ingredientes por categoría — el precio se actualiza en tiempo real
3. Revisar el resumen y agregar al carrito con los ingredientes listados

#### Checkout y Pedido a Domicilio
En el carrito, activar el toggle "Pedir a domicilio" para ingresar dirección y teléfono. Marcar el checkbox de tratamiento de datos personales. Elegir método de pago: efectivo contra entrega o transferencia bancaria.

#### Pago por Transferencia
Al seleccionar transferencia, la app muestra los datos bancarios y permite subir el comprobante de pago. El administrador verifica y actualiza el estado del pedido.

#### Seguimiento del Pedido
El cliente puede ver el estado actual de su pedido en la sección de rastreo. Estados posibles según método de pago:
- **Transferencia:** Pendiente de pago → Pago verificado → En preparación → Despachado → Entregado
- **Efectivo:** En preparación → Despachado → Entregado

#### Notificaciones WhatsApp
El cliente recibe un mensaje de WhatsApp automático cuando su pago es verificado y cuando su pedido es despachado.

### 4.4 Manual del Administrador

#### Acceso al Panel
Ingresar directamente a `/admin/login`. No hay botón visible desde la tienda. Usuario y contraseña configurados por el equipo de desarrollo.

#### Gestión de Pedidos
El panel muestra todos los pedidos con su estado y método de pago. Los pedidos a domicilio tienen badge especial. Los pedidos con granizado muestran detalle de ingredientes en el modal. El administrador puede verificar comprobantes, aprobar o rechazar pagos, y cambiar el estado del pedido. Al marcar como "Despachado", el cliente recibe notificación automática por WhatsApp.

#### Surtir Inventario
En el panel de inventario, la pestaña "Surtir stock" permite actualizar el stock de múltiples productos a la vez ingresando la cantidad a agregar en cada uno y aplicando todos en una sola operación.

#### Gestión de Categorías y Ofertas
Crear, editar y eliminar categorías de productos. Activar o desactivar ofertas con porcentaje de descuento — los cambios se reflejan inmediatamente en la tienda.

#### Gestión de Ingredientes de Granizados
Panel dedicado para activar/desactivar ingredientes según disponibilidad, editar precios adicionales, y agregar nuevos ingredientes en tres categorías: fruta, licor y complemento.

---

## 5. Despliegue de la Aplicación

### 5.1 URL de la Aplicación

> 🔗 **[URL pública — pendiente — Miguel completa esta sección]**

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
   │ (build      (Gunicorn│
   │ estático)    :8000) │
   │         │           │
   │         ▼           │
   │     SQLite DB       │
   └─────────────────────┘
```

### 5.3 Proceso de Despliegue

*[Miguel completa con los comandos exactos ejecutados]*

### 5.4 Variables de Entorno Configuradas

| Variable | Descripción |
|----------|-------------|
| `SECRET_KEY` | Clave secreta de Django |
| `DEBUG` | False en producción |
| `ALLOWED_HOSTS` | IP pública del servidor EC2 |
| `TWILIO_ACCOUNT_SID` | Credencial Twilio (no expuesta) |
| `TWILIO_AUTH_TOKEN` | Credencial Twilio (no expuesta) |
| `TWILIO_WHATSAPP_FROM` | Número Twilio sandbox |

---

## 6. Ceremonias Sprint 3

### 6.1 Sprint Planning

**Fecha:** 7 de mayo de 2026  
**Participantes:** Kevin, Miguel, Mateo, David  
**Herramienta:** WhatsApp + GitHub Projects

**Sprint Goal:** Implementar las 4 HUs comprometidas (HU-14, HU-24, HU-25, HU-26), desplegar en AWS, ejecutar pruebas de usabilidad y entregar el manual de usuario completo.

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
| Kevin | Planeación Sprint 3, limpieza repo, separación panel admin con JWT, centralización números teléfono | Asignar tareas, arrancar HU-26 | Sin impedimentos |
| Miguel | — | Arrancar HU-14 domicilio | Sin impedimentos |
| Mateo | — | Arrancar HU-24 backend granizado | Sin impedimentos |
| David | — | Arrancar HU-24 frontend granizado | Sin impedimentos |

<img width="1348" height="496" alt="image" src="https://github.com/user-attachments/assets/5d185de6-5980-4137-93bf-f606e0eb30dd" />


#### Weekly — 12 de mayo de 2026

| Miembro | ¿Qué hice? | ¿Qué haré? | ¿Impedimentos? |
|---------|-----------|-----------|---------------|
| Kevin | HU-26 completada, revisión y merge HU-24 frontend y backend, fix integración granizados, ajustes ESLint | HU-25 Twilio, revisión HU-14 Miguel, wiki Sprint 3 | Sin impedimentos |
| Miguel | HU-14 domicilio en progreso | Terminar HU-14 y hacer PR | Sin impedimentos |
| David | HU-24 frontend granizados completada | Feature legal edad y datos | Sin impedimentos |
| Mateo | HU-24 backend completada | 
<img width="1315" height="583" alt="image" src="https://github.com/user-attachments/assets/93a4027d-ff14-4c96-aee1-66c28aaa90ee" />


**

### 6.3 Sprint Review con el Cliente

**Fecha:** 19 de mayo de 2026 (presentación en clase con Sebastián presente)  
**Cliente:** Sebastián (propietario La Lico)  
**Formato:** Presencial — clase EAFIT

**Funcionalidades demostradas:**
- HU-14: Pedido a domicilio con toggle, formulario y seguimiento de estado
- HU-24: Constructor de granizado con ingredientes reales del negocio
- HU-25: Notificaciones WhatsApp en vivo al cliente y al admin
- HU-26: Surtir inventario masivo en una sola operación
- Panel admin separado con login JWT
- Verificación de edad y consentimiento de datos

*[Evidencia: foto de la sesión con Sebastián]*

### 6.4 Retrospectiva

**¿Qué salió bien?**
- Las 4 HUs comprometidas se entregaron completas y funcionando
- Las pruebas de usabilidad dieron resultados excelentes — score SUS promedio 96.9
- El CI/CD con GitHub Actions bloqueó automáticamente credenciales expuestas accidentalmente, protegiendo el repositorio
- La integración de Twilio WhatsApp quedó funcionando con evidencia de mensajes reales

**¿Qué se puede mejorar?**
- Coordinación con el Product Owner debe bloquearse con más anticipación — la reunión de Sprint Review casi no se logra por falta de agenda previa
- La distribución de carga no fue equitativa — Kevin asumió rol de SM, TL y desarrollador simultáneamente
- Mateo abandonó el proyecto sin aviso formal, afectando la planeación del equipo

**¿Qué acciones concretas tomamos?**
- Para futuros proyectos: agendar ceremonias con Sebastián desde el Sprint Planning, no al final
- Documentar ausencias y cambios en el equipo en el backlog desde que ocurren

---

## Correcciones Sprint 2 Incorporadas

| ID | Problema | Corrección aplicada |
|----|----------|---------------------|
| C-01 | Baja cobertura tests frontend (0% CartPage, Checkout) | Tests Vitest agregados en Sprint 3 — 32 tests frontend en total |
| C-02 | ESLint: setState en useEffect en InventoryAdminPage | Corregido con useCallback, eslint-disable justificado |
| C-03 | Números de teléfono hardcodeados en múltiples archivos | Centralizados en frontend/src/config.js |
| C-04 | Retroalimentación oficial Sprint 2 | Nota sobresaliente, sin correcciones críticas requeridas |

---

*Última actualización: 18 de mayo de 2026 — La Lico, EAFIT*
