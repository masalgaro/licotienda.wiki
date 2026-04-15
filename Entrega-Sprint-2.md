# Entrega Sprint 2 — La Lico

---

# 1. Caso de Negocio — Segunda Versión

## 4. Finanzas

### Presupuesto Pre-Operación

Costos estimados para llevar el producto al mercado, considerando que el 
negocio ya cuenta con infraestructura física establecida.

| Rubro | Unidad | Costo Unitario | Cantidad | Subtotal |
|---|---|---|---|---|
| **PERSONAL** | | | | |
| Desarrollo de software (4 desarrolladores × 4 meses) | Mes/persona | $0 | 16 | $0 |
| **EQUIPOS** | | | | |
| Computadores (propios del equipo) | Unidad | $0 | 4 | $0 |
| **LICENCIAS Y ACTIVOS DIGITALES** | | | | |
| Dominio .com (1 año) | Año | $50.000 | 1 | $50.000 |
| Hosting — DigitalOcean Droplet básico | Mes | $25.000 | 4 | $100.000 |
| Almacenamiento de imágenes (media files) | Mes | $10.000 | 4 | $40.000 |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | |
| Registro de marca ante SIC | Trámite | $1.200.000 | 1 | $1.200.000 |
| **PUBLICIDAD** | | | | |
| Pauta inicial en Instagram/Meta | Campaña | $150.000 | 1 | $150.000 |
| Diseño de piezas gráficas | Paquete | $200.000 | 1 | $200.000 |
| **TOTAL** | | | | **$1.740.000** |

> Nota: El desarrollo fue realizado por estudiantes universitarios como 
> proyecto académico, por lo que el costo de personal es $0 en esta fase.
> En una operación real, este rubro sería el más significativo.

---

### Presupuesto de Operación

#### Costos Fijos (mensuales)

| Rubro | Valor mensual |
|---|---|
| Hosting servidor (DigitalOcean básico) | $25.000 |
| Almacenamiento de imágenes (media) | $10.000 |
| Dominio (prorrateado mensual) | $4.200 |
| **Total costos fijos** | **$39.200** |

#### Costos Variables (por transacción/cliente)

| Rubro | Valor por unidad |
|---|---|
| Comisión pasarela de pago (si se implementa) | 2.9% + $900 por transacción |
| Soporte técnico por incidente | $50.000 por hora |
| Actualización de catálogo (carga masiva) | $0 — autogestionado por el admin |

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