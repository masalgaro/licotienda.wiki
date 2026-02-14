# Documentación del Proyecto — LaLico
## SECCIÓN 1 — Generalidades del Proyecto

### 1. Descripción del problema y su solución software

#### Problema
La licorería actualmente no cuenta con un canal digital estructurado para presentar su catálogo y gestionar pedidos. Las ventas presenciales se realizan de forma rápida en punto de venta, pero los domicilios se gestionan principalmente por WhatsApp mediante un proceso manual: el cliente pregunta por productos, una única persona asesora, cotiza (incluyendo domicilio), solicita datos (nombre, teléfono, dirección) y coordina el despacho. Este proceso consume tiempo operativo, depende totalmente de la disponibilidad del personal y no centraliza la información de pedidos.

Adicionalmente, el negocio maneja un catálogo amplio (aprox. 260 referencias) y los precios cambian con frecuencia por variaciones en costos de proveedores, por lo que se requiere un mecanismo ágil para actualizar precios y disponibilidad.

#### Solución software propuesta
Se propone desarrollar una aplicación web tipo e-commerce enfocada inicialmente en pedidos a domicilio, que permita:
- Mostrar información institucional del negocio (quiénes somos, ubicación, horarios, redes, contacto).
- Publicar un catálogo digital con categorías (licores, granizados, cócteles, snacks).
- Permitir que el cliente realice pedidos a domicilio sin necesidad de conversación manual por WhatsApp.
- Gestionar el pago mediante opciones de transferencia (Nequi, Bancolombia, QR) y permitir la carga del comprobante.
- Centralizar la gestión de pedidos mediante un panel administrativo (validación de pago, estados del pedido, actualización de precios y disponibilidad).

El MVP se enfocará únicamente en domicilios. La opción de recogida en tienda se considera una mejora futura.

---

# SECCIÓN 1 — Generalidades del Proyecto

## 2. Personas y roles del proyecto

| Foto | Nombre | Correo Institucional | Rol | Responsabilidad |
|------|--------|----------------------|-----|-----------------|
|![Kevin](https://raw.githubusercontent.com/masalgaro/licotienda/main/wiki/img/equipo/kevin.jpeg)| Kevin Pabón | kepabonn@eafit.edu.co | Scrum Master | Gestión del proceso y seguimiento del proyecto |
|![Miguel](https://raw.githubusercontent.com/masalgaro/licotienda/main/wiki/img/equipo/miguel.jpeg)| Miguel Ángel Gómez | masalgaro@eafit.edu.co | Backend | Desarrollo de API y base de datos |
|![Mateo](https://raw.githubusercontent.com/masalgaro/licotienda/main/wiki/img/equipo/mateo.jpeg)| Mateo Lopera |mloperao1@eafit.edu.co | Frontend | Desarrollo de interfaces |
|![David](https://raw.githubusercontent.com/masalgaro/licotienda/main/wiki/img/equipo/david.jpeg)| David Quintero | dquinterg1@eafit.edu.co | UX/UI | Diseño de mockups y experiencia de usuario |

---

## 3. Público objetivo y contexto

### Tipos de usuarios
- **Cliente final:** Persona que compra licores, granizados, cócteles o snacks y solicita domicilio.
- **Administrador/Manager:** Persona encargada de mantener actualizado el catálogo (precios, disponibilidad) y gestionar pedidos y pagos.

### Contexto de uso
- Clientes: Uso principalmente desde dispositivos móviles.
- Administrador: Acceso desde computador.

### Sistemas que interactúan
- Navegador web
- WhatsApp (notificaciones)
- Sistemas de pago por transferencia (Nequi, Bancolombia, QR)
- Sistema Sigo ERP (fase futura, no incluido en MVP)

<img width="1775" height="683" alt="image" src="https://github.com/user-attachments/assets/85c7192e-c237-4e20-af2b-bd70213059ef" />

[Enlace](https://www.figma.com/board/76ZeuQNdUV1g8zyfxokGwY/Sistema-E-commerce-LaLico--MVP-?node-id=0-1&t=1KYJRjhxXZug1JuA-1) en Figma para una mejor visualización.


---

## 4. Proceso de interacción

### Flujo del Cliente (domicilios)

1. Ingresa al sitio web  
2. Explora el catálogo  
3. Agrega productos al carrito  
4. El sistema calcula el total incluyendo domicilio fijo ($6.000)  
5. Ingresa datos personales (nombre, teléfono, dirección)  
6. Selecciona método de pago por transferencia  
7. Carga comprobante de pago  
8. Pedido queda en estado **Pendiente de verificación**

### Flujo del Administrador

1. Inicia sesión en el panel administrativo  
2. Gestiona productos y precios  
3. Marca productos agotados  
4. Revisa pedidos entrantes  
5. Verifica comprobante  
6. Cambia estado del pedido:

- Pendiente de verificación  
- Confirmado  
- En preparación  
- Despachado  
- Entregado  
- Cancelado  
---

### 5. Glosario de términos

| Término | Definición |
|--------|------------|
| Carrito | Lista temporal de productos seleccionados por el cliente antes de confirmar el pedido. |
| Checkout | Proceso final donde el cliente confirma su pedido e ingresa datos de entrega y pago. |
| Pedido | Solicitud formal de productos con datos de entrega y estado de procesamiento. |
| Panel administrativo | Interfaz privada para que el administrador gestione catálogo y pedidos. |
| MVP | Producto mínimo viable: primera versión funcional con alcance limitado y validable. |
| Catálogo | Conjunto de productos publicados con precio, categoría y disponibilidad. |
| Referencia de producto | Variación comercial de un producto (ej. botella, media, litro). |
| Comprobante de pago | Evidencia (archivo/imagen) de una transferencia realizada por el cliente. |
| Estado del pedido | Etapa del pedido (pendiente, confirmado, en preparación, despachado, entregado, cancelado). |

---
# SECCIÓN 2 — Determinación de necesidades

## 1. Elicitación de Requerimientos

### Técnica utilizada
Entrevista semiestructurada con el cliente.

### Participantes
- Dueño/representante del negocio  
- Equipo de desarrollo  

### Fecha
[30 DE ENERO 2026 Y 7 FEBRERO 2026 ]

### Evidencias
Se adjuntan evidencias de la reunión en el repositorio del proyecto:
- Acta de reunión
- Grabación / transcripción
- Capturas
### Evidencias de la elicitación de requerimientos

- [Acta reunión 1 – Levantamiento inicial](https://raw.githubusercontent.com/masalgaro/licotienda/main/evidencias/sprint0/actas/Acta%20de%20reuni%C3%B3n%201.pdf)
- [Acta reunión 2 – Definición de alcance MVP](https://raw.githubusercontent.com/masalgaro/licotienda/main/evidencias/sprint0/actas/Acta%20de%20reuni%C3%B3n%202.pdf)

### Evidencia técnica

Las capturas de inspección de código y análisis visual de las plataformas evaluadas se encuentran disponibles en el siguiente documento:

- [Análisis de Competencia – Evidencias](https://raw.githubusercontent.com/masalgaro/licotienda/main/evidencias/sprint0/actas/ANALISIS%20DE%20COMPETENCIA%20IMAGENES%20.pdf)



---

## 2. Requisitos Funcionales Principales

| ID | Requisito Funcional |
|----|---------------------|
| RF01 | El sistema debe permitir visualizar el catálogo por categorías |
| RF02 | El sistema debe permitir buscar productos |
| RF03 | El sistema debe permitir agregar productos al carrito |
| RF04 | El sistema debe permitir registrar pedidos a domicilio |
| RF05 | El sistema debe calcular un costo fijo de domicilio de $6.000 |
| RF06 | El sistema debe permitir ingresar datos del cliente |
| RF07 | El sistema debe permitir seleccionar método de pago por transferencia |
| RF08 | El sistema debe permitir cargar comprobante de pago |
| RF09 | El sistema debe registrar estados del pedido |
| RF10 | El administrador debe poder gestionar productos y precios |
| RF11 | El administrador debe poder marcar productos como agotados |
| RF12 | El administrador debe poder validar pagos y cambiar estados |

---
## 3. Análisis de la Competencia

### 3.1 Resumen comparativo general

| Empresa | Enfoque | Plataforma tecnológica | Cobertura | Diferenciador principal |
|----------|----------|------------------------|------------|--------------------------|
| La Licorera | Retail masivo | Desarrollo a medida (Svelte) | Nacional | Arquitectura moderna y altamente personalizada |
| Licores Medellín | Retail metropolitano | Shopify (SaaS e-commerce) | Área metropolitana | Operación 24/7 con infraestructura tercerizada |
| Novili | Nicho premium | WordPress + WooCommerce | Nacional | Especialización en vinos y branding |

### 3.2 La Licorera

Sitio web: https://lalicorera.com  
Tipo de negocio: Retail digital masivo  

#### Plataforma tecnológica detectada

El análisis del código fuente evidencia carga de recursos desde rutas como:

/_app/immutable/

Además, se identifican clases generadas por Svelte (por ejemplo class="svelte-xxxx"), lo que indica que el sitio está desarrollado como una Single Page Application (SPA) utilizando Svelte/SvelteKit.

Esto implica:

- Desarrollo completamente a medida.
- Arquitectura frontend moderna basada en componentes.
- Alto nivel de personalización.
- No depende de CMS tradicionales como Shopify o WordPress.

#### Análisis estratégico

La Licorera compite por volumen y cobertura nacional. Su arquitectura permite escalabilidad y experiencia dinámica, pero no está optimizada para reglas hiperlocales específicas.

### 3.3 Licores Medellín

Sitio web: https://licoresmedellin.com  
Tipo de negocio: Retail digital 24 horas  

#### Plataforma tecnológica detectada

El código fuente incluye declaraciones como:

Shopify.shop = "licores-medellin-ia.myshopify.com"

Además de múltiples referencias a cdn/shop y shopifycloud, confirmando que el sitio está montado sobre Shopify.

#### Implicaciones arquitectónicas

- Plataforma SaaS administrada por terceros.
- Infraestructura, seguridad y escalabilidad gestionadas por Shopify.
- Limitaciones en personalización profunda.
- Costos recurrentes asociados al servicio.

#### Análisis estratégico

Su enfoque está orientado a cobertura metropolitana y operación continua 24/7. Está optimizado para volumen y disponibilidad, no para personalización profunda de reglas de negocio locales específicas.

### 3.4 Novili

Sitio web: https://novili.co  
Tipo de negocio: Especializado en vinos y licores premium  

#### Plataforma tecnológica detectada

El código fuente muestra rutas como:

/wp-content/
/wp-content/plugins/woocommerce/

Esto confirma que el sitio está desarrollado con WordPress + WooCommerce.

#### Implicaciones arquitectónicas

- Arquitectura basada en CMS.
- Dependencia de múltiples plugins.
- Alta flexibilidad mediante extensiones.
- Posible sobrecarga técnica si no se gestiona adecuadamente.

#### Análisis estratégico

Novili está enfocado en un nicho premium y experiencia de marca. Su diseño está orientado a segmentación y posicionamiento, no a optimización operativa hiperlocal.

### 3.5 Comparación Estratégica

| Criterio | La Licorera | Licores Medellín | Novili | E-commerce LaLico |
|----------|------------|------------------|--------|-------------------|
| Tipo de solución | Desarrollo a medida | SaaS | CMS + Plugins | Desarrollo propio |
| Control arquitectónico | Alto | Bajo | Medio | Total |
| Dependencia externa | No | Sí | Parcial | No |
| Enfoque | Nacional | Metropolitano | Nicho premium | Hiperlocal (Itagüí) |
| Adaptación reglas locales | Baja | Media | Media | Alta |

### 3.6 Conclusión del análisis

Las soluciones analizadas evidencian tres enfoques tecnológicos distintos:

- Desarrollo moderno a medida (Svelte).
- Plataforma SaaS (Shopify).
- CMS basado en plugins (WordPress + WooCommerce).

Aunque todas permiten venta en línea, ninguna está diseñada específicamente para optimizar la operación de una licorera hiperlocal con reglas de negocio simplificadas.

El proyecto E-commerce LaLico se diferencia al:

- Diseñarse exclusivamente para el municipio de Itagüí.
- Implementar reglas claras como domicilio fijo.
- Permitir carga directa de comprobante de pago.
- Reducir dependencia de WhatsApp.
- Mantener control total sobre arquitectura y evolución futura.

El objetivo no es competir por volumen nacional, sino por eficiencia operativa local y reducción de carga manual en el proceso de pedidos.



## SECCIÓN 3: USER STORY MAPPING Y BACKLOG DEL PRODUCTO

### Story Mapping

El User Story Mapping se realizó en Canva siguiendo las necesidades del cliente que fueron comentadas en las reuniones iniciales con el PO.

<img width="960" height="540" alt="User Story Mapping - Vista General" src="https://github.com/user-attachments/assets/6aa314bb-e156-49b9-87de-bd893d1701de" />

Se adjunta el [enlace](https://www.canva.com/design/DAHASqk6uY8/NMQlKnD22bAXxqWGN_Y_bw/edit?utm_content=DAHASqk6uY8&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton) en Canva para una mejor visualización.

## Backlog

Se puede encontrar en la sección de [Projects](https://github.com/users/masalgaro/projects/2/views/1) de este mismo repositorio.

## Sprint 1 Planning

Se incluye dentro del mismo backlog y en la segunda página del User Story Mapping.

En concreto, la planeación del Sprint 1 es la siguiente:

<img width="1398" height="445" alt="image" src="https://github.com/user-attachments/assets/8503f270-a630-4093-acfa-22bd8eca02cf" />

## DISEÑO DE LA ARQUITECTURA

### Alcance del MVP

Incluye:
- Sitio web corporativo
- Catálogo de productos
- Sistema de pedidos
- Panel administrativo

No incluye:
- Integración con ERP
- Automatización de redes sociales
- Aplicación móvil

---

# Sprint 0 – Definición del Producto  
**Proyecto:** Página Web E-commerce – Licorera *La Lico*

En este Sprint 0 el equipo se enfoca en la **definición del producto**, su alcance y el entendimiento del dominio del negocio.  
No se esperan avances a nivel de desarrollo, únicamente documentación y organización del proyecto en la herramienta de gestión.

---

## Alcance del MVP

El **Producto Mínimo Viable (MVP)** corresponde a una página web tipo **e-commerce informativo** para la licorera *La Lico*, cuyo objetivo es mostrar los productos disponibles y facilitar el proceso de compra mediante **transferencia bancaria y contacto directo**.

### Incluye
- Página de inicio con información general de la licorera.
- Catálogo de productos organizado por **categorías**.
- Sección **“Sobre La Lico”** con información del negocio.
- Sección **“Cómo comprar / Dónde transferir”** con instrucciones de pago.
- Diseño **responsive** (móvil y escritorio).

### No incluye
- Pagos en línea automatizados.
- Registro o autenticación de usuarios.
- Gestión avanzada de inventario.
- Módulo administrativo (considerado como posible mejora en futuros sprints).

---

## Dimensiones del Sistema

- **Usuarios concurrentes esperados:** 10 a 50.
- **Usuarios totales estimados:** clientes locales de la licorera.
- **Peticiones por segundo:** menos de 20.
- **Tiempo de respuesta esperado:**
  - Carga inicial: ≤ 3 segundos.
  - Navegación interna: ≤ 2 segundos.

---

## Requisitos No Funcionales

### Usabilidad
- Interfaz clara e intuitiva.
- Navegación sencilla entre categorías.
- Acceso a la información sin necesidad de registro.

### Accesibilidad
- Buen contraste de colores.
- Tipografía legible.
- Compatible con dispositivos móviles.

### Seguridad
- No se almacenan datos sensibles de pago.
- Uso de conexión segura (HTTPS).
- La información de pago se limita a mostrar datos de transferencia.

### Disponibilidad
- Disponibilidad esperada del 95%.
- No se requiere alta tolerancia a fallos debido al bajo tráfico esperado.

### Escalabilidad
- Diseño preparado para futuras ampliaciones:
  - Módulo administrativo.
  - Gestión de inventario.
  - Integración de pasarela de pagos.
  - Base de datos de clientes.

---

## Modelado del Dominio (MVP sin login)

### Decisión de diseño
En el MVP no habrá inicio de sesión ni registro. Por lo tanto, no se modela una entidad `Usuario/Cliente`.
Los datos necesarios para la entrega (nombre, teléfono y dirección) se almacenan en la entidad `Pedido`.

---

### Entidades principales

#### Licorera (Configuración del sitio)
Representa la información institucional y configuración general del negocio.
- nombre
- descripcion
- telefono
- direccion
- redes_sociales
- horarios

#### Categoria
Agrupa productos por tipo.
- id
- nombre
- descripcion

#### Producto
Representa un artículo vendible dentro del catálogo.
- id
- nombre
- descripcion
- precio
- imagen_url
- disponible (boolean)
- categoria_id (FK)

#### Pedido
Representa una solicitud de compra a domicilio.
- id
- fecha_creacion
- estado (Pendiente de verificación, Confirmado, En preparación, Despachado, Entregado, Cancelado)
- metodo_pago (Nequi, Bancolombia, QR, Efectivo)
- nombre_cliente
- telefono_cliente
- direccion_entrega
- subtotal
- costo_domicilio (fijo: 6000)
- total

#### ItemPedido
Representa cada producto dentro de un pedido.
- id
- pedido_id (FK)
- producto_id (FK)
- cantidad
- precio_unitario

#### ComprobantePago
Representa la evidencia de transferencia cargada por el cliente.
- id
- pedido_id (FK)
- archivo_url
- fecha_subida
- estado_validacion (Pendiente, Validado, Rechazado)
- observacion (opcional)

---

### Relaciones

- Categoria 1 --- * Producto
- Pedido 1 --- * ItemPedido
- Producto 1 --- * ItemPedido
- Pedido 0..1 --- 1 ComprobantePago

---

### Reglas de negocio relacionadas (MVP)

- Cobertura de domicilios: Itagüí
- Costo de domicilio fijo: $6.000
- Horario de domicilios: viernes y sábado después de las 8:00 PM
- Actualización de productos y precios: semanal, cada lunes
---

## Diagrama del Dominio

> El diagrama entidad–relación / clases se adjunta como imagen.

![WhatsApp Image 2026-02-08 at 11 45 45 PM](https://github.com/user-attachments/assets/f7ea97ff-5c43-483a-a65a-934a0cb37f95)

<!-- ![Diagrama] -->

## Descripción de los componentes del sistema (MVP)

### 1) Frontend Cliente (Web pública)

**Responsabilidad:** mostrar la licorera (info), catálogo por categorías, búsqueda, carrito y checkout.
**Funciones clave:**

* Listar productos/categorías y disponibilidad.
* Carrito (agregar/quitar/cantidades).
* Checkout: datos de entrega + selección de método de transferencia + subir comprobante.
  **Integra con:** API Backend (catálogo, pedidos, upload comprobante).

### 2) Frontend Administrador (Panel)

**Responsabilidad:** operar el negocio sin WhatsApp manual.
**Funciones clave:**

* Login admin.
* CRUD de productos (precio, disponibilidad, categorías, imágenes).
* Ver pedidos, ver comprobantes, cambiar estados (pendiente/confirmado/prep/despachado/entregado/cancelado).
  **Integra con:** API Backend (admin endpoints).

### 3) API Backend (Aplicación / Servidor)

**Responsabilidad:** lógica de negocio y orquestación.
**Funciones clave:**

* Exponer endpoints REST/GraphQL (según stack).
* Validar reglas: domicilio fijo ($6.000), cobertura/horarios, +18 (check y política), estados del pedido.
* Manejar autenticación y autorización (admin).
* Registrar pedidos, items, cliente, estado, y referencia al comprobante.
  **Integra con:** Base de datos, almacenamiento de archivos, servicio de notificaciones.

### 4) Servicio de Catálogo (módulo dentro del backend)

**Responsabilidad:** productos y categorías.
**Datos:** Producto(id, nombre, precio, categoría, imagen, disponibilidad).
**Operaciones:** listar/buscar/filtrar; admin CRUD.

### 5) Servicio de Pedidos (módulo dentro del backend)

**Responsabilidad:** ciclo de vida del pedido.
**Datos:** Pedido, OrderItems, Customer (nombre/teléfono/dirección), estado, costo domicilio.
**Operaciones:** crear pedido, calcular total, asignar estado inicial, historial de estados.

### 6) Servicio de Pagos por Transferencia (módulo)

**Responsabilidad:** **no procesa pagos**, solo gestiona “evidencia de transferencia”.
**Operaciones:** recibir carga de comprobante, asociarlo al pedido, exponerlo al admin para verificación.
**Integraciones:** almacenamiento de archivos (S3/Supabase/Cloudinary/etc.).
**Nota:** no guardar datos sensibles; solo imagen/archivo y metadatos mínimos.

### 7) Almacenamiento de Archivos (Comprobantes e Imágenes)

**Responsabilidad:** guardar imágenes de productos y comprobantes.
**Ejemplos:** S3, Cloudinary, Supabase Storage, Firebase Storage.
**Salida:** URL segura (idealmente con control de acceso para comprobantes).

### 8) Base de Datos

**Responsabilidad:** persistencia central.
**Tablas típicas:** products, categories, orders, order_items, customers, payment_proofs, admin_users, order_status_history.
**Ejemplo:** PostgreSQL/MySQL.

### 9) Servicio de Notificaciones (opcional pero útil)

**Responsabilidad:** avisos de “pedido creado” / “pedido verificado” al negocio o al cliente.
**Canales:** WhatsApp (vía proveedor), email, SMS.
**MVP realista:** al menos notificación interna al admin (dashboard) y opcional WhatsApp al negocio.

### 10) Integraciones externas (pasivas)

* **Nequi / Bancolombia / QR:** el sistema **solo muestra instrucciones**; no integra pago automático en MVP.
* **WhatsApp:** solo para notificaciones (si lo implementan).

## Diagrama de componentes del sistema
<img width="2230" height="527" alt="Untitled diagram-2026-02-10-131551" src="https://github.com/user-attachments/assets/1a49c4e3-33ee-4ed5-8d99-d5b11058a2dd" />

---
# Arquitectura Headless (Shopify como motor de commerce)

> Objetivo: tener un *frontend 100% custom* (UX/SEO/performance) mientras Shopify maneja lo pesado y sensible: *catálogo, carrito, checkout, pagos, impuestos, shipping, PCI*.

---

## 1) Componentes

### 1.1 Frontend (Headless Storefront)
*Recomendado:* Next.js (SSR/ISR) o Shopify Hydrogen.

*Responsabilidades*
- UI/UX custom (Home, PLP, PDP, CMS pages, Search, Cart)
- Render SSR/ISR para SEO y performance
- Integración con Storefront API (GraphQL)
- Generar/actualizar carrito
- Redirigir al checkout hosted de Shopify usando checkoutUrl

*Tecnologías típicas*
- Next.js + React + Tailwind/shadcn (o Hydrogen + Remix)
- CDN/Edge caching (Vercel/Cloudflare)
- Analytics (GA4, Segment, PostHog)

---

### 1.2 Shopify (Motor de commerce)
*Piezas clave*
- *Storefront API:* productos, colecciones, carrito, buyer identity, checkoutUrl
- *Checkout (hosted):* pagos, impuestos, envíos, seguridad PCI
- *Admin API:* operaciones internas (órdenes, fulfillment, inventario)
- *Metafields / Metaobjects:* datos custom por producto/categoría/contenido
- *Functions / Extensions:* reglas nativas (descuentos, personalización de checkout según plan)

---

### 1.3 Backend propio (BFF / Servicios)
*Rol:* concentrar la lógica empresarial y las integraciones que no deben vivir en el frontend.

*Responsabilidades*
- Integraciones: ERP/OMS/WMS/CRM/DIAN/etc.
- Reglas de negocio: pricing especial, cupos, políticas, SLA, validaciones
- Orquestación de eventos (order paid/fulfilled/refunded)
- Gestión de secretos y tokens (Admin API)
- Rate limiting + caching server-side + observabilidad

*Patrones recomendados*
- BFF (Backend-for-Frontend): endpoints “a la medida” del frontend
- Cola/event bus para procesamiento asíncrono (SQS/PubSub/Rabbit/Redis Streams)

---

### 1.4 Webhooks + Procesamiento asíncrono
Shopify notifica eventos → tu backend valida firma HMAC → encola → workers procesan.

*Eventos típicos*
- orders/create, orders/paid, orders/fulfilled, refunds/create
- inventory_levels/update
- products/update

---

## 2) Flujos principales

### 2.1 Navegación de catálogo
1. Frontend consulta *Storefront API* (productos/colecciones/metafields)
2. Render SSR/ISR + cache en CDN

### 2.2 Carrito
1. Frontend crea/actualiza carrito por *Storefront API*
2. Guarda cartId (cookie/localStorage) + buyer identity si aplica
3. Muestra disponibilidad/precio (ideal con caching y revalidación)

### 2.3 Checkout
1. Usuario hace clic “Pagar”
2. Frontend obtiene checkoutUrl del carrito (Storefront API)
3. Redirige a *Shopify hosted checkout*
4. Pago y confirmación dentro de Shopify

### 2.4 Post-compra (event-driven)
1. Shopify dispara webhook (ej. orders/paid)
2. Backend valida HMAC y encola evento
3. Worker:
   - sincroniza con ERP/OMS
   - emite factura/DIAN si aplica
   - dispara notificaciones (email/WhatsApp)
   - registra trazabilidad

---

## 3) Diagrama (alto nivel)

```mermaid
flowchart LR
  U[Usuario] --> FE[Frontend Headless<br/>Next.js / Hydrogen]
  FE --> CDN[CDN / Edge Cache]
  FE --> SF[Shopify Storefront API<br/>GraphQL]
  FE -->|Redirect| CO[Shopify Checkout<br/>Hosted]

  subgraph Shopify
    SF
    CO
    ADM[Admin API<br/>GraphQL]
    MF[Metafields/Metaobjects]
    FN[Shopify Functions]
    EXT[Extensions]
  end

  BE[Backend / BFF<br/>Reglas + Integraciones] <--> ADM
  Shopify -->|Webhooks| BE

  BE --> Q[(Queue/Event Bus)]
  Q --> W[Workers]
  W --> INT[ERP / OMS / WMS / DIAN / CRM]
