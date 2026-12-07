# Diseño técnico — Catálogo de productos

Estado: diseño funcional/técnico, pendiente de validar contra el esquema real.
Rama: `feature/catalogo-productos-diseno`
Base: `security/phase-1-hardening`

## 1. Decisiones confirmadas

- El margen se configura individualmente por presentación comercial (variante), no como valor heredado de marca o categoría.
- El redondeo del precio sugerido es hacia arriba al siguiente múltiplo de ARS 100.
- Una presentación puede tener varios códigos de barras.
- Todos los códigos asociados a una presentación identifican el mismo SKU, precio y stock.
- El catálogo se importa con previsualización y confirmación; no se crean ni actualizan registros sin aprobación.
- Cambiar el costo no cambia silenciosamente el precio de venta vigente.
- No se ejecutan migraciones ni escrituras en el proyecto Supabase productivo durante esta etapa.

## 2. Modelo lógico propuesto

Este es un modelo objetivo, no una afirmación de que las tablas ya existan. Antes de implementarlo hay que inspeccionar el esquema actual y adaptar los nombres/relaciones para preservar el POS.

### brands
- id (uuid, PK)
- name (text, requerido)
- normalized_name (text, único; para evitar duplicados por mayúsculas/espacios)
- description (text, opcional)
- logo_path (text, opcional; referencia a Supabase Storage si se implementa)
- active (boolean, default true)
- created_at, updated_at

Las marcas usadas por productos se desactivan, no se eliminan.

### categories
- id (uuid, PK)
- name (text, requerido)
- parent_id (uuid, FK a categories, nullable)
- active (boolean)
- created_at, updated_at

Permite categorías y subcategorías sin codificar una lista fija en la aplicación.

### products
- id (uuid, PK)
- name (text, requerido)
- brand_id (uuid, FK)
- category_id (uuid, FK)
- description (text, nullable)
- active (boolean)
- created_at, updated_at

Representa la identidad comercial general del producto, independiente del tamaño.

### product_variants
- id (uuid, PK)
- product_id (uuid, FK)
- sku (text, único, nullable si el SKU todavía no se asignó)
- presentation_label (text; por ejemplo, "20 kg")
- net_content (numeric, nullable)
- net_content_unit (text, nullable; kg, g, L, ml, unidad)
- margin_percent (numeric, requerido; individual por variante)
- active (boolean)
- created_at, updated_at

La variante es la unidad de inventario y venta. Stock, costo, margen y códigos de barras deben corresponder a esta unidad, salvo que el esquema actual del POS requiera otra adaptación.

### product_barcodes
- id (uuid, PK)
- variant_id (uuid, FK a product_variants)
- barcode (text, requerido, único global)
- is_primary (boolean, default false)
- created_at

El código se almacena como texto para preservar ceros iniciales y admitir distintos formatos. Índice único global sobre barcode y un índice único parcial que permita como máximo un código principal por variante. No se deben convertir los códigos a número.

### product_cost_history
- id (uuid, PK)
- variant_id (uuid, FK)
- cost_amount (numeric(14,2), requerido, >= 0)
- currency_code (text, default 'ARS')
- supplier_id (uuid, nullable hasta validar el módulo de proveedores)
- source (text; por ejemplo, importación, compra o edición manual)
- recorded_at (timestamptz)
- recorded_by (uuid, referencia al usuario autenticado cuando corresponda)

Cada cambio de costo agrega un registro; no sobrescribe el historial. La fuente/proveedor se vinculará al modelo de compras cuando ese módulo exista.

### price_lists y product_prices
- price_lists: listas como minorista y, si se decide, mayorista.
- product_prices: variant_id, price_list_id, sale_price, active/effective dates, updated_at, updated_by.
- Restricción única para la combinación vigente de variante y lista, según el modelo temporal que se defina.

El margen individual se guarda en la variante. La lista define el precio publicado; no debe confundirse con el margen.

## 3. Regla de cálculo

Se propone mantener importes en NUMERIC/decimal, nunca en punto flotante binario.

Precio base = costo vigente × (1 + margen_percent / 100)

Precio sugerido = CEIL(precio base / 100) × 100

Ejemplo: costo ARS 10.250 y margen sobre costo 25%:
- Base: ARS 12.812,50
- Sugerido: ARS 12.900

El cálculo genera un precio sugerido. El precio publicado se persiste separadamente y solo cambia con confirmación explícita.

Nota funcional pendiente de confirmar: esta fórmula interpreta el porcentaje como recargo sobre costo (markup). Si el negocio quiere margen bruto sobre precio de venta, la fórmula sería distinta.

## 4. Seguridad y permisos

Las tablas del esquema expuesto deben tener RLS habilitado y políticas basadas en el perfil/rol real ya implementado. No usar user_metadata para autorizar.

Matriz funcional propuesta, a validar contra los permisos existentes:
- owner: alta, edición, desactivación y administración completa del catálogo.
- manager: alta/edición de catálogo y precios, sujeto a las reglas actuales del sistema.
- cashier: lectura de productos, variantes, códigos de barras y precios necesarios para vender; sin lectura de costos/márgenes ni escritura de catálogo.

Los grants de Data API y las políticas RLS son capas distintas y deben revisarse juntas. No se debe exponer una tabla nueva solo por crearla; habilitar los grants mínimos requeridos por el cliente y comprobar las políticas.

## 5. Importación Excel

Flujo previsto:
1. Leer el archivo en el cliente/servidor sin persistirlo automáticamente.
2. Mapear columnas y normalizar espacios/capitalización sin alterar el texto original.
3. Resolver marcas y categorías existentes; proponer altas nuevas para revisión.
4. Identificar productos/variantes por claves revisables (SKU/código existente y combinación de marca, nombre y presentación); no deduplicar solo por nombre.
5. Validar costos, márgenes, presentaciones y códigos de barras.
6. Mostrar filas válidas, advertencias y errores.
7. Exigir confirmación explícita antes de insertar/actualizar.
8. Registrar resumen de importación y origen para auditoría.

No se debe inventar marca, costo, margen ni código faltante. Los registros ambiguos quedan pendientes.

## 6. Integración con POS

- El escáner consulta primero product_barcodes.barcode y obtiene la variante exacta.
- El carrito continúa usando el identificador de variante que corresponda al modelo actual de stock.
- Los distintos códigos de una variante no crean stock duplicado.
- La búsqueda por nombre/SKU sigue funcionando.
- Los cambios de esquema deben mantener compatibilidad con las ventas y movimientos de stock existentes.

## 7. Pruebas requeridas

- Varios códigos distintos resuelven a la misma variante.
- Un mismo código no puede asociarse a dos variantes.
- Se preservan ceros iniciales en códigos.
- Como máximo un código principal por variante.
- Costo cero permitido si el negocio lo necesita; costos negativos rechazados.
- Margen individual no se altera al actualizar costo.
- El redondeo siempre sube al siguiente múltiplo de 100, incluidos importes ya múltiplos de 100.
- Precio sugerido no sobrescribe el precio publicado.
- Cashier no puede leer costos/márgenes ni modificar catálogo.
- RLS deniega accesos no autorizados.
- Importación detecta duplicados/errores y no persiste antes de confirmar.
- Pruebas de regresión del POS: búsqueda, escaneo, venta y descuento de stock.

## 8. Bloqueos antes de migrar

La consulta de metadatos del proyecto Supabase no estuvo disponible durante la revisión y el proyecto aparece como INACTIVE en la consulta de proyectos. Por eso aún no se pudo inspeccionar el DDL real, las tablas, las claves foráneas, RLS ni los datos actuales.

Siguiente paso: recuperar acceso/estado del proyecto y hacer una inspección estrictamente de solo lectura. Después se comparará este modelo con las tablas actuales (en particular public.products y el modelo de stock) y se preparará una migración revisable. No ejecutar migraciones, SQL de escritura, seeds, cambios de permisos ni despliegues productivos hasta contar con revisión y autorización explícita.

## 9. Herramientas y compatibilidad

El README del repositorio identifica Next.js 15, TypeScript, Supabase y PostgreSQL 17. La guía de puesta en marcha indica que public.products forma parte del catálogo actual y que el catálogo debe estar cargado antes de operar. Por lo tanto, la implementación debe extender o adaptar ese modelo existente, no crear una tabla products paralela sin verificarlo.

La CI actual valida dependencias, tests, TypeScript, lint y build. La futura entrega debe sumar pruebas de esquema/RLS y pruebas de integración/E2E del POS en un entorno separado.
