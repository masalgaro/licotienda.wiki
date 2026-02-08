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

### 2. Personas y roles del proyecto

| Nombre | Rol | Responsabilidad |
|--------|-----|-----------------|
| Kevin Pabón | Scrum Master | Gestión del proceso y seguimiento del proyecto |
| Miguel Ángel Gómez | Backend | Desarrollo de API y base de datos |
| Mateo Lopera | Frontend | Desarrollo de interfaces y experiencia de usuario en web |
| David Quintero | UX/UI | Diseño de mockups, prototipo y pruebas de usabilidad |

Nota: Pendiente incluir fotografías de los integrantes y correos institucionales.

---

### 3. Público objetivo y contexto

#### Tipos de usuarios
- Cliente final: persona que compra licores, granizados, cócteles o snacks y solicita domicilio.
- Administrador/Dueño (o manager): persona encargada de mantener actualizado el catálogo (precios, disponibilidad) y gestionar pedidos/pagos.

#### Contexto de uso
- Clientes: principalmente desde dispositivos móviles (smartphone) mediante navegador web.
- Administrador: acceso desde computador o dispositivo móvil con internet para actualizar catálogo y gestionar pedidos.

#### Sistemas/software/hardware que interactúan con el sistema
- Navegador web (cliente y administrador).
- WhatsApp (como canal de notificación/confirmación y apoyo operativo).
- Sistemas de pago por transferencia (Nequi, Bancolombia, QR) con carga de comprobante.
- Sistema actual del negocio (Sigo) para ventas/inventario/facturación: no se integra en el MVP, pero se investiga para fases futuras.

Pendiente: Elaborar diagrama de contexto.

---

### 4. Descripción del proceso de interacción

#### Flujo del Cliente (domicilios)
1. Ingresa al sitio web.
2. Explora el catálogo por categorías y/o búsqueda.
3. Agrega productos al carrito.
4. El sistema calcula el total incluyendo domicilio fijo.
5. El cliente completa datos: nombre, teléfono, dirección.
6. El cliente selecciona método de pago por transferencia (Nequi/Bancolombia/QR).
7. El cliente carga el comprobante de pago (si aplica).
8. El sistema registra el pedido y muestra confirmación (y/o notifica por WhatsApp).

#### Flujo del Administrador
1. Inicia sesión en el panel administrativo.
2. Crea/edita productos y actualiza precios.
3. Marca productos como disponibles/agotados.
4. Revisa pedidos entrantes.
5. Verifica comprobantes de pago y cambia el estado del pedido (ej. “Pendiente de verificación” → “Confirmado” → “En preparación” → “Despachado/Entregado”).
6. Mantiene el catálogo actualizado semanalmente (cada lunes, según acuerdo con el cliente).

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

## SECCIÓN 2 — Determinación de necesidades

### 1. Requisitos funcionales (Elicitación de requerimientos)

#### Técnicas utilizadas
- Entrevista semiestructurada con el cliente (dueño/representante del negocio).

#### Participantes
- Cliente (dueño/representante).
- Equipo de desarrollo (integrantes del proyecto).

#### Objetivo de la elicitación
Identificar necesidades operativas, flujo real de ventas (especialmente domicilios), condiciones de pago, reglas de entrega, volumen del catálogo y frecuencia de actualización, para definir el MVP.

#### Hallazgos principales (necesidades identificadas)
- El sistema debe enfocarse en domicilios en el MVP (recogida en tienda queda como fase futura).
- El proceso actual por WhatsApp es manual y consume tiempo; el sistema debe reducir esa carga operativa centralizando el pedido.
- Se requieren métodos de pago sin pasarela con comisión en el MVP: transferencia por Nequi, Bancolombia y/o QR.
- El sistema debe permitir que el cliente cargue comprobante de pago.
- El costo de domicilio es fijo y se aplica al total del pedido.
- La cobertura actual de domicilios se limita principalmente a Itagüí.
- Hay aprox. 260 referencias; se necesita administración ágil de precios y disponibilidad.
- Los precios cambian con frecuencia; se acordó actualización semanal (cada lunes).
- Debe existir un rol/usuario administrador (manager) para mantener catálogo y validar pedidos/pagos.
- El sistema actual del negocio para ventas/inventario/facturación es Sigo; su integración se considera futura.

#### Evidencias
Pendiente adjuntar evidencias en el repositorio (acta, fotos, grabación o enlace) y registrar fecha/hora de la reunión en la Wiki.

---

### 2. Análisis de la competencia

| Aplicación / Sitio | Empresa | Costo | Diferenciador propuesto (nuestra solución) |
|--------------------|---------|------|--------------------------------------------|
| lalicorera.com | La Licorera | No especificado | Enfoque en solución ajustada a operación local (domicilios Itagüí), administración simple y actualización semanal; reducción de atención manual por WhatsApp mediante flujo de pedido y comprobante. |
| licoresmedellin.com | Licores Medellín | No especificado | Enfoque en un catálogo gestionable por el negocio, con reglas locales (domicilio fijo y horarios), y proceso de pago por transferencia con carga de comprobante en el MVP. |
| novili.com | Novili | No especificado | Diferenciación por mezcla de productos (licores + granizados + snacks) y priorización de pedido a domicilio con gestión operativa simplificada. |

Nota: El análisis de competencia puede ampliarse con capturas, lista de funcionalidades comparadas y conclusiones (pendiente).


## SECCIÓN 3: USER STORY MAPPING Y BACKLOG DEL PRODUCTO

### Story Mapping

El User Story Mapping se realizó en Canva siguiendo las necesidades del cliente que fueron comentadas en las reuniones iniciales con el PO.

<img width="1920" height="1080" alt="User Story Mapping - Vista General" src="https://github.com/user-attachments/assets/e7b7621e-d14e-49d8-9fcb-c03584f0d2b7" />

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

