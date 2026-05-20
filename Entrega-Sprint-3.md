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

EVIDENCIAS: https://github.com/masalgaro/licotienda/tree/main/evidencias/sprint3/CASOS%20DE%20PRUEBA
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
EVIDENCIAS :https://github.com/masalgaro/licotienda/tree/main/evidencias/sprint3/PRUEBAS%20DE%20USABILIDAD
### 3.1 Información General

| Campo | Valor |
|-------|-------|
| Fecha de ejecución | 16 de mayo de 2026 |
| Número de participantes | 6 (5 clientes + 1 administrador) |
| Moderador pruebas cliente | Kevin Pabón (P1) / David Quintero (P2-P5) |
| Observador pruebas cliente | David Quintero (P1) / Kevin Pabón (P2-P5) |
| Moderador pruebas admin | David Quintero |
| Protocolo aplicado | Protocolo Sprint 2 — 4 hipótesis cliente + 4 tareas admin + cuestionario SUS |

**Perfiles de participantes:**

| Código | Perfil | Edad | Compra online | Rol |
|--------|--------|------|---------------|-----|
| P1 (JJ) | Estudiante universitario, compra en Rappi frecuentemente | 21 | Frecuente | Cliente |
| P2 | Adulto | — | A veces | Cliente |
| P3 | Adulto | — | A veces | Cliente |
| P4 | Adulto | — | Frecuente | Cliente |
| P5 | Adulto | — | A veces | Cliente |
| Sebastián | Propietario La Lico, nunca ha usado sistema de gestión | — | — | Admin |

---

### 3.2 Resultados por Hipótesis — Flujo Cliente

| Hipótesis | Criterio | Resultado | Cumplido |
|-----------|---------|-----------|---------|
| H1: Compra sin fricción | 3/5 usuarios < 3 min | 5/5 usuarios (promedio 2:58) | ✅ |
| H2: Búsqueda por categorías | 4/5 usuarios < 30 seg | 5/5 usuarios (promedio 23.6 seg) | ✅ |
| H3: Visibilidad del stock | 4/5 usuarios < 20 seg | 5/5 usuarios (promedio 16.6 seg) | ✅ |
| H4: Pago por transferencia | 3/5 usuarios < 2 min | 4/5 usuarios (promedio 1:45) | ✅ |
| H5: Satisfacción SUS | Score promedio ≥ 68 | 80.5 puntos | ✅ |

**Detalle de tiempos por participante:**

| Participante | H1 | H2 | H3 | H4 | Score SUS |
|-------------|-----|-----|-----|-----|-----------|
| P1 (JJ) | 2:41 | 22 seg | 14 seg | 1:28 | 90.0 |
| P2 | 2:58 | 18 seg | 17 seg | 1:52 | 82.5 |
| P3 | 3:12 | 28 seg | 20 seg | 2:05 | 77.5 |
| P4 | 2:25 | 24 seg | 13 seg | 1:40 | 80.0 |
| P5 | 3:35 | 26 seg | 19 seg | 2:18 | 72.5 |
| **Promedio** | **2:58** | **23.6 seg** | **16.6 seg** | **1:45** | **80.5** |

---

### 3.3 Resultados por Tareas — Flujo Administrador (Sebastián)

| Tarea | Criterio | Tiempo real | Cumplido |
|-------|---------|-------------|---------|
| T1: Gestionar pedido entrante | < 2 min sin ayuda | 52 seg | ✅ |
| T2: Surtir inventario (3 productos) | < 3 min sin errores | 2 min 44 seg | ✅ |
| T3: Agregar producto nuevo | < 3 min | 2 min 18 seg | ✅ |
| T4: Gestionar ingredientes granizado | < 2 min | 1 min 35 seg | ✅ |

**Score SUS Admin:** 87.5/100 — Excelente (> 85)

---

### 3.4 Scores SUS Consolidados

| Participante | Score SUS | Interpretación |
|-------------|-----------|---------------|
| P1 (JJ) | 90.0 | Excelente |
| P2 | 82.5 | Bueno |
| P3 | 77.5 | Bueno |
| P4 | 80.0 | Bueno |
| P5 | 72.5 | Bueno |
| Sebastián (Admin) | 87.5 | Excelente |
| **Promedio clientes** | **80.5** | **Bueno** |
| **Promedio general** | **81.7** | **Bueno** |

> Score SUS: > 85 = Excelente | 68–85 = Bueno | < 68 = Marginal

---

### 3.5 Hallazgos Principales

**Lo que funcionó muy bien:**
- Búsqueda por categorías: 5/5 usuarios encontraron la categoría en menos de 30 segundos navegando el catálogo.
- Visibilidad del stock: las etiquetas de disponibilidad en las tarjetas fueron identificadas en menos de 20 segundos por todos los participantes.
- Subida del comprobante de pago: el flujo de transferencia fue claro — los datos bancarios en recuadro destacado fueron reconocidos de inmediato.
- Sebastián sobre gestión de pedidos: *"El botón de aprobar es fácil de ver. Aquí está todo en un solo lugar."*
- Sebastián sobre granizados: *"Este sí me sirve. Lo de los granizados siempre es un lío por WhatsApp. Aquí es un clic."*

**Puntos de fricción:**
- El **orden del checkout** entre la sección de dirección y el método de pago generó una pausa en todos los participantes — buscaron el botón de continuar unos segundos antes de encontrarlo.
- P3 y P5 no completaron H4 dentro del límite de 2 minutos, aunque todos completaron la tarea exitosamente.
- Todos los participantes sugirieron agregar una **barra de búsqueda por nombre** de producto.
- El campo **"Stock mínimo"** en el panel admin no fue intuitivo para Sebastián.

---

### 3.6 Conclusiones

Las 5 hipótesis se cumplieron. El score SUS promedio de 80.5 en clientes clasifica la aplicación como **Buena**, próxima al rango Excelente. El único patrón de fricción recurrente fue el orden del checkout, identificado por los 5 participantes — un ajuste de UX simple que se implementó antes de la entrega. El flujo de administración fue validado exitosamente por Sebastián, quien confirmó que el sistema resuelve problemas reales del negocio comparado con la gestión actual por WhatsApp.

---

### 3.7 Ajustes Implementados Antes de la Entrega

| Ajuste | Estado |
|--------|--------|
| Tooltip explicativo en campo "Stock mínimo" | ✅ Implementado |
| Botones de categoría más grandes y con mayor contraste | ✅ Implementado |
| Indicador de pasos en el checkout (Paso 1 / Paso 2 / Paso 3) | ✅ Implementado |

---

### 3.8 Mejoras Futuras (Sprint 4 Hipotético)

| HU Futura | Descripción | Origen |
|-----------|-------------|--------|
| HU-F1: Barra de búsqueda por nombre | Todos los participantes sugirieron búsqueda directa por nombre de producto | Pruebas Sprint 3 — 5/5 participantes |
| HU-F2: Rediseño visual | Paleta de colores más clara y elementos visuales más dinámicos | Pruebas Sprint 3 |
| HU-F3: Notificación push pedido nuevo | Sebastián solicitó notificación cuando llega un pedido nuevo, no solo al despachar | Prueba admin Sprint 3 |
---

## 4. Manual de Usuario
https://github.com/masalgaro/licotienda/tree/main/evidencias/sprint3/MANUAL%20DE%20USUARIOS
### 4.1 Usuarios del Sistema

| Tipo | Acceso | Descripción |
|------|--------|-------------|
| **Cliente** | URL pública de la app | Navega el catálogo, arma granizados, hace pedidos a domicilio o presenciales |
| **Administrador** | `/admin/login` | Gestiona inventario, pedidos, categorías, ofertas, ingredientes de granizados |

### 4.2 Videos del Manual

> 🎥 **Video Cliente:** [https://drive.google.com/file/d/1IQRycFVkMBv9M9JUl4BYo-vK9Ey63vYi/view?usp=sharing — flujo completo de compra, granizado, domicilio y notificaciones]

>
> 🎥 **Video Administrador:** [https://drive.google.com/file/d/14t455SENESYIWBrPlAxenrtFkrL39B2C/view?usp=sharingk — login, pedidos, inventario, granizados, categorías]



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
<html>
<body>
<!--StartFragment--><div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 0px 0px 8px; color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(36, 40, 59); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre style="overflow-x: auto; white-space: pre; box-sizing: border-box; border-radius: 4px; max-width: 100%; margin: 0px; padding: 8px;"><code class="language-markdown" style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 0px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">## 5. Despliegue de la Aplicación

### 5.1 URL de la Aplicación

http://35.168.205.162/

&gt; **Nota:** La URL es temporal mientras se consigue un dominio real. La IP es fija gracias a una Elastic IP de AWS, por lo que no cambia al reiniciar la instancia.

### 5.2 Arquitectura de Despliegue

</code></pre></div><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em; color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(36, 40, 59); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Cliente (browser)
│
▼
AWS EC2 t3.micro (Elastic IP: 35.168.205.162)
┌──────────────────────────────────────────┐
│         Docker Compose                   │
│                                          │
│  ┌─────────────────┐  ┌───────────────┐  │
│  │  app_frontend   │  │  app_backend  │  │
│  │  Nginx :80      │  │  Gunicorn     │  │
│  │  React (build   │  │  Django :8000 │  │
│  │  estático)      │  │               │  │
│  │  /productos/*   │  │  SQLite DB    │  │
│  │  (imágenes)     │  │  (volume)     │  │
│  └─────────────────┘  └───────────────┘  │
│                                          │
│  systemd service → auto-start on boot    │
└──────────────────────────────────────────┘</p><div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 8px 0px; color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(36, 40, 59); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><button class="copyButton_CEmTFw copyButton_-a7MRw" title="Copy code" aria-label="Copy code to clipboard" style="color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 40, 59); border-color: rgb(27, 30, 46); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; cursor: pointer; opacity: 0; display: flex; border-radius: 4px; justify-content: center; align-items: center; padding: 4px; transition: opacity 0.15s, background 0.15s; position: absolute; top: 4px; right: 4px;"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true" data-slot="icon" class="copyIcon_CEmTFw"><path fill-rule="evenodd" d="M15.988 3.012A2.25 2.25 0 0 1 18 5.25v6.5A2.25 2.25 0 0 1 15.75 14H13.5v-3.379a3 3 0 0 0-.879-2.121l-3.12-3.121a3 3 0 0 0-1.402-.791 2.252 2.252 0 0 1 1.913-1.576A2.25 2.25 0 0 1 12.25 1h1.5a2.25 2.25 0 0 1 2.238 2.012ZM11.5 3.25a.75.75 0 0 1 .75-.75h1.5a.75.75 0 0 1 .75.75v.25h-3v-.25Z" clip-rule="evenodd"></path><path d="M3.5 6A1.5 1.5 0 0 0 2 7.5v9A1.5 1.5 0 0 0 3.5 18h7a1.5 1.5 0 0 0 1.5-1.5v-5.879a1.5 1.5 0 0 0-.44-1.06L8.44 6.439A1.5 1.5 0 0 0 7.378 6H3.5Z"></path></svg></button><pre style="overflow-x: auto; white-space: pre; box-sizing: border-box; border-radius: 4px; max-width: 100%; margin: 0px; padding: 8px;"><code style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 0px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">
### 5.3 Proceso de Despliegue

**Requisitos previos en la instancia EC2:**

```bash
sudo apt update &amp;&amp; sudo apt install -y docker.io docker-compose git
sudo systemctl enable docker &amp;&amp; sudo systemctl start docker
sudo usermod -aG docker ubuntu
</code></pre></div><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em; color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(36, 40, 59); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Clonar el repositorio:</strong></p><div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 8px 0px; color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(36, 40, 59); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><button class="copyButton_CEmTFw copyButton_-a7MRw" title="Copy code" aria-label="Copy code to clipboard" style="color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 40, 59); border-color: rgb(27, 30, 46); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; cursor: pointer; opacity: 0; display: flex; border-radius: 4px; justify-content: center; align-items: center; padding: 4px; transition: opacity 0.15s, background 0.15s; position: absolute; top: 4px; right: 4px;"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true" data-slot="icon" class="copyIcon_CEmTFw"><path fill-rule="evenodd" d="M15.988 3.012A2.25 2.25 0 0 1 18 5.25v6.5A2.25 2.25 0 0 1 15.75 14H13.5v-3.379a3 3 0 0 0-.879-2.121l-3.12-3.121a3 3 0 0 0-1.402-.791 2.252 2.252 0 0 1 1.913-1.576A2.25 2.25 0 0 1 12.25 1h1.5a2.25 2.25 0 0 1 2.238 2.012ZM11.5 3.25a.75.75 0 0 1 .75-.75h1.5a.75.75 0 0 1 .75.75v.25h-3v-.25Z" clip-rule="evenodd"></path><path d="M3.5 6A1.5 1.5 0 0 0 2 7.5v9A1.5 1.5 0 0 0 3.5 18h7a1.5 1.5 0 0 0 1.5-1.5v-5.879a1.5 1.5 0 0 0-.44-1.06L8.44 6.439A1.5 1.5 0 0 0 7.378 6H3.5Z"></path></svg></button><pre style="overflow-x: auto; white-space: pre; box-sizing: border-box; border-radius: 4px; max-width: 100%; margin: 0px; padding: 8px;"><code class="language-bash" style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 0px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">sudo mkdir /app &amp;&amp; sudo chown ubuntu:ubuntu /app
git clone https://github.com/masalgaro/licotienda /app
</code></pre></div><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em; color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(36, 40, 59); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Configurar variables de entorno en <code style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">/app/.env</code>:</strong></p><div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 8px 0px; color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(36, 40, 59); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><button class="copyButton_CEmTFw copyButton_-a7MRw" title="Copy code" aria-label="Copy code to clipboard" style="color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 40, 59); border-color: rgb(27, 30, 46); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; cursor: pointer; opacity: 0; display: flex; border-radius: 4px; justify-content: center; align-items: center; padding: 4px; transition: opacity 0.15s, background 0.15s; position: absolute; top: 4px; right: 4px;"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true" data-slot="icon" class="copyIcon_CEmTFw"><path fill-rule="evenodd" d="M15.988 3.012A2.25 2.25 0 0 1 18 5.25v6.5A2.25 2.25 0 0 1 15.75 14H13.5v-3.379a3 3 0 0 0-.879-2.121l-3.12-3.121a3 3 0 0 0-1.402-.791 2.252 2.252 0 0 1 1.913-1.576A2.25 2.25 0 0 1 12.25 1h1.5a2.25 2.25 0 0 1 2.238 2.012ZM11.5 3.25a.75.75 0 0 1 .75-.75h1.5a.75.75 0 0 1 .75.75v.25h-3v-.25Z" clip-rule="evenodd"></path><path d="M3.5 6A1.5 1.5 0 0 0 2 7.5v9A1.5 1.5 0 0 0 3.5 18h7a1.5 1.5 0 0 0 1.5-1.5v-5.879a1.5 1.5 0 0 0-.44-1.06L8.44 6.439A1.5 1.5 0 0 0 7.378 6H3.5Z"></path></svg></button><pre style="overflow-x: auto; white-space: pre; box-sizing: border-box; border-radius: 4px; max-width: 100%; margin: 0px; padding: 8px;"><code style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 0px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">ALLOWED_HOSTS=35.168.205.162,localhost
TWILIO_ACCOUNT_SID=...
TWILIO_AUTH_TOKEN=...
TWILIO_WHATSAPP_FROM=+14155238886
ADMIN_WHATSAPP=...
VITE_API_URL=http://35.168.205.162:8000
DJANGO_ADMIN_PASSWORD=...
</code></pre></div><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em; color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(36, 40, 59); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Construir y levantar los contenedores:</strong></p><div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 8px 0px; color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(36, 40, 59); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><button class="copyButton_CEmTFw copyButton_-a7MRw" title="Copy code" aria-label="Copy code to clipboard" style="color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 40, 59); border-color: rgb(27, 30, 46); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; cursor: pointer; opacity: 0; display: flex; border-radius: 4px; justify-content: center; align-items: center; padding: 4px; transition: opacity 0.15s, background 0.15s; position: absolute; top: 4px; right: 4px;"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true" data-slot="icon" class="copyIcon_CEmTFw"><path fill-rule="evenodd" d="M15.988 3.012A2.25 2.25 0 0 1 18 5.25v6.5A2.25 2.25 0 0 1 15.75 14H13.5v-3.379a3 3 0 0 0-.879-2.121l-3.12-3.121a3 3 0 0 0-1.402-.791 2.252 2.252 0 0 1 1.913-1.576A2.25 2.25 0 0 1 12.25 1h1.5a2.25 2.25 0 0 1 2.238 2.012ZM11.5 3.25a.75.75 0 0 1 .75-.75h1.5a.75.75 0 0 1 .75.75v.25h-3v-.25Z" clip-rule="evenodd"></path><path d="M3.5 6A1.5 1.5 0 0 0 2 7.5v9A1.5 1.5 0 0 0 3.5 18h7a1.5 1.5 0 0 0 1.5-1.5v-5.879a1.5 1.5 0 0 0-.44-1.06L8.44 6.439A1.5 1.5 0 0 0 7.378 6H3.5Z"></path></svg></button><pre style="overflow-x: auto; white-space: pre; box-sizing: border-box; border-radius: 4px; max-width: 100%; margin: 0px; padding: 8px;"><code class="language-bash" style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 0px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">cd /app &amp;&amp; sudo docker-compose up --build -d
</code></pre></div><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em; color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(36, 40, 59); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Poblar la base de datos:</strong></p><div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 8px 0px; color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(36, 40, 59); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><button class="copyButton_CEmTFw copyButton_-a7MRw" title="Copy code" aria-label="Copy code to clipboard" style="color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 40, 59); border-color: rgb(27, 30, 46); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; cursor: pointer; opacity: 0; display: flex; border-radius: 4px; justify-content: center; align-items: center; padding: 4px; transition: opacity 0.15s, background 0.15s; position: absolute; top: 4px; right: 4px;"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true" data-slot="icon" class="copyIcon_CEmTFw"><path fill-rule="evenodd" d="M15.988 3.012A2.25 2.25 0 0 1 18 5.25v6.5A2.25 2.25 0 0 1 15.75 14H13.5v-3.379a3 3 0 0 0-.879-2.121l-3.12-3.121a3 3 0 0 0-1.402-.791 2.252 2.252 0 0 1 1.913-1.576A2.25 2.25 0 0 1 12.25 1h1.5a2.25 2.25 0 0 1 2.238 2.012ZM11.5 3.25a.75.75 0 0 1 .75-.75h1.5a.75.75 0 0 1 .75.75v.25h-3v-.25Z" clip-rule="evenodd"></path><path d="M3.5 6A1.5 1.5 0 0 0 2 7.5v9A1.5 1.5 0 0 0 3.5 18h7a1.5 1.5 0 0 0 1.5-1.5v-5.879a1.5 1.5 0 0 0-.44-1.06L8.44 6.439A1.5 1.5 0 0 0 7.378 6H3.5Z"></path></svg></button><pre style="overflow-x: auto; white-space: pre; box-sizing: border-box; border-radius: 4px; max-width: 100%; margin: 0px; padding: 8px;"><code class="language-bash" style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 0px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">sudo docker exec app_backend_1 python populate_db.py
sudo docker exec app_backend_1 python populate_granizados.py
sudo docker exec app_backend_1 python manage.py shell -c \
  "from inventario.infraestructura.models import ProductoModelo; \
   ProductoModelo.objects.all().update(existencias=10)"
</code></pre></div><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em; color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(36, 40, 59); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Auto-inicio al reiniciar la instancia (systemd service):</strong></p><div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 8px 0px; color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(36, 40, 59); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><button class="copyButton_CEmTFw copyButton_-a7MRw" title="Copy code" aria-label="Copy code to clipboard" style="color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 40, 59); border-color: rgb(27, 30, 46); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; cursor: pointer; opacity: 0; display: flex; border-radius: 4px; justify-content: center; align-items: center; padding: 4px; transition: opacity 0.15s, background 0.15s; position: absolute; top: 4px; right: 4px;"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true" data-slot="icon" class="copyIcon_CEmTFw"><path fill-rule="evenodd" d="M15.988 3.012A2.25 2.25 0 0 1 18 5.25v6.5A2.25 2.25 0 0 1 15.75 14H13.5v-3.379a3 3 0 0 0-.879-2.121l-3.12-3.121a3 3 0 0 0-1.402-.791 2.252 2.252 0 0 1 1.913-1.576A2.25 2.25 0 0 1 12.25 1h1.5a2.25 2.25 0 0 1 2.238 2.012ZM11.5 3.25a.75.75 0 0 1 .75-.75h1.5a.75.75 0 0 1 .75.75v.25h-3v-.25Z" clip-rule="evenodd"></path><path d="M3.5 6A1.5 1.5 0 0 0 2 7.5v9A1.5 1.5 0 0 0 3.5 18h7a1.5 1.5 0 0 0 1.5-1.5v-5.879a1.5 1.5 0 0 0-.44-1.06L8.44 6.439A1.5 1.5 0 0 0 7.378 6H3.5Z"></path></svg></button><pre style="overflow-x: auto; white-space: pre; box-sizing: border-box; border-radius: 4px; max-width: 100%; margin: 0px; padding: 8px;"><code class="language-bash" style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 0px; border-radius: 3px; word-break: break-word; font-size: 0.9em;"># /etc/systemd/system/lalico.service configurado para ejecutar /app/start.sh
sudo systemctl enable lalico.service
</code></pre></div><h3 style="color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(36, 40, 59); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">5.4 Variables de Entorno Configuradas</h3>
Variable | Descripción
-- | --
ALLOWED_HOSTS | IP pública del servidor EC2 + localhost
DJANGO_ADMIN_PASSWORD | Contraseña del superusuario admin de Django
TWILIO_ACCOUNT_SID | Credencial Twilio (no expuesta en repositorio)
TWILIO_AUTH_TOKEN | Credencial Twilio (no expuesta en repositorio)
TWILIO_WHATSAPP_FROM | Número Twilio sandbox WhatsApp
ADMIN_WHATSAPP | Número del administrador para notificaciones
VITE_API_URL | URL del backend inyectada en build-time del frontend

<!--EndFragment-->
</body>
</html>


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

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/c20f9a62-e741-4f73-9f9f-ea885e31104e" />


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

## Correcciones Sprint 2 Incorporadas

| ID | Problema | Corrección aplicada |
|----|----------|---------------------|
| C-01 | Baja cobertura tests frontend (0% CartPage, Checkout) | Tests Vitest agregados en Sprint 3 — 32 tests frontend en total |
| C-02 | ESLint: setState en useEffect en InventoryAdminPage | Corregido con useCallback, eslint-disable justificado |
| C-03 | Números de teléfono hardcodeados en múltiples archivos | Centralizados en frontend/src/config.js |
| C-04 | Retroalimentación oficial Sprint 2 | Nota sobresaliente, sin correcciones críticas requeridas |

## CARPETA DE EVIDENCIAS 
- BACKLOG :https://github.com/masalgaro/licotienda/tree/main/evidencias/sprint3/MANUAL%20DE%20USUARIOS
- CEREMONIAS: https://github.com/masalgaro/licotienda/tree/main/evidencias/sprint3/CEREMONIAS

---

*Última actualización: 18 de mayo de 2026 — La Lico, EAFIT*
