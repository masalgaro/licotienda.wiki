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