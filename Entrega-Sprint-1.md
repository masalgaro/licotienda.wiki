# Descripción del Negocio
## Descripción
LA LICO es una tienda de licores ubicada en Itagüí, que busca principalmente atender a un público sectorizado de los barrios.

Entre sus hitos principales se recalca la evolución digital del negocio, buscando expandirse a medios electrónicos y de conveniencia para sus clientes como Instagram y atención por WhatsApp, adicional a manejar pedidos por domicilio.

## Misión y Visión
**Misión:** Ofrecer bebidas alcohólicas y productos complementarios de manera accesible, con variedad, disponibilidad y atención cercana, satisfaciendo las necesidades de los clientes del sector.

**Visión:** Consolidarse como la licorería líder del barrio en reconocimiento, variedad de productos y modernización del servicio, incorporando herramientas digitales que optimicen la experiencia de compra.

### Valores
* Cercanía con el cliente
* Compromiso
* Variedad
* Adaptabilidad
* Responsabilidad Comercial

---

# Análisis de Mercado
## Investigación del Mercado
Realizada mediante análisis del entorno local de LA LICO, observación del comportamiento de compra en el sector y evaluación del contexto comercial del barrio en el municipio de Itagüí.

Se pueden identificar las siguientes tendencias:
1. Creciente digitalización de pequeños negocios.
2. Preferencia por compras rápidas y de cercanía.
3. Incremento del consumo en casa frente a bares y discotecas.
4. Uso frecuente de transferencias bancarias como medio de pago.
5. Mayor uso de dispositivos móviles para consultar productos.

La demanda de bebidas alcohólicas en el sector se mantiene constante, pero se dan picos notorios durante:
* Fines de semana.
* Fechas especiales, como días feriados.
* Eventos deportivos.
* Celebraciones familiares y sociales.

Otros factores económicos relevantes:
* Sensibilidad al precio en estratos 2, 3, y 4.
* Preferencia por diferentes presentaciones según presupuesto.
* Competencia basada en cercanía y disponibilidad más que en diferenciación de marca.

La digitalización representa una oportunidad para mejorar la eficiencia, sin aumentar significativamente los costos operativos.

## Segmentación del Mercado
El mercado se divide considerando variables geográficas, demográficas y conductuales.

**Geográfica**
* Municipio de Itagüí.
* Zona residencial cercana al punto físico.
* Barrios con alta densidad poblacional.

**Segmentación Demográfica**
* Edad: 18 a 40 años.
* Estratos socioeconómicos: 2, 3, y 4.
* Estudiantes, empleados y trabajadores independientes.

**Segementación Conductual**
* Compras impulsivas para reuniones.
* Alta frecuencia de compra los fines de semana.
* Preferencia por disponibilidad inmediata.
* Búsqueda de variedad en presentaciones.

Esta segmentación permite enfocar la estrategia digital hacia consumidores jóvenes y adultos económicamente activos que priorizan rapidez y cercanía.

## Clientes Objetivo
### Público Objetivo
Personas sociales que buscan organizar eventos casuales durante la semana, siempre buscando conseguir productos con velocidad y a un precio razonable.

### Buyer Persona
**Nombre:** Juan Ésteban
**Edad:** 24 años
**Ubicación:** Itagüí
**Pérfil:** Trabaja y estudia. Organiza reuniones los fines de semana.
**Comportamiento de Compra:** Realiza compras el mismo día del evento. Busca rapidez y precios accesibles.
**Necesidad principal:** Conseguir licor y snacks de manera ágil, con información clara y sin desplazamientos extensos.

---

# Producto o Servicio
## Descripción
"La Lico" es una plataforma de e-commerce diseñada específicamente para digitalizar y escalar las ventas de un negocio tradicional de licores. El producto principal es una tienda virtual con un flujo transaccional completo: desde la exploración dinámica de catálogos filtrados hasta un carrito de compras interactivo.

Resolución del problema del cliente: Elimina la fricción de los registros largos al implementar un sistema de compras rápido ("checkout-lookup") basado únicamente en el número de teléfono celular del cliente, recordando sus direcciones pasadas. A su vez, le resuelve al dueño de la licorera el problema de logística y gestión manual al entregarle un Panel Administrativo (Backend) privado donde puede ejecutar un CRUD completo de inventarios, editar precios y marcar el estado "agotado" de cualquier licor para que desaparezca de la tienda en tiempo real.

## Propuesta de Valor

Nuestra propuesta de valor se enfoca en "Fricción cero para el comprador y Control absoluto para el administrador".

Beneficios clave: A diferencia de una tienda genérica, "La Lico" ofrece una experiencia estéticamente premium que no obliga al cliente a recordar contraseñas, permitiéndole además subir sus comprobantes de transferencia directo en la plataforma para validación. Para el propietario, la propuesta de valor es contar con un software altamente escalable de calidad empresarial (fundamentado en Arquitectura Hexagonal), que le permite tener su stock de bebidas bajo control sin necesitar conocimientos técnicos, mejorando dramáticamente la retención de clientes físicos que ahora comprarán en formato digital.


---

# Casos de Prueba
Aquí se detalla el Plan de Pruebas Funcionales Manuales. Esta misma sección también se encuentra disponible dentro de `docs` en el código del proyecto como archivos markdown separados.

## Plan de Pruebas
Cada caso de prueba debe seguir la estructura: **Dada la situación [escenario], cuándo se produce el [evento] acontecimiento, debe pasar [resultado esperado]**.

### CP-011-07: Validación de Categoría Única (HU 7)
* **Escenario:** Dada la existencia de una categoría llamada "Cervezas" en el sistema.
* **Evento:** Cuando el administrador intenta crear una nueva categoría con el mismo nombre "Cervezas".
* **Resultado Esperado:** El sistema debe mostrar un error de validación indicando que la categoría ya existe y no debe permitir el guardado duplicado.

### CP-012-07: Validación de Precio No Negativo (HU 7)
* **Escenario:** Dada la apertura del formulario de "Nuevo Producto".
* **Evento:** Cuando el administrador ingresa un precio negativo (ej: `-25000`) y hace clic en "Guardar".
* **Resultado Esperado:** El sistema debe impedir la creación y mostrar una alerta de "Precio inválido" o "El precio debe ser mayor a 0".

### CP-013-09: Alerta de Stock Crítico (HU 9)
* **Escenario:** Dado un producto con 6 unidades en stock visible en la tabla de administración.
* **Evento:** Cuando el administrador reduce manualmente el stock a 5 unidades o menos.
* **Resultado Esperado:** El número de unidades en la tabla de inventario administrativo debe resaltar en **color rojo** con negrita para alertar al administrador sobre el bajo stock.

### CP-014-10: Intento de Compra Sin Stock (HU 3/10)
* **Escenario:** Dado un producto que acaba de ser marcado como agotado (Stock 0) pero aún está en el carrito de un cliente.
* **Evento:** Cuando el cliente intenta finalizar la compra desde el checkout.
* **Resultado Esperado:** El backend debe rechazar la transacción con un error "Stock insuficiente" y no descontar dinero ni crear el pedido.

### CP-015-10: Reactivación Manual de Producto (HU 10)
* **Escenario:** Dado un producto que estaba agotado y marcado como "Pausado" automáticamente.
* **Evento:** Cuando el administrador edita el producto, añade nuevas existencias (ej: 10 unidades) y presiona "Guardar".
* **Resultado Esperado:** El estado del producto debe cambiar automáticamente a "Activo" sin necesidad de click manual en el toggle de estado.

### CP-016-12: Links de Redes Sociales (HU 12)
* **Escenario:** Dado el pie de página (footer) de la página principal.
* **Evento:** Cuando el cliente hace clic en el enlace de Instagram o WhatsApp.
* **Resultado Esperado:** Se debe abrir una nueva pestaña en el navegador con el perfil de LALICO o el chat directo hacia el número configurado en `settings.py`.

## Ejecución de Pruebas, Reporte de Errores y Conexión HU-CP-Errores
Las evidencias en completo se pueden encontrar dentro de la carpeta `docs` con el fin de una lectura más completa y detallada, aquí se presenta un resumen de cada reporte.


### Reporte 0
Se detalla la validación funcional de las capacidades administrativas del sistema. Durante el ciclo de pruebas, se identificaron discrepancias críticas entre los criterios de aceptación y la implementación inicial, lo que derivó en reportes de fallos (Bugs) y su posterior resolución.

| ID Caso | Historia | Descripción | Resultado | Estado Final |
| :--- | :--- | :--- | :--- | :--- |
| CP-07-01 | HU 7 | Creación de nuevo producto | Inicial: ❌ Fallo | ✅ PASA |
| CP-08-01 | HU 8 | Eliminación lógica de producto | Inicial: ❌ Fallo | ✅ PASA |
| CP-09-01 | HU 9 | Edición de existencias (Stock) | Inicial: ❌ Fallo | ✅ PASA |
| CP-10-01 | HU 10 | Auto-pausar al llegar a stock 0 | Inicial: ❌ Fallo | ✅ PASA |

**CP-07-01: Creación de Producto HU 7**

* **Criterio de Aceptación:** Dada la necesidad de ampliar la oferta, cuando el admin completa el formulario de 'Nuevo Producto', el sistema debe persistir el registro en la BD y mostrarlo en la galería.
* **Evidencia de Error (Incidencia):** El botón "Nuevo Producto" no disparaba ninguna acción y el backend no tenía el endpoint configurado.
* **Corrección:** Se implementó el modal fijo/centrado y el endpoint POST en `/api/v1/inventario/productos/`.
* **Resultado Final:** Éxito. El producto aparece inmediatamente tras guardar.

**CP-08-01: Eliminación de Producto HU 8**

* **Criterio de Aceptación:** Dada la baja de un producto, cuando el admin hace clic en eliminar y confirma, el registro debe desaparecer de la vista del cliente y de la lista admin.
* **Evidencia de Error (Incidencia):** El botón de eliminar visualmente estaba presente pero no realizaba la petición DELETE al backend.
* **Corrección:** Se vinculó el icono de papelera con el método `handleDelete` y se configuró el método `destroy` en la infraestructura del backend.
* **Resultado Final:** Éxito. El producto se elimina correctamente tras confirmar el diálogo.

**CP-09-01: Gestiópn de Stock HU 9**

* **Criterio de Aceptación:** Dada una reposición de mercancía, cuando el admin edita las 'existencias' en el panel, el valor debe actualizarse y reflejarse en el inventario real.
* **Evidencia de Error (Incidencia):** No existía el campo `existencias` en el modelo `ProductoModelo` ni el formulario de edición en el frontend.
* **Corrección:** Se añadió el campo `existencias` (Django Model) y se creó el formulario de edición reactivo en el frontend.
* **Resultado Final:** Éxito. Las unidades se actualizan y guardan correctamente.

**CP-10-01: Auto-pausado por Agotamiento HU 10**

* **Criterio de Aceptación:** Dada una venta que agota el stock, cuando las existencias llegan a 0, el sistema debe cambiar el estado a 'Pausado' automáticamente.
* **Evidencia de Error (Incidencia):** El decremento de stock no estaba implementado en la vista de pedidos, por lo que el estado nunca cambiaba.
* **Corrección:** Se implementó lógica en `CrearPedidoView` para validar stock, decrementar unidades y cambiar `esta_activo = False` si el resultado es 0.
* **Resultado Final:** Éxito. El producto se oculta automáticamente al agotarse.

---

### Reporte 1
| ID Caso | Resultado (Pasa/Falla) | Notas / Hallazgos | Observaciones del Probador |
| :--- | :---: | :--- | :--- |
| **CP-011-07** | ❌ Falla | Botón de crear categoría inexistente. | Imposible hacer pruebas de sub-categorización o duplicidad, la interfaz carece del despliegue. |
| **CP-014-10** | ❌ Falla | `QueryDict is immutable`. Falla crítica en Backend (Líneas 55 del views.py de Inventario). | Bloqueo fatal, no me deja probar la HU10 (productos agotados) ya que no salva la edición del inventario. |
| **CP-015-10** | ❌ Falla | Bloqueado por la falla de `CP-014-10`. | No aplicable hasta solucionar el bug del `QueryDict`. |
| **CP-016-12** | ✅ Pasa | Los links están funcionales y correctos en la HU 12. | Funciona perfecto como lo esperado. Ninguna modificación requerida. |
| **General-01** | ❌ Falla | Pasan valores `< 0`. Ausencia de validador numérico. | Un peligro para el comercio. Pude guardar productos a precios negativos. |
| **General-02** | ❌ Falla | Error al borrar. Posible choque con Foreign Keys (`ProtectedError`) o error de API. | Hay un botón de error al querer descartar ítems viejos, no se eliminan. |
| **General-03** | ❌ Falla | Directorio local no resuelve. Exigencia de URL cruda que no es amigable al vendedor. | Obligar usar un Link web interrumpe el flujo, debería ser carga de archivo o `ImageField`. |

**CP-011-07: Validación de Categoría Única HU7**

* **Escenario:** El administrador intenta agregar o gestionar categorías para organizar los productos recién creados.
* **Evento:** Ingreso a la vista de "Nuevo Producto" o al panel principal buscando algún espacio para introducir nuevas clasificaciones.
* **Resultado Esperado:** Visualizar un botón o formulario ("Nueva Categoría") que permita la inserción en base de datos.
* **Resultado Obtenido:** **Falla**. No existe posibilidad de crear una nueva categoría. Solo aparecen en el listado desplegable aquellas categorías que fueron cargadas por defecto en el script semilla.

**CP-014-10 & CP-015-10: Configuración y Validación de Stock HU9 y HU10**

* **Escenario:** El administrador necesita colocar el stock de un producto en 0 para probar la funcionalidad de "Producto Agotado" en la vista de clientes; o en su defecto subir la cantidad manualmente.
* **Evento:** Se editan las unidades manuales (ej: 5 unidades o 0 unidades) desde el modal de edición de inventario y se guardan los cambios.
* **Resultado Esperado:** El sistema debe guardar el número de unidades en la base de datos y, si llega a 0, actualizar automáticamente el campo `esta_activo = False`.
* **Resultado Obtenido:** **Falla Crítica (Crash 500)**. El sistema arroja una excepción no manejada: 
  `AttributeError at /api/v1/inventario/productos/64/ - This QueryDict instance is immutable`. No se pudo comprobar la reactivación automática ni el agotamiento debido al congelamiento del formulario en los métodos REST (PUT/POST).

**CP-General-01: Validación de Precios y Valores Negativos**

* **Escenario:** Captura de errores de tipeo o fallas humanas al asignar precios de venta.
* **Evento:** Inserción de un precio en valor negativo (ej: -$5000) o stock en negativo al crear o editar el producto.
* **Resultado Esperado:** El sistema debe arrojar un error de validación e impedir la publicación del producto.
* **Resultado Obtenido:** **Falla**. El panel permite colocar valores negativos y el backend los procesa y publica con éxito en la base de datos y la vista de la tienda.

**CP-General-02: Borrado Permanente de Productos HU8**

* **Escenario:** Eliminación manual de artículos en el Inventario (Botón Caneca de Basura).
* **Evento:** El usuario presiona la papelera para borrar un producto de la base de datos de manera definitiva.
* **Resultado Esperado:** El producto debe desaparecer de la lista administrativa tras la confirmación de la venta emergente.
* **Resultado Obtenido:** **Falla**. El sistema no deja borrar los productos (falla silenciosa que lanza mensaje de error genérico "Error al eliminar").

**CP-General-03: Visualización y Carga de Imágenes**

* **Escenario:** Renderización del catálogo de productos para el administrador y el usuario final.
* **Evento:** Navegación por la tabla de productos o el home.
* **Resultado Esperado:** Cada fila y tarjeta de venta debe cargar la miniatura correcta de la bebida o el snack asociado.
* **Resultado Obtenido:** **Falla**. Las imágenes se encuentran rotas o en blanco (`/placeholder.png`). Adicionalmente, el formulario sigue pidiendo una "URL de Imágen" en lugar de proveer un selector de archivos de sistema para subida real.

---

### Reporte 2
| ID Caso | Resultado (Pasa/Falla) | Notas / Hallazgos | Observaciones del Probador | Fix Implementado |
| :--- | :---: | :--- | :--- | :--- |
| **CP-011-07** | ✅ Pasa | Interrupción confirmada en "Licores", "Cerveza". | Se logra frenar duplicaciones gramaticales pero avala compuestos. | Excepción en serializador de `CategoriaModelo`. |
| **CP-012-07** | ✅ Pasa | Valores negativos inhabilitados. | - | `validate_precio` y `validate_existencias`. |
| **CP-013-09** | ✅ Pasa | Etiqueta agregada gráficamente. | UX se percibe instantáneamente por la grilla ("¡Stock Bajo!"). | UI pill condicional en la celda de la tabla. |
| **CP-014-10** | ✅ Pasa | Control de Agotado y Error de red reparados. | Impedir poner en carrito desde un inicio es la solución más robusta. | Modificadas visibilidades en UI y el handler de errores del Frontend. |
| **CP-015-10** | ✅ Pasa | Activaciones de inventario proceden intactas. | - | Resuelto desde el Sprint previo. |
| **General-03** | ✅ Pasa | Las miniaturas públicas funcionan. | Imágenes relativas vs absolutas solventado. | Appended `API_BASE_URL` condicional a las `img / src`. |

**CP-011-07: Validación de Categoría Única HU7**

* **Escenario:** El usuario o administrador intenta crear categorías que ya existen de forma implícita debido a singularidades/plurales (ej. Cerveza, Licores).
* **Evento:** Intento de creación de la categoría "Cerveza" existiendo "Cervezas".
* **Resultado Esperado:** El sistema debe detectar variaciones de palabras reservadas (cerveza/cervezas, ron/rones, licor/licores) e impedir su creación alertando el conflicto, sin bloquear palabras compuestas como "Cervezas artesanales".
* **Resultado Obtenido:** **Pasa**. Se incluyó una validación en tiempo de serialización que detiene exactamente los conflictos primarios de plurales y aprueba los identificadores más descriptivos.
* **Fix Implementado:** Se añadió el método `validate_nombre` en `CategoriaInventarioSerializer` con cruce contra una lista dura de conflictos (set de palabras reservadas) manejando variaciones `lower` e igualdades.

**CP-012-07: Validación de Precio y Stock No Negativo HU7**

* **Escenario:** El administrador inserta cifras como `-5000` en precio.
* **Evento:** Guardado desde el modal en el panel admin.
* **Resultado Esperado:** Se bloquea el guardado detallando por qué.
* **Resultado Obtenido:** **Pasa**. La prueba fue documentada como satisfactoria por el equipo QA desde el inicio del Ciclo 2.
* **Fix Implementado:** Reglas de validación `@validate` implementadas en el serializador de Inventario en el backend.

**CP-013-09: Alerta de Stock Crítico HU9**

* **Escenario:** Visualización general de los productos en el panel administrativo cuando los niveles llegan a 5 o inferiores.
* **Evento:** Apertura de Lista de Inventarios.
* **Resultado Esperado:** Alerta visible para un operador común, indicando claridad sobre la situación del inventario sin depender meramente de un color.
* **Resultado Obtenido:** **Pasa**.
* **Fix Implementado:** En `InventoryAdminPage.jsx` se reemplazó el estilo de sólo color por una etiqueta/caja roja en mayúsculas ("¡STOCK BAJO!" o "AGOTADO") junto al nivel de inventario, sumando peso gráfico a la alerta.

**CP-014-10: Intento de Compra Sin Stock y Visibilidad HU3 & HU10**

* **Escenario:** Cliente accede a la tienda e intenta adquirir la cerveza "Águila Latón", que posee 0 unidades en la base de datos.
* **Evento:** Renderización de la vista pública (Catálogo) y validación en la cola de pagos (Checkout).
* **Resultado Esperado:** El producto debe continuar publicado en la URL, pero debe mostrarse como "AGOTADO" y el botón de añadir al carrito debe estar inhabilitado. Si por error se envían productos sin stock, el pago final debe rechazarlo antes mostrando un mensaje clarificado sobre inventario faltante.
* **Resultado Obtenido:** **Pasa**. 
* **Fix Implementado:** 
1. *Inventario/Backend*: Se extrajo el `esta_activo = False` de la actualización de un producto en cero. El producto persiste Activo, garantizando su existencia en catálogo para SEO y percepción de inventario total.
2. *Catálogo/Backend*: Se incluyó el campo `existencias` en el `ProductoSerializer` público.
3. *Vista Catálogo*: En `StorePage.jsx` se deshabilitó la función del botón (`+`) si `existencias === 0`, renderizando una caja que dice "AGOTADO" en color rojo. Y se inyectó prefijo absoluto local `http://` que arregla el bug en el que NO cargaban las fotos del cliente.
4. *Checkout*: Se modificó la lectura de errores JSON del Request y se aseguró el despliegue del Alert para la falla de stock específica mandada por `views.py`.

**CP-015-10: Reactivación Manual de Producto HU10**

* **Escenario:** Restablecer cantidades positivas de stock a productos pausados.
* **Evento:** Edición desde 0 o pausado a *n* cantidad.
* **Resultado Esperado:** Su status se debe marcar verde/activo automáticamente sin intervención explícita del Toggle.
* **Resultado Obtenido:** **Pasa**. Validado como exitoso a la vez que el error del número en rojo se mitigó.

---

### Reporte 3
| ID Caso / Fallo | Resultado | Nivel Severidad Previa | Solución General |
| :--- | :---: | :---: | :--- |
| **Categoría Ortografía / CRUD** | ✅ Pasa | Alta (Basura Base de Datos) | RegEx Backend + Reestructuración Panel React. |
| **Carrito y Sugerencias Rotos** | ✅ Pasa | Alta (Confusión Comprador) | Prefix API HTTP para `img_url`. |
| **Pánico de Serialization al Pagar** | ✅ Pasa | Crítico (No había ventas) | Sanitize payload Data Types (QueryDict a Plain Dict). |
| **Resto de pruebas UX** | ✅ Pasa | Baja - Media | Ajustes visuales CSS. |

**CP-011-07: Validación de Categoría Única y CRUD HU7**

* **Escenario:** Usuarios ingresen mala ortografía, letras repetidas (ej. CERVEZAAAA, cEErVeeZZaSS) para burlar la validación y crear una categoría protegida o existiendo errores tipográficos en las categorías.
* **Evento:** Formulario de "Nuevas Categorías".
* **Resultado Esperado:** Reconocimiento de compresiones de cadenas repetidas para detectar si se está tratando de crear "cerveza". Además, poder editar o eliminar una categoría.
* **Resultado Obtenido:** **Pasa**. 
* **Fix Implementado:** 
1. *Serializer Backend*: Se añadió una compresión por Expresión Regular (`re.sub(r'(.)\1+', r'\1', ...)`). Todo lo repetido sin sentido revierte a la palabra primaria y es denegado por duplicidad conflictiva.
2. *Frontend (CRUD y Endpoints)*: Se integró el `InventarioCategoriaDetailView` para operar PUT/DELETE. El modal viejo se reescribió como un "Gestor de Categorías" que muestra un listado interactivo con íconos para editar el texto o pasarlo a la basura.

**CP-012-07: Validación de Precio No Negativo HU7**

* **Resultado Obtenido:** **Pasa**. Ya era estable desde Ciclo 2 y se certificó su correcto funcionamiento.

**CP-013-09: Alerta de Stock Crítico HU9**

* **Escenario:** Mejoramiento de indicación visual (UX).
* **Evento:** Observación en el panel administrativo ante stock bajo.
* **Resultado Esperado:** Visualización clara y textual en mayúsculas como "TE QUEDAN POCAS UNIDADES" o "¡STOCK BAJO!".
* **Resultado Obtenido:** **Pasa**. 
* **Fix Implementado:** Etiquetado inyectado junto a los números en formato de *Pill* o Píldora visible y explícita para administradores.

**CP-014-10: Intento de Compra Sin Stock HU3 & HU10**

* **Resultado Obtenido:** **Pasa**. Control inhabilitador del Carrito y etiqueta inyectada funcionan al 100%.

**CP-015-10: Reactivación Manual de Producto HU10**

* **Resultado Obtenido:** **Pasa**. Validado contra reingreso al panel tras inyección de stock (+0) cambiando estado automáticamente de pausado a activo.

**CP-016-12: Links de Redes Sociales HU12**

* **Resultado Obtenido:** **Pasa**. Verificados los anchors en los espacios comerciales públicos.

**CP-017-06 y Fallo C-01: Imágenes Múltiples Faltantes en Carrito y Antojos**

* **Escenario:** En la lista interna del pedido y el "Algo más para llevar", las imágenes carecen de persistencia ante URLs relativas originadas de file dumps rápidos.
* **Evento:** Render de vista `/carrito`.
* **Resultado Esperado:** Absolutamente toda tarjeta renderizada necesita prefijo del host.
* **Resultado Obtenido:** **Pasa**. El fix no se había propagado a componentes en segundo plano como CartPage.
* **Fix Implementado:** Añadida importación in-line condicional usando `API_BASE_URL` a ambas grillas.

**CP-018-05 y fallo E-02: Colapso del Parseador de Formularios**

* **Escenario:** Interrupción del motor de pago del DRF donde a pesar de llenar toda la información el API respondía 400.
* **Evento:** `POST` a `/api/v1/ventas/pedidos/`.
* **Resultado Esperado:** Pasadera directa hacia base de datos, insertando `Pedido` e `ItemPedido`.
* **Resultado Obtenido:** **Pasa**. Fallo grave de compatibilidad form-data / querydict superado.
* **Fix Implementado:** Debido al FormData envíado desde React, el DRF recibía el campo anidado de `items` como QueryDict y destruía el parsing. En la capa de ModelView (`ventas/views.py`), en vez de mutar un request, aislé toda la data transformándola y empaquetándola en un Diccionario Python limpio antes de llamar a `PedidoSerializer`. También mecioné e imprimí mejor el `error.response.data` incluyendo el campo defectuoso en la alerta visual (`Campo 'tal': Este campo...`) para ayudar si un usuario no digitaliza su dirección.

---

### Reporte 4
| ID Caso / Fallo | Resultado | Impacto Previo de Mantenimiento |
| :--- | :---: | :--- |
| **Recuperación de Categorías Excluidas** | ✅ O.K. | Mediano. Posibles quejas por parte de Admin por bloqueos ortotipográficos excesivos. |
| **Prevención de Eliminación Accidental** | ✅ O.K. | Alto. Destrucción de sub-directorios a nivel DB por misclick. |
| **Retención del Transaction.Atomic (Stock Bug)** | ✅ O.K. | **Muy Crítico.** Ruptura invisible del nivel de Stock del servidor ante carritos híbridos sobrevendidos (productos en stock y out-of-stock cruzados). Superado. |
| **UX Interrupción Temprana** | ✅ O.K. | Alto. Deserción de cliente si fallaba todo en la última instancia. |

**CP-011-07: Validación de Categoría Única y CRUD HU7**

* **Escenario:** Tratamiento de categorías eliminadas e interrupciones del iterador de conflictos.
* **Problema Encontrado:** Al borrar "Licores", e intentar crear de nuevo "Licores", el restrictor comparaba la inserción nueva con el espectro global de otras categorías ya estandarizadas impidiendo la creación si cualquier otra existía. El sistema funcionó a la perfección pero castigó de forma excesiva.
* **Resultado Obtenido:** **Pasa**. 
* **Fix Implementado:** 
1. *Serializer Backend*: Se reemplazó el ciclo general por un sistema de Listas de Grupos (*conflictos_groups*). Si la palabra dictada es `licores`, entonces la rutina evalúa excluyentemente `{licor, licores}` y aísla a `cerveza`. Así, al estar "Licores" (y "Licor") formalmente sin registros, vuelve a permitirse.
2. *Frontend (Prevención de Error Humano)*: En lugar de un mero "OK / Cancelar", el modal administrativo ejecuta un `window.prompt` exigiendo que el usuario digite textualmente la palabra **ELIMINAR** en mayúsculas.

**CP-013-09: Alerta de Stock Crítico y Problema de Rollback HU9**

* **Problema Encontrado:** Un comprador que intencionadamente desborda el carrito de productos agotados, generaba reducción parcial del inventario administrativo temporal debido a salidas sucias dentro de `transaction.atomic()` que no lograban hacer 'rollback'. 
* **Resultado Obtenido:** **Pasa**.
* **Fix Implementado:** Convertí el retorno simple a un disparador de error violento (`raise ValidationError()`). Debido a esto, en el preciso instante en que un producto no pase del control de disponibilidad durante la venta, TODO el sistema suelta su control y descarta cualquier iteración sobre los items previos, garantizando la seguridad del Stock.
* **Ocultación visual:** Se retiró el string explayando el número literal de unidades restantes si un cliente malicioso ataca la compra.

**Nuevo Feature Opcional: Validación Frontal del Carrito**

* **Problema Encontrado:** Avisar problemas de Stock sólo a último momento, después de que un comprador metódico ya terminó de escribir dónde vive y los datos de compra.
* **Solución Implementada:**
1. Se creó una nueva ruta Endpoint en el módulo de ventas `POST /api/v1/ventas/validar-carrito/`.
2. En el menú general del carrito (`CartPage.jsx`), el gran botón de *Proceder al Checkout* cambió su dinámica; al presionarlo congela el flujo y consulta reservadamente en el API si de verdad las manzanas siguen en el árbol. De fallar la verificación, el cliente recibe una alerta directa en ese escenario pre-formulario previniendo tiempos muertos en la conversión.

---

### Reporte 5
| Sistema / Módulo | Verificación y Consistencia | Estado |
| :--- | :--- | :---: |
| **Integridad de Categorías** | Cero sub-registros basura generables y zero sub-variantes extrañas permitidas. | ✅ Sólido |
| **Experiencia de Checkout** | Cero caídas durante deserialización de Payload de Órdenes a DB. Validación temprana detiene al cliente ante cruces de stock fantasma y el Rollback Atómico es seguro al 100%. | ✅ Listo |
| **Inventario e Imágenes** | Stock protegido. Exposición Visual Controlada (Nadie publica sin foto por la regla del Modal/Serializer). | ✅ Protegido |
| **UX de Comprador/Admin** | Labels coloridas implementadas. Eliminación con ventanas manuales y rutas completas. | ✅ Aprobado |

**CP-011-07: Validación de Categoría Única y Fuzzing HU7**

* **Escenario:** Inyecciones de cadenas con ortografía distorsionada intencionalmente o colisiones singulares en ausencia temporal de la palabra madre en base de datos ("licore", "licoressssss").
* **Resultado Obtenido:** **Pasa**. 
* **Fix Implementado:** 
Las validaciones dejaron de basarse únicamente en conflictos pasivos (si X existe en base de datos) pasando a un sistema de reglas activas (si intentas escribir una palabra que pertenece a un grupo central, tu intento debe ser ortográficamente perfecto). Las palabras deformadas activaron el Hard-Stop del serializer arrojando mensajes pidiendo claridad (*"Categoría mal escrita"* u *"Ortografía inválida detectada"*).

**Nuevo Feature Operacional: Carga Obligatoria de Elementos Visuales (Catálogo)

* **Problema Encontrado:** Brecha en el formulario de creación de productos que permitía al administrador saltarse la carga del archivo `.jpg`/`.png`, publicando un producto "fantasma" sin foto que perjudicaba el layout de la tienda.
* **Resultado Obtenido:** **Pasa**.
* **Fix Implementado:**
1. *Backend (`serializers.py`)*: Se anexó una sobrecarga de validación en `ProductoInventarioSerializer`. Si la bandera determina que es un producto totalmente nuevo (`not self.instance`) y no viaja ningún Payload Binario en el campo `imagen`, el servidor interrumpe y grita un error explícito solicitando la foto.
2. *Frontend (`InventoryAdminPage.jsx`)*: Se añadió la etiqueta HTML5 condicional `required={!editMode}` a la ranura de subida de archivos; de esta manera, el navegador del cliente restringe que intentes clickear "Guardar" si no has soltado ninguna imagen allí previamente al crear el producto.

---

### Reporte Final
Durante los ciclos de prueba, se validaron a profundidad las siguientes funcionalidades principales derivadas del Sprint 1 y sus posteriores refinamientos tácticos:

| Elemento Base | Ámbito de Pruebas | Resultado Final |
| :--- | :--- | :---: |
| **Categorías (CRUD)** | Validación de unicidad de nombres, protección de faltas ortográficas graves, y prevención activa de colisión Singular/Plural entre categorías principales. Confirmación segura contra eliminaciones y protección relacional. | ✅ Pasa |
| **Integridad del Carrito** | Inyección del sub-host (`API_BASE_URL`) para preservación visual de imágenes en cualquier ruta pre-establecida. Restricción absoluta para productos sin stock incluso evadiendo la UI directamente mediante APIs. | ✅ Pasa |
| **Transacciones y Pagos (Checkout)** | Deserialización segura de _QueryDicts_. Bypass a posibles cuellos de botella mediante diccionarios en plano `dict()` que aseguraron la fluidez de inserción de Comprobantes Fotográficos y facturas largas. | ✅ Pasa |
| **Manejo de Operaciones (Stock)** | Rollback funcional y transaccional atómico. Cuando falla un inventario a la mitad de una orden, se anula la venta completa descartando cargos no procedentes. Alarmas visuales de escasez y bloqueo frontal antes de llegar al llenado de datos (`ValidarCarritoView`). | ✅ Pasa |
| **Seguridad de Archivos** | Blindaje frontal y trasero exigiendo payloads visuales obligatorios en la subida perimetral de nuevos productos, evitando la degradación estética. | ✅ Pasa |

**Análisis de fallos encontrados y resolución**

Durante las pruebas se detectaron **6 fallos de alta criticidad** y **2 fallos de experiencia de usuario (UX)** los cuales fueron neutralizados a lo largo de 5 rondas:

1. **Fallo (Crítico):** Colapso del parseador DRF al recibir multipartes complejos desde React durante el Checkout.
   * *Solución:* Re-ensamblado del Diccionario nativo antes de la serialización de Modelos acoplados.
2. **Fallo (Alto):** Generación maliciosa de nombres de Categorías ("Licores" vs "licore"). 
   * *Solución:* Expresiones regulares de compresión (`re.sub`) acoplado a diccionarios explícitos (Listas de Colisiones) independentes del estado de base de datos.
3. **Fallo (Crítico):** Fugas de Inventario (`transaction.atomic` no respetando salidas suaves HTTP).
   * *Solución:* Disparo forzado de errores de tipo (`raise ValidationError`) asegurando el _Rollback_ íntegro del gestor SQL subyacente de Django.
4. **Fallo (Alto):** Fotografías intermitentes en el módulo "Antojos".
   * *Solución:* Lógica de hidratación global de URLs basadas en el host fuente de la DB.
5. **Fallo (Medio):** Subidas "Fantasma" de catálogos (productos sin foto).
   * *Solución:* Tags Required dinámicos atados al hook nativo de carga frontend + Validación DRF.
6. **Fallo (Bajo):** Alerta tardía de Stock al momento de pagar.
   * *Solución:* Creación de un API intermedio para Validaciones Tempranas de Carrito.

# Explicación/Estrategia de Ramas (Git Branching Strategy)
Para este ciclo del proyecto decidimos emplear una estrategia ágil inspirada en Trunk-Based Development. En lugar de usar el clásico y laborioso GitFlow, decidimos que cada desarrollador (Kevin, Miguel, Mateo y David) manejaría ramas locales de corta duración (feature/inventario, feature/carrito, etc.).

Sin embargo, la estrategia clave que acordamos al subir el código a GitHub fue integrar los módulos a la rama principal (main) utilizando 'Squash and Merge'. Esta técnica comprime el historial de los commits de nuestras ramas de desarrollo y los fusiona como un solo avance directo sobre main. Elegimos esta estrategia deliberadamente porque nos permite mantener un árbol git log completamente lineal y limpio, evitando el ruido visual de decenas de 'merge commits' entrecruzados o ramas fantasmas abandonadas. Así garantizamos que la rama principal siempre contiene una versión funcional y estable del último módulo acoplado".


# Correcciones Post-Evaluación Sprint 1

> **Nota obtenida:** 4.06 / 5.0
> Las siguientes correcciones fueron implementadas al inicio del Sprint 2
> en respuesta directa a las observaciones de la evaluación.

---

## Calidad del Software — Criterios 3.1 y 3.2

**Observación del profesor:** *"No lo vi"*

**Problema identificado:** Durante el demo, ESLint fallaba con 14 errores en
8 archivos del frontend. La causa raíz era que `eslint.config.js` no tenía
configurado `eslint-plugin-react`, por lo que ESLint no reconocía el uso de
componentes importados en JSX (ej: `motion` de framer-motion), reportándolos
como variables no usadas.

**Correcciones aplicadas:**

- Se añadió `react/jsx-uses-vars` en `eslint.config.js` para que ESLint
  reconozca correctamente imports usados en JSX.
- Se eliminaron variables e imports declarados pero nunca referenciados en
  `InventoryAdminPage.jsx`, `Contact.jsx`, `Checkout.jsx` y `OrdersAdminPage.jsx`.
- Ruff en backend sin cambios — ya estaba limpio.

**Resultado final:**
- `npm run lint` → **0 errors, 0 warnings**
- `python -m ruff check .` → **All checks passed!**

**Commits:**
- `fix(frontend): resolve all ESLint errors - remove unused imports and variables`
- `fix(eslint): remove motion hacks and configure React plugin for JSX detection`

**Evidencias**

<img width="493" height="77" alt="evidencia ruff" src="https://github.com/user-attachments/assets/97174fbe-4d28-4508-b61d-951e29f9d0c3" />

<img width="505" height="111" alt="evidencia lint" src="https://github.com/user-attachments/assets/30315923-4e71-4064-8c29-561b6c205021" />




## Backlog y Ceremonias — Criterio 4.3

**Observación del profesor:** *"No vi ceremonias"*

Tomaremos la retroalimentación y ademas de reuniones documentaremos las ceremonias o daily asincronos de mensajes entre los miembros del grupo para el Sprint 2 quedan registradas en la página
[Entrega Sprint 2](./Entrega-Sprint-2).

---

## Ejecución de Pruebas — Criterio 2.2

**Observación del profesor:** *"¿Podríamos tener evidencias?"*

Tomaremos la retroalimentación Para el Sprint 2 la ejecución de pruebas se documenta con capturas de
pantalla y resultados en la página cuando se obtenga el error y no solo de cuando ya esta solucionado [Entrega Sprint 2](./Entrega-Sprint-2).

---

## Observación General

**Observación del profesor:** *"Se debe tener todos los prerrequisitos como
el servidor corriendo antes del espacio de la presentación"*

Para el Sprint 2: backend y frontend se inician mínimo 10 minutos antes
de la presentación y se verifica conectividad antes de entrar a la sala.

---

