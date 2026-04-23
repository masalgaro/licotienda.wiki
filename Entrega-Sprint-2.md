# Entrega Sprint 2 — La Lico

---

# 1. Caso de Negocio — Segunda Versión

## 4. Finanzas

### Presupuesto Pre-Operación

Costos estimados para llevar el producto al mercado, considerando que el 
negocio ya cuenta con infraestructura física establecida.

#### Costos de Inversión Inicial (únicos, no recurrentes)

| Rubro | Descripción | Costo |
|---|---|---|
| Desarrollo de software | 4 desarrolladores × 4 meses | $0 * |
| Computadores | Equipos propios del equipo de desarrollo | $0 ** |
| Registro de marca ante SIC | Trámite único de propiedad intelectual | $1.325.000 |
| Diseño de piezas gráficas | Paquete inicial de identidad visual | $300.000 |
| Pauta inicial en Instagram/Meta | Campaña de lanzamiento | $200.000 |
| **TOTAL INVERSIÓN INICIAL** | | **$1.825.000** |

> \* El equipo de desarrollo está conformado por cuatro estudiantes de 
> Ingeniería de Sistemas de la Universidad EAFIT que realizan este proyecto 
> como parte de su formación académica. Al tratarse de un proyecto 
> universitario sin contrato laboral ni honorarios acordados, el costo de 
> personal se registra como $0 en esta fase. En un contexto real de mercado, 
> este rubro representaría el mayor costo del presupuesto: desarrolladores tienen un costo aproximado  
> de $3.000.000 a $5.000.000 
> 
>
> \*\* Los equipos de cómputo utilizados son propiedad personal de cada 
> integrante del equipo, adquiridos previamente para uso académico. No se 
> realizó ninguna compra de hardware para este proyecto, por lo que su costo 
> se registra como $0. En un proyecto comercial, este rubro incluiría la 
> depreciación de equipos o el arrendamiento de estaciones de trabajo.

---

#### Costos Recurrentes (mensuales)

| Rubro | Descripción | Costo mensual |
|---|---|---|
| Hosting — DigitalOcean Basic Droplet | Servidor backend ($4 USD/mes) | $16.800 |
| Almacenamiento — DigitalOcean Spaces | Media files: imágenes y comprobantes | $10.500 |
| Dominio .com | Prorrateado mensual ($59.990/año) | $5.000 |
| **TOTAL MENSUAL** | | **$32.300** |

---

#### Resumen General

| Concepto | Valor |
|---|---|
| Inversión inicial (única) | $1.825.000 |
| Costo operativo mensual | $32.300 |
| **Costo total primer año** | **$2.212.600** |

> Nota: TRM de referencia $4.200 COP/USD (abril 2026).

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
| HU-13 | Buscar por categorías en el catálogo | Miguel | Completada |
| HU-15 | Agregar categorías a productos | Kevin | Completada |
| HU-17 | Ver cantidad de stock en producto | Kevin | Completada |
| HU-18 | Incluir información del cliente en pedido a domicilio | Miguel | Completada |
| HU-19 | Editar categorías de productos existentes | Kevin | Completada  |
| HU-22 | Eliminar categorías de productos | Kevin | Completada |

### Implementadas por Mateo y David

| HU | Descripción | Responsable | Estado |
|---|---|---|---|
| HU-16 | Agregar ofertas con rango de fechas y descuentos | Mateo + David | Completada |
| HU-20 | Editar ofertas existentes | Mateo + David | Completada |
| HU-21 | Listar ofertas activas para el cliente | Mateo + David | Completada |
| HU-23 | Eliminar ofertas | Mateo + David | Completada |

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

---

# 4. Ceremonias

## Sprint Planning

La planeación del Sprint 2 se realizó con el equipo de desarrollo definiendo
las historias de usuario a implementar y su asignación por integrante.

**Participantes:** Kevin Pabón, Miguel Gómez, Mateo Lopera, David Quintero
**Medio:** Google Meet

**Acuerdos:**
- Kevin + Miguel: HU-13, HU-15, HU-17, HU-18, HU-19, HU-22
- Mateo + David: HU-16, HU-20, HU-21, HU-23
- Rama de trabajo: `feature/sprint2-calidad-pedidos`
- Estrategia: Trunk-Based Development con Squash and Merge

<img width="1600" height="820" alt="image" src="https://github.com/user-attachments/assets/ca41bf7c-4137-4912-b157-78f495cd10df" />


---

## Sprint Review con el Cliente

Se realizó una reunión de revisión con el Product Owner (Sebastián) donde
se presentaron los avances del Sprint 2, se validaron las funcionalidades
implementadas y se recibió retroalimentación para el Sprint 3.

**Participantes:** Kevin Pabón (Scrum Master), equipo de desarrollo, Sebastián (PO)

<img width="1600" height="841" alt="image" src="https://github.com/user-attachments/assets/cf75c3f8-63c9-4421-8263-3254e6205eaa" />


---

## Retrospectiva Sprint 1

La retrospectiva del Sprint 1 se realizó en presencia del cliente y el 
profesor durante la sustentación formal del Sprint 1.

**Qué salió bien:**
- Funcionalidad del MVP completa (13 HU implementadas)
- Flujo de compra con transferencia y comprobante funcionando
- Arquitectura hexagonal bien estructurada

**Qué mejorar:**
- Las herramientas de calidad (Ruff, ESLint) no fueron visibles durante el demo
- Las ceremonias no quedaron documentadas
- Faltaron evidencias de ejecución de pruebas

**Acciones para Sprint 2:**
- Corregir configuración de ESLint (causa raíz identificada y resuelta)
- Documentar ceremonias con evidencias
- Agregar pruebas automáticas con cobertura por HU
- Configurar CI en GitHub Actions

---

# 5. Pruebas Automáticas de Software

## Estrategia

Se implementó una suite de pruebas automáticas con dos niveles complementarios: **pruebas unitarias** que validan lógica de negocio aislada en los serializers, y **pruebas de integración** que verifican el comportamiento completo de los endpoints REST contra una base de datos de prueba.

Ambos tipos usan **Django `TestCase`**, que crea y destruye automáticamente una base de datos SQLite aislada por corrida. Cada app de Django tiene su propio archivo `tests.py` siguiendo la convención estándar del framework.
inventario/tests.py   → HU-15, HU-16, HU-19, HU-20, HU-21, HU-22, HU-23
catalogo/tests.py     → HU-13, HU-17, HU-21
ventas/tests.py       → HU-18

## Distinción entre tipos de prueba

| Tipo | Qué valida | Usa BD | Usa HTTP (`self.client`) |
|---|---|---|---|
| **Unitaria** | Una función o método aislado del serializer | ❌ | ❌ |
| **Integración** | La cadena completa: URL → View → Serializer → ORM → BD | ✅ | ✅ |

Las pruebas unitarias instancian el serializer directamente con datos crudos y verifican que la validación sea correcta, sin levantar ninguna petición HTTP ni tocar la base de datos. Las pruebas de integración usan `self.client` para simular peticiones reales contra los endpoints.

## Pruebas unitarias — Validaciones de serializers

Estas pruebas cubren las reglas de negocio que viven en `ProductoInventarioSerializer` y `CategoriaInventarioSerializer`, completamente aisladas:

| Validación | Serializer | Método |
|---|---|---|
| Precio negativo es inválido | `ProductoInventarioSerializer` | `validate_precio` |
| Stock negativo es inválido | `ProductoInventarioSerializer` | `validate_existencias` |
| Descuento fuera del rango 0–100 es inválido | `ProductoInventarioSerializer` | `validate_descuento_porcentaje` |
| Oferta activa con descuento 0 es inválida | `ProductoInventarioSerializer` | `validate` |
| Desactivar oferta normaliza descuento a 0 | `ProductoInventarioSerializer` | `validate` |
| Categoría duplicada (exacta) es rechazada | `CategoriaInventarioSerializer` | `validate_nombre` |
| Ortografía inválida por letras repetidas es rechazada | `CategoriaInventarioSerializer` | `validate_nombre` |

Ejemplo representativo:

```python
# Sin self.client, sin base de datos — solo lógica del serializer
class ProductoSerializerValidacionUnitariaTests(TestCase):
    def test_oferta_activa_requiere_descuento_mayor_a_cero(self):
        serializer = ProductoInventarioSerializer(data={
            "en_oferta": True,
            "descuento_porcentaje": 0,
        })
        self.assertFalse(serializer.is_valid())
        self.assertIn("descuento_porcentaje", serializer.errors)
```

## Pruebas de integración — Endpoints REST por Historia de Usuario

| HU | Funcionalidad | Archivo | Happy Path | Flujo Alterno |
|---|---|---|---|---|
| HU-13 | Buscar por categoría | `catalogo/tests.py` | Filtra productos por `categoria=id` | Categoría inexistente → lista vacía (200) |
| HU-15 | Agregar categorías | `inventario/tests.py` | POST crea categoría → 201 | Duplicado → 400 |
| HU-16 | Agregar ofertas | `inventario/tests.py` | Crea producto con oferta activa | `en_oferta=True` con `descuento=0` → 400 |
| HU-17 | Ver stock | `catalogo/tests.py` | Response expone campo `existencias` | Producto agotado excluido del catálogo |
| HU-18 | Datos cliente pedido | `ventas/tests.py` | Crea pedido con dirección, nombre y teléfono | Sin teléfono → 400, ningún registro creado |
| HU-19 | Editar categorías | `inventario/tests.py` | PUT cambia nombre → 200 | ID inexistente → 404 |
| HU-20 | Editar ofertas | `inventario/tests.py` | PUT actualiza descuento → 200 | Descuento 0 con oferta activa → 400 |
| HU-21 | Listar ofertas | `catalogo/tests.py` e `inventario/tests.py` | Filtra solo productos `en_oferta=true` | Productos inactivos excluidos |
| HU-22 | Eliminar categorías | `inventario/tests.py` | DELETE → 204 | ID inexistente → 404 |
| HU-23 | Desactivar ofertas | `inventario/tests.py` | Desactiva oferta → descuento normaliza a 0 | Producto sin oferta no se ve afectado |

## Pruebas de frontend — Componentes React

Las pruebas de frontend usan **Vitest + React Testing Library** y cubren el componente `OrdersAdminPage`. Son pruebas unitarias de componente: renderizan el árbol React con datos mock y verifican comportamiento de UI sin servidor ni backend real.

| Área | Qué verifica |
|---|---|
| Visualización de totales | Muestra `final_total` con formato colombiano (ej: $56.000), no `costo_envio` |
| Modal de rechazo | Abre correctamente al hacer clic en "Rechazar" |
| Formulario condicional | El textarea de motivo aparece solo para pedidos en estado `PAGO_SUBIDO` |
| Flujo de rechazo completo | Motivo → clic → llamada a API con payload correcto |
| Filtros por estado | Clic en filtro `PAGO_SUBIDO` muestra solo esos pedidos |
| Botones condicionales | Aprobar/Rechazar aparecen únicamente para `PAGO_SUBIDO` |

```bash
npm test              # Correr todas las pruebas de frontend
npm test -- --watch   # Modo watch
npm run test:ui       # Corredor visual
```

## Cómo correr las pruebas de backend

```bash
# Todas las apps
python manage.py test inventario catalogo ventas

# Una app específica
python manage.py test inventario

# Una clase específica
python manage.py test inventario.tests.InventarioCrearCategoriaTests
```

**Resultado esperado:**
Ran 17 tests in 0.108s
OK

## Por qué Django TestCase

| Criterio | Decisión |
|---|---|
| Integración con ORM | Envuelve cada test en una transacción y usa BD de prueba aislada |
| Sin dependencias externas | No requiere pytest ni factory_boy; funciona con `pip install -r requirements.txt` |
| Base de datos limpia | Cada test parte de estado vacío; sin contaminación entre pruebas |
| Cliente HTTP integrado | `self.client` simula peticiones reales sin levantar servidor |
| Velocidad | 17 tests en ~0.1 segundos en SQLite de memoria |

## Cómo correr los tests

```bash
# Correr todos los tests
python manage.py test inventario catalogo ventas

# Resultado esperado
Ran 17 tests in 0.XXXs
OK

# Correr con reporte de cobertura
coverage run --source='.' manage.py test inventario catalogo ventas
coverage report
```

## CI — GitHub Actions

El workflow `.github/workflows/ci.yml` corre automáticamente en cada
Pull Request y push a `main`:

- **Backend:** tests + coverage report
- **Frontend:** ESLint

Si cualquiera falla, el merge queda bloqueado automáticamente en GitHub.