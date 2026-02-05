# Documentación del Proyecto — LaLico

## SECCIÓN 1 — Generalidades del Proyecto

### 1. Descripción del problema y solución

#### Problema
La licorería objeto del proyecto opera como un negocio local sin presencia digital estructurada, lo que limita su alcance a clientes presenciales. El catálogo de productos no se encuentra centralizado en una plataforma digital y el proceso de pedidos se realiza de forma informal a través de redes sociales, mensajes de WhatsApp o de manera verbal en el establecimiento, lo cual dificulta la gestión de ventas, la visibilidad de productos y la experiencia del cliente.

#### Solución
Se propone el desarrollo de una aplicación web tipo e-commerce que permita digitalizar el catálogo de productos, ofrecer información institucional del negocio y habilitar un sistema de gestión de pedidos en línea. La plataforma incluirá un panel administrativo que permita al propietario gestionar productos, precios y pedidos, mejorando la organización interna y la experiencia de compra de los clientes.

---

### 2. Personas y roles del proyecto

| Nombre | Rol | Responsabilidad |
|--------|-----|-----------------|
| Kevin Pabón | Scrum Master | Gestión del proceso |
| Miguel Ángel Gómez | Backend | Desarrollo API y base de datos |
| Mateo Lopera | Frontend | Desarrollo de interfaces |
| David Quintero | UX/UI | Diseño de mockups |

Nota: Pendiente incluir fotografías de los integrantes.

---

### 3. Público objetivo y contexto

#### Usuarios del sistema
- Cliente final: Persona que compra granizados, licores, cócteles y snacks.
- Administrador/Dueño: Persona encargada de gestionar productos y pedidos.

#### Contexto de uso del sistema
El sistema será utilizado principalmente desde dispositivos móviles por parte de los clientes. El administrador accederá al sistema desde computador o dispositivo móvil con conexión a internet.

#### Sistemas que interactúan
- Navegador web
- Servicio de mensajería (WhatsApp)
- Pasarela de pago (integración futura)

Pendiente: Diagrama de contexto.

---

### 4. Proceso de interacción

#### Flujo del Cliente
1. Ingresa al sitio web  
2. Explora el catálogo  
3. Agrega productos al carrito  
4. Realiza el pedido  
5. Recibe confirmación  

#### Flujo del Administrador
1. Inicia sesión  
2. Crea o edita productos  
3. Revisa pedidos  
4. Cambia estado del pedido  

---

### 5. Glosario

| Término | Descripción |
|---------|------------|
| Carrito | Lista temporal de productos seleccionados |
| Checkout | Proceso final de compra |
| Pedido | Solicitud formal de productos |
| Panel administrativo | Interfaz para gestión del negocio |
| Panel de control | Vista privada para administración del sistema |
| MVP | Producto mínimo viable |
| Catálogo | Lista de productos disponibles |
| Producto configurable | Producto con opciones como tamaño o sabor |

---

## SECCIÓN 2 — Determinación de necesidades

### Requisitos funcionales (Elicitación inicial)

- Técnica utilizada: Entrevista semiestructurada  
- Participantes: Equipo de desarrollo y dueño del negocio  
- Fecha: Primera reunión con el cliente  
- Resultado: Identificación preliminar de necesidades del negocio  
- Pendiente: Validación y refinamiento tras la próxima reunión  

---

### Análisis de la competencia

| Aplicación | Empresa | Diferencia clave |
|------------|---------|------------------|
| La Licorera | La Licorera | Enfoque masivo, no personalizado |
| Licores Medellín | Distribuidora local | Mayorista, no enfocado en bebidas preparadas |
| Novili | Novili SAS | Especializado en vinos, no en productos mixtos |

---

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

### Dimensiones del sistema

- Usuarios simultáneos estimados: 10–30  
- Productos en catálogo: 50–150  
- Pedidos diarios estimados: 20–40  
- Tiempo de respuesta esperado: menor a 3 segundos  

---

### Requisitos no funcionales

- Diseño responsive  
- Seguridad básica  
- Usabilidad intuitiva  
- Buen rendimiento  

---

### Modelado del dominio

Entidades principales:
- Usuario  
- Producto  
- Categoría  
- Pedido  
- ItemPedido  

---

### Componentes técnicos

| Componente | Tecnología |
|-----------|------------|
| Frontend | React / Next.js |
| Backend API | Node.js |
| Base de datos | PostgreSQL |
| Notificaciones | WhatsApp |

Justificación:
La arquitectura separa frontend y backend para facilitar mantenibilidad y escalabilidad. La API REST gestiona la comunicación entre cliente y servidor, mientras que la base de datos relacional garantiza integridad de datos.

---

## DISEÑO DE INTERFACES (Mockups)

Pantallas mínimas requeridas:
- Home  
- Catálogo  
- Detalle de producto  
- Carrito  
- Checkout  
- Panel administrativo  

Los mockups serán desarrollados como prototipos interactivos utilizando herramientas como Figma.
