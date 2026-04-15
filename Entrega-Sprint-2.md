# Entrega Sprint 2 — La Lico

---

# 1. Caso de Negocio — Segunda Versión

## 4. Finanzas

### Presupuesto Pre-Operación

Costos estimados para llevar el producto al mercado, considerando que el 
negocio ya cuenta con infraestructura física establecida.
### Presupuesto Pre-Operación

| Rubro | Unidad | Costo Unitario | Cantidad | Subtotal |
|---|---|---|---|---|
| **PERSONAL** | | | | |
| Desarrollo de software (4 desarrolladores × 4 meses) | Mes/persona | $0 | 16 | $0 |
| **EQUIPOS** | | | | |
| Computadores (propios del equipo) | Unidad | $0 | 4 | $0 |
| **LICENCIAS Y ACTIVOS DIGITALES** | | | | |
| Dominio .com (1 año) | Año | $55.000 | 1 | $55.000 |
| Hosting — DigitalOcean Droplet básico | Mes | $25.000 | 4 | $100.000 |
| Almacenamiento de imágenes (media files) | Mes | $15.000 | 4 | $60.000 |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | |
| Registro de marca ante SIC | Trámite | $1.325.000 | 1 | $1.325.000 |
| **PUBLICIDAD** | | | | |
| Pauta inicial en Instagram/Meta | Campaña | $200.000 | 1 | $200.000 |
| Diseño de piezas gráficas | Paquete | $300.000 | 1 | $300.000 |
| **TOTAL** | | | | **$2.040.000** |

> Nota: El desarrollo fue realizado por estudiantes universitarios como 
> proyecto académico, por lo que el costo de personal es $0 en esta fase.
> En una operación real, este rubro sería el más significativo.

---

## 5. Riesgos

### Inventario de Riesgos

| Código | Riesgo | Descripción |
|---|---|---|
| R1 | Caída del servidor | El servicio de hosting presenta downtime, dejando la tienda inaccesible durante pedidos activos |
| R2 | Pérdida de base de datos | Corrupción o eliminación accidental del archivo SQLite en producción |
| R3 | Fallo en subida de comprobantes | El cliente no puede adjuntar el comprobante de transferencia por error en la carga de archivos |
| R4 | Saturación de pedidos simultáneos | Múltiples pedidos concurrentes generan condiciones de carrera en el inventario atómico |
| R5 | Abandono del equipo de desarrollo | Un integrante clave deja el proyecto sin transferir conocimiento |
| R6 | Rechazo del cliente final (Sebastián) | El dueño del negocio no adopta la herramienta por curva de aprendizaje |
| R7 | Cambio de requisitos tardío | El cliente solicita cambios estructurales en sprints avanzados |

---

### Matriz de Probabilidad e Impacto

|  | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | | | | | |
| **Muy Probable** | | R5 | R6, R7 | | |
| **Posible** | | | R3, R4 | R1 | |
| **Poco Probable** | | | | R2 | |
| **Raro** | | | | | |

---

### Matriz RACI

| Actividad | Product Owner (Sebastián) | Scrum Master / Tech Lead (Kevin) | Dev Team (Miguel, Mateo, David) |
|---|---|---|---|
| 1. Identificar riesgos | C | R/A | C |
| 2. Priorizar riesgos | I | A | R |
| 3. Definir estrategias de mitigación | I | A/R | C |
| 4. Monitorear riesgos activos | I | R | I |
| 5. Escalar riesgo crítico | A | R | I |

---

### Estrategias de Mitigación

| Código | Estrategia |
|---|---|
| R1 | Migrar de SQLite a PostgreSQL en producción + configurar backups automáticos diarios en DigitalOcean. Monitorear uptime con UptimeRobot (gratuito). |
| R2 | Implementar backup automático del archivo de base de datos cada 24 horas hacia almacenamiento externo (DigitalOcean Spaces o Google Drive). |
| R3 | Validar formato y tamaño de archivo en frontend antes del envío. Implementar reintentos automáticos y mensaje claro de error al usuario. |
| R4 | El sistema ya implementa `transaction.atomic()` en Django para control de inventario. Monitorear con logs en producción. |
| R5 | Documentación técnica completa en Wiki y CLAUDE.md. Todo el código en repositorio compartido con acceso de todos los integrantes. |
| R6 | Sesiones de demo con el cliente al final de cada sprint. Manual de usuario simple con capturas de pantalla. |
| R7 | Gestión de cambios mediante backlog priorizado. Cambios tardíos se agregan al siguiente sprint, no al actual. |

---

# 2. Desarrollo MVP V2

## Historias de Usuario — Sprint 2

### Implementadas por Kevin y Miguel

| HU | Descripción | Responsable | Estado |
|---|---|---|---|
| HU-13 | Buscar por categorías en el catálogo | Miguel | ✅ Completada |
| HU-15 | Agregar categorías a productos | Kevin | ✅ Completada |
| HU-17 | Ver cantidad de stock en producto | Kevin | ✅ Completada |
| HU-18 | Incluir información del cliente en pedido a domicilio | Miguel | ✅ Completada |
| HU-19 | Editar categorías de productos existentes | Kevin | ✅ Completada |
| HU-22 | Eliminar categorías de productos | Kevin | ✅ Completada |

### Implementadas por Mateo y David

| HU | Descripción | Responsable | Estado |
|---|---|---|---|
| HU-16 | Agregar ofertas con rango de fechas y descuentos | Mateo + David | 🔄 En progreso |
| HU-20 | Editar ofertas existentes | Mateo + David | 🔄 En progreso |
| HU-21 | Listar ofertas activas para el cliente | Mateo + David | 🔄 En progreso |
| HU-23 | Eliminar ofertas | Mateo + David | 🔄 En progreso |

---

## Gestión Técnica del Desarrollo

### Estrategia de Ramas (Branching Strategy)

Se mantiene la estrategia Trunk-Based Development con Squash and Merge 
establecida en el Sprint 1.

Para el Sprint 2 se creó la rama:
`feature/sprint2-calidad-pedidos`

Todos los integrantes trabajan sobre esta rama. Al finalizar el sprint 
se integrará a `main` mediante un único Squash and Merge desde GitHub,
manteniendo el historial lineal y limpio.

### Correcciones de Calidad Aplicadas

En respuesta a la observación del profesor (*"No lo vi"* en criterio 3.1 y 3.2):

**Backend — Ruff**
```bash
$ python -m ruff check .
All checks passed!
```

**Frontend — ESLint**
```bash
$ npm run lint
✓ 0 errors, 0 warnings
```

**Causa raíz del fallo en Sprint 1:** `eslint.config.js` no tenía configurado 
`eslint-plugin-react`, por lo que ESLint no reconocía componentes usados en JSX 
como variables utilizadas. Corregido añadiendo `react/jsx-uses-vars`.

**Commits de corrección:**
- `fix(frontend): resolve all ESLint errors - remove unused imports and variables`
- `fix(eslint): remove motion hacks and configure React plugin for JSX detection`
- `fix(ventas): correct order total display and clean up OrdersAdminPage`

### Estándares de Calidad

Ver archivo `CALIDAD.md` en la raíz del repositorio para la documentación 
completa de convenciones de nombramiento y configuración de herramientas.

**Backend (Python):** `snake_case` funciones, `PascalCase` clases, 
`UPPER_SNAKE_CASE` constantes. Enforced por Ruff con reglas N801, N802, N803.

**Frontend (JavaScript/JSX):** `camelCase` funciones, `PascalCase` componentes.
Enforced por ESLint + Prettier (100 chars, 4 espacios, single quotes).

---

## Commits Relevantes del Sprint 2

| Commit | Descripción |
|---|---|
| `feat(sprint2): implement HU13, HU15, HU17, HU18, HU19, HU22` | HU implementadas por Kevin y Miguel |
| `fix(frontend): resolve all ESLint errors` | Corrección calidad Sprint 1 |
| `fix(eslint): configure React plugin for JSX detection` | Corrección causa raíz ESLint |
| `fix(ventas): correct order total display and clean up OrdersAdminPage` | Fix panel admin pedidos |

---

# 3. Protocolo de Pruebas de Usabilidad

> **Nota:** El protocolo se planea en el Sprint 2. 
> La ejecución se realizará durante el Sprint 3.

## Nombre del Proyecto
La Lico — Plataforma B2C de licores y snacks, Itagüí

## Objetivo Principal
Evaluar la usabilidad de la aplicación web La Lico para garantizar una 
experiencia eficaz, eficiente y satisfactoria para los usuarios finales, 
tanto clientes como administrador del negocio.

---

## Logística de la Prueba

- **Lugar:** Barrio Calatrava, Itagüí — sede del negocio La Lico
- **Fecha:** A definir en Sprint 3
- **Duración:** 45 minutos por sesión aproximadamente
- **Personas:**
  - 2 moderadores (integrantes del equipo — Kevin y Miguel)
  - 1 observador tomando notas (integrante del equipo)
  - 3 a 5 usuarios de prueba (clientes reales o potenciales del sector)
- **Equipos:**
  - 1 computador con la aplicación corriendo localmente
  - Cronómetro (celular)
  - Grabación de pantalla (OBS o herramienta similar)

---

## Flujo de Actividades de una Sesión

1. Adecuación del equipo y verificación técnica (servidores corriendo, 
   datos de prueba cargados).
2. Contextualización del usuario: explicar que se evalúa la aplicación, 
   no al usuario. No hay respuestas correctas ni incorrectas.
3. Ejecución de la sesión: realización de tareas y preguntas asociadas.
4. Aplicación del cuestionario SUS al finalizar todas las tareas.
5. Agradecimiento al usuario por su participación.

---

## Hipótesis, Tareas y Preguntas

### Hipótesis 1: Proceso de compra sin fricción

**Hipótesis:** Si el flujo de compra está bien señalizado, el usuario 
podrá agregar un producto al carrito y completar el checkout con 
información de domicilio en menos de 3 minutos sin ayuda externa.

**Pregunta previa:**
- ¿Has comprado alguna vez en una tienda virtual? ¿Cómo fue tu experiencia?

**Tarea:**
> Escenario: Quieres pedir una Cerveza Águila Latón 473ml a domicilio 
> en tu dirección. Tienes dinero para pagar en efectivo.
>
> Instrucción: Realiza el pedido completo desde la tienda, incluyendo 
> tu dirección y número de teléfono.

**Preguntas posteriores:**
- ¿Hubo algún paso donde no supiste qué hacer? ¿Cuál?
- ¿La información que te pedía el formulario era clara?

**Criterio de evaluación:**
- 3 de 5 usuarios completan la tarea en menos de 3 minutos sin pedir ayuda.
- 3 de 5 usuarios no cometen errores en el formulario de domicilio.

---

### Hipótesis 2: Búsqueda por categorías eficiente

**Hipótesis:** Si las categorías están bien etiquetadas y visibles, 
el usuario encontrará productos de una categoría específica en 
menos de 30 segundos.

**Pregunta previa:**
- Cuando buscas algo en una tienda online, ¿cómo lo buscas normalmente?

**Tarea:**
> Escenario: Solo quieres ver los rones disponibles en la tienda.
>
> Instrucción: Encuentra todos los productos de la categoría "Rones" 
> sin usar la barra de búsqueda por nombre.

**Preguntas posteriores:**
- ¿Fue fácil encontrar la categoría?
- ¿Cambiarías algo de cómo están organizados los productos?

**Criterio de evaluación:**
- 4 de 5 usuarios completan la tarea en menos de 30 segundos.

---

### Hipótesis 3: Visibilidad del stock

**Hipótesis:** Si el stock del producto es visible y comprensible en 
la vista de catálogo, el usuario identificará si un producto está 
disponible o agotado sin necesidad de intentar agregarlo al carrito.

**Pregunta previa:**
- ¿Te ha pasado querer comprar algo en línea y que te digan que no hay 
  disponibilidad solo hasta el final del proceso?

**Tarea:**
> Escenario: Antes de decidir qué pedir, quieres saber qué productos 
> están disponibles y cuáles están agotados.
>
> Instrucción: Sin agregar nada al carrito, dinos si hay algún producto 
> agotado en la tienda y cuántas unidades hay de Aguardiente Antioqueño.

**Preguntas posteriores:**
- ¿Fue fácil encontrar esa información?
- ¿Dónde buscaste primero?

**Criterio de evaluación:**
- 4 de 5 usuarios identifican correctamente el stock en menos de 20 segundos.

---

### Hipótesis 4: Proceso de pago por transferencia comprensible

**Hipótesis:** Si las instrucciones de pago por transferencia son claras 
y el proceso de subir el comprobante es intuitivo, el usuario completará 
el pago sin confusión en menos de 2 minutos.

**Pregunta previa:**
- ¿Has pagado alguna vez por transferencia bancaria en una tienda online?

**Tarea:**
> Escenario: Quieres pagar tu pedido por transferencia bancaria 
> con Bancolombia.
>
> Instrucción: Selecciona transferencia como método de pago, 
> revisa los datos bancarios y sube una imagen cualquiera como 
> si fuera tu comprobante.

**Preguntas posteriores:**
- ¿Los datos bancarios estaban claros y fáciles de encontrar?
- ¿Sabías en qué momento debías subir el comprobante?

**Criterio de evaluación:**
- 3 de 5 usuarios completan la tarea en menos de 2 minutos.
- 3 de 5 usuarios no necesitan releer las instrucciones más de una vez.

---

### Hipótesis 5: Satisfacción general con la experiencia

**Hipótesis:** Si la interfaz es visualmente consistente y fácil de 
navegar, los usuarios reportarán una experiencia positiva con un 
puntaje SUS igual o superior a 68.

**Criterio de evaluación:**
- Puntaje SUS promedio ≥ 68 puntos sobre 100.

---

## Cuestionario SUS — System Usability Scale

*Aplicar al finalizar todas las tareas.*  
*Escala: 1 (Totalmente en desacuerdo) → 5 (Totalmente de acuerdo)*

| # | Afirmación | Tipo |
|---|---|---|
| 1 | Me gustaría usar esta aplicación con frecuencia | Normal |
| 2 | Encontré la aplicación innecesariamente compleja | Inversa |
| 3 | Consideré que la aplicación era fácil de usar | Normal |
| 4 | Necesité ayuda de alguien para usar la aplicación | Inversa |
| 5 | Las funciones de la aplicación estaban bien integradas | Normal |
| 6 | Me pareció que la aplicación tenía demasiada inconsistencia | Inversa |
| 7 | Aprendí a usar la aplicación rápidamente | Normal |
| 8 | Encontré la aplicación engorrosa de usar | Inversa |
| 9 | Me sentí seguro usando la aplicación | Normal |
| 10 | Necesité aprender muchas cosas nuevas antes de poder usarla | Inversa |

**Cálculo del puntaje:**
`Score = (Σ puntos ajustados − 10) × 2.5`

- Ítems normales: puntaje directo (1–5)
- Ítems inversos: puntaje invertido (5 − valor + 1)
- Resultado ≥ 68 → experiencia positiva ✅

---

# 4. Ceremonias

> *Esta sección se completa durante el Sprint 2.*

## Sprint Planning
*Pendiente — evidencias en progreso*

## Dailies
*Pendiente — evidencias en progreso*

## Sprint Review con el cliente
*Reunión agendada con Sebastián — jueves de esta semana*

## Retrospectiva Sprint 1
*En la reunión con el profesor Sebastián la dió*

---

# 5. Pruebas Automáticas de Software

> *Esta sección se completa al final del Sprint 2.*