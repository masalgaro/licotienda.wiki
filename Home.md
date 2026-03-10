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
8. El sistema mostrará un mensaje indicando que el pedido ha sido registrado y será procesado una vez el pago sea verificado por el administrador.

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
| RF13 | El sistema debe permitir realizar compras sin necesidad de registro obligatorio |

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

<img width="1920" height="800" alt="User Story Mapping - Vista General" src="https://github.com/user-attachments/assets/cee7e160-5263-4895-b177-9ffffcc63549" />

Se adjunta el [enlace](https://www.canva.com/design/DAHASqk6uY8/NMQlKnD22bAXxqWGN_Y_bw/edit?utm_content=DAHASqk6uY8&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton) en Canva para una mejor visualización.

## Backlog

Se puede encontrar en la sección de [Projects](https://github.com/users/masalgaro/projects/2/views/1) de este mismo repositorio.

## Sprint 1 Planning

Se incluye dentro del mismo backlog y en la segunda página del User Story Mapping.

En concreto, la planeación del Sprint 1 es la siguiente:

<img width="1863" height="400" alt="image" src="https://github.com/user-attachments/assets/1f0b9119-dccc-4701-a867-e6264f5f8909" />

## DISEÑO DE LA ARQUITECTURA

### Definición del MVP – Versión 1

El **Producto Mínimo Viable (MVP V1)** corresponde a la primera versión funcional del sistema orientada a validar el flujo completo de pedido a domicilio con pago por transferencia y verificación manual.

Este MVP busca reducir la dependencia operativa de WhatsApp y centralizar la gestión de pedidos dentro de una plataforma web estructurada.

####  Funcionalidades Incluidas

- Compra sin registro obligatorio para el cliente.
- Autenticación básica para administrador.
- Visualización del catálogo organizado por categorías.
- Búsqueda y filtrado de productos.
- Carrito de compras.
- Generación de pedido a domicilio.
- Cálculo automático de domicilio fijo ($6.000).
- Ingreso de datos de entrega.
- Selección de método de pago por transferencia (Nequi, Bancolombia, QR).
- Carga de comprobante de pago.
- Panel administrativo para:
  - Gestión de productos (CRUD).
  - Actualización de precios y disponibilidad.
  - Validación manual de comprobantes.
  - Cambio de estado del pedido.

####  Funcionalidades NO Incluidas en este MVP

- Integración automática con pasarelas de pago.
- Integración con ERP (Sigo).
- Aplicación móvil nativa.
- Automatización de marketing o redes sociales.
- Notificaciones automáticas avanzadas.

####  Supuestos del MVP

- La validación del pago es manual.
- El inventario no se sincroniza automáticamente.
- La cobertura se limita a domicilios en Itagüí.

## Modelado del Dominio – MVP V1

### Decisión de diseño
En el MVP no habrá registro obligatorio para los clientes. 
Los usuarios podrán realizar compras directamente ingresando sus datos en el proceso de checkout.

El inicio de sesión estará disponible únicamente para el administrador del sistema.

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
### Componentes principales del sistema

El sistema está compuesto por los siguientes componentes principales:

#### Frontend (Aplicación Web)

El frontend será una aplicación web desarrollada en **React**, responsable de:

- mostrar el catálogo de productos
- gestionar el carrito de compras
- permitir el proceso de checkout
- capturar los datos del cliente
- permitir la carga del comprobante de pago

El frontend consumirá la API expuesta por el backend mediante solicitudes HTTP.

---

#### Backend (API)

El backend será desarrollado en **Django** utilizando **Django REST Framework**.

El backend será responsable de:

- gestionar el catálogo de productos
- registrar pedidos
- calcular totales
- gestionar inventario
- validar comprobantes de pago
- manejar autenticación del administrador

El backend expondrá una **API REST** consumida por el frontend.

---

#### Base de datos

La base de datos será **PostgreSQL**, gestionada mediante **Supabase**.

Aquí se almacenará la información principal del sistema:

- productos
- categorías
- pedidos
- items de pedido
- comprobantes de pago

---

#### Almacenamiento de archivos

Las imágenes de productos y los comprobantes de pago serán almacenados en **Supabase Storage**.

Esto permitirá almacenar archivos y obtener URLs seguras para su acceso desde la aplicación.

## Stack Tecnológico

El sistema será construido utilizando una arquitectura moderna basada en separación entre frontend, backend y base de datos.

### Frontend

El frontend será desarrollado utilizando **React**, una librería de JavaScript para construir interfaces de usuario dinámicas y basadas en componentes.

React permitirá:

- Construcción de interfaces reutilizables
- Experiencia de usuario fluida
- Integración sencilla con APIs REST
- Adaptación responsive a dispositivos móviles y escritorio

### Backend

El backend será desarrollado con **Django**, un framework web de Python que permite construir aplicaciones seguras y escalables.

Se utilizará **Django REST Framework (DRF)** para exponer una API REST que será consumida por el frontend.

El backend será responsable de:

- gestionar el catálogo de productos
- registrar pedidos
- calcular totales
- gestionar inventario
- validar comprobantes de pago
- manejar autenticación del administrador

### Base de datos

La base de datos será **PostgreSQL**, gestionada mediante **Supabase**.

Supabase permitirá:

- almacenamiento persistente de datos
- escalabilidad sin administración manual de servidores
- acceso seguro a la base de datos

### Almacenamiento de archivos

Las imágenes de productos y los comprobantes de pago serán almacenados utilizando **Supabase Storage**, que permite gestionar archivos y generar URLs seguras para su acceso.

### Control de versiones

El proyecto utilizará **Git y GitHub** para el control de versiones, permitiendo trabajo colaborativo y seguimiento de cambios.

### Comunicación entre servicios

El frontend en React se comunicará con el backend mediante **API REST** utilizando solicitudes HTTP.

### Arquitectura de software

El sistema seguirá un enfoque de arquitectura por capas, separando claramente:

- capa de presentación (React)
- capa de aplicación / API (Django REST)
- capa de persistencia (PostgreSQL)

Esto facilita la mantenibilidad del sistema y permite escalar cada componente de manera independiente.









## Mockups 
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/1c60353b-cec9-4be1-9a8e-18c0b87de0a6" />
<img width="1919" height="1034" alt="image" src="https://github.com/user-attachments/assets/21665364-63c1-4593-a71b-3bfd17fa30d4" />
<img width="1919" height="1033" alt="image" src="https://github.com/user-attachments/assets/a8cabacb-96bb-4543-922a-37e5fdfe90b1" />
<img width="1919" height="1036" alt="image" src="https://github.com/user-attachments/assets/a105bf3a-d2aa-4d00-a014-dde7c7acb2c0" />
<img width="1919" height="1031" alt="image" src="https://github.com/user-attachments/assets/36963ab6-9412-412e-9a42-f8f2bd38ed41" />
<img width="1919" height="1044" alt="image" src="https://github.com/user-attachments/assets/b77f8eb9-acfb-4ca9-9bfe-8c647abc3fdc" />



