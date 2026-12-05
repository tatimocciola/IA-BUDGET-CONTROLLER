# AI Budget Controller

Aplicación web para conciliar el seguimiento presupuestario interno de un área con el reporte de Finanzas, mediante reglas de negocio determinísticas y trazables.

Trabajo final de la materia IA Generativa del MBA UCEMA. Caso piloto: control presupuestario de Marketing (Brand Marketing) de una marca de consumo masivo. Todos los datos del repositorio son ficticios o anonimizados.

> **Estado:** proyecto en etapa inicial. Todavía no hay funcionalidades implementadas. Ver [Estado actual](#9-estado-actual).

---

## 1. Problema

Marketing controla su presupuesto con dos fuentes:

1. **Seguimiento interno:** planilla del equipo con órdenes de compra (OC), importes, proveedores, fechas de entrega y otros datos.
2. **Reporte de Finanzas (SAP):** extracto con los gastos efectivamente impactados en el sistema.

Conciliarlas a mano lleva tiempo y deja pasar errores: gastos no impactados o no detectados, diferencias de importe, proveedores incorrectos, imputaciones a otro OWNER, órdenes pendientes de recepción o facturación, provisiones omitidas y falta de trazabilidad sobre cómo se resolvió cada hallazgo.

## 2. Solución

Una aplicación web que permite cargar ambos archivos Excel, validarlos, normalizarlos y conciliarlos con reglas determinísticas. El resultado muestra coincidencias, diferencias y excepciones, con el detalle de los registros de origen que explican cada hallazgo, y se puede descargar como reporte.

Los cálculos, cruces y clasificaciones se resuelven con código testeable. La IA generativa no decide si una conciliación está OK ni calcula importes. Toda acción queda sujeta a revisión humana.

## 3. Objetivo

Que una persona de Marketing pueda, en pocos minutos y de forma reproducible:

1. cargar los dos archivos;
2. recibir alertas claras si el formato no es válido;
3. ejecutar la conciliación;
4. distinguir coincidencias de diferencias de importe, proveedor y OWNER;
5. identificar registros incompletos y movimientos fuera del cruce principal;
6. consultar el detalle de cada hallazgo;
7. descargar un reporte;
8. decidir qué acción tomar.

La prioridad es la confiabilidad y la explicabilidad del control.

## 4. Alcance del MVP

**Incluido**

- Carga del Excel de seguimiento interno y del reporte de Finanzas.
- Validación de columnas obligatorias, formatos y consistencia básica.
- Normalización sin alterar los archivos originales.
- Conciliación por OC, importe y proveedor.
- Control de OWNER independiente de la conciliación económica.
- Clasificación de diferencias y excepciones.
- Resultados con trazabilidad al registro de origen.
- Reporte descargable.

**Fuera del MVP**

- Integración directa con SAP.
- Envío automático de correos.
- Registro o modificación contable.
- Aprobación automática de provisiones.
- Gestión avanzada de usuarios y permisos.
- Expansión simultánea a otras marcas y áreas.
- IA generativa tomando decisiones de conciliación.

## 5. Funcionamiento (previsto)

1. La persona sube los dos archivos.
2. El sistema detecta la fila de encabezados, mapea las columnas y valida su presencia y formato.
3. Se generan copias normalizadas en memoria (los archivos originales no se modifican).
4. El motor de reglas cruza ambas fuentes y clasifica cada OC.
5. La interfaz muestra un resumen y el detalle por hallazgo.
6. La persona descarga el reporte en Excel.

Los archivos se procesan en memoria en cada solicitud. No se guardan en servidores ni en bases de datos.

## 6. Reglas de negocio

Cada regla está marcada como **definida** (acordada para el piloto) o **preliminar** (pendiente de validación con Finanzas).

### 6.1 Campos utilizados

| Concepto | Seguimiento interno | Reporte de Finanzas |
|---|---|---|
| Orden de compra (clave) | `orden_compra_id` | `orden_compra_id` (en SAP: *Documento de compras*) |
| Importe | `monto_seguimiento_ars` | `monto_contabilizado_ars` (en SAP: *Valor/mon.inf.*) |
| Proveedor | `proveedor_id` | `proveedor_id` |
| OWNER | `equipo_responsable` | `owner_finanzas` |
| Detalle de OWNER | — | `detalle_owner_finanzas` (se conserva; significado a validar) |
| Indicador de MIGO / ingreso | `documento_migo_id`, `mes_migo` | `migo_id` (en SAP: *Nº docum.refer.*) |
| Documento financiero | — | `documento_financiero_id` (en SAP: *Número de documento*; no es MIGO) |
| Fecha de entrega esperada | `fecha_entrega_esperada` | — |

En los archivos de ejemplo los encabezados están en la tercera fila; las dos primeras son título y nota.

### 6.2 Conciliación económica (definidas)

- **Clave:** la OC es la clave principal de cruce.
- **Importe:** coincidencia exacta a dos decimales. Tolerancia cero, configurable. No se redondea de forma que se oculten diferencias.
- **Proveedor:** se compara por `proveedor_id` y debe coincidir exactamente entre ambas fuentes.
- **Varias líneas en Finanzas para una OC:** se agrupan por OC y proveedor, se suman los importes y se conserva el detalle de cada línea.
- **Varios proveedores para una misma OC en Finanzas:** no se resuelve automáticamente; se marca para revisión manual.
- **OC duplicada en el seguimiento:** no se suma; se marca como duplicada para revisión.
- **Resultado OK:** si coinciden OC, importe y proveedor. El OK económico no implica que el OWNER sea correcto.
- **Finanzas sin OC:** se excluye del cruce y se informa en un bloque separado.
- **Seguimiento sin OC o sin importe:** no se descarta; se informa como registro incompleto.
- **Importes negativos:** corresponden a provisiones reversadas de meses anteriores. Si no tienen OC, se muestran en el bloque "Finanzas sin OC" marcados como posible reversa, sin sumarse a otros totales. Si tienen OC, se suman al total de la OC y se marcan para revisión.

### 6.3 Control de OWNER (definidas)

El control de OWNER es independiente del cruce económico.

- **Brand Marketing:** si la OC coincide pero Finanzas la imputa a otro OWNER, se marca inconsistencia de imputación.
- **Trade Marketing:** las líneas de Finanzas con OWNER Trade y sin OC en el seguimiento de Brand se excluyen del cruce y se informan aparte, con cantidad e importe.
- **Institucional:** se separa y se suma en un bloque propio.
- **Otros OWNER:** si una OC aparece en ambas fuentes con OWNER distinto, se concilia y se marca la inconsistencia.
- **OWNER vacío:** genera una alerta.

No se infiere ningún significado funcional a partir de las etiquetas anonimizadas (por ejemplo `AREA_01` a `AREA_04`).

### 6.4 MIGO, factura y provisiones (preliminares)

Estas reglas **no están validadas** con Finanzas. El sistema solo las usará para marcar casos a revisar, nunca para decidir una provisión.

- El equipo usa `Nº docum.refer.` (`migo_id`) como indicador de MIGO / ingreso de factura. En SAP estándar, MIGO suele asociarse a la recepción y MIRO a la factura: la nomenclatura está pendiente de validación.
- Una OC con MIGO dentro del mes en curso no requeriría provisión.
- Una OC sin MIGO al momento del control podría requerir provisión.
- Si existe MIGO o factura pero la OC no aparece en el extracto, requiere revisión.
- La fecha de entrega esperada se usa para evaluar vencimientos. Si falta, se informa el dato faltante; no se reemplaza por otro campo.

## 7. Tecnologías

| Uso | Tecnología |
|---|---|
| Motor de validación, normalización y conciliación | Python, pandas, openpyxl |
| Pruebas automatizadas | Pytest |
| API | FastAPI (prevista) |
| Interfaz web | Next.js (prevista) |
| Despliegue | Vercel |
| Control de versiones | GitHub |
| Asistencia de desarrollo | Claude Code |

## 8. Arquitectura

Arquitectura prevista para el MVP, en un único proyecto de Vercel:

```
web/       Interfaz Next.js (carga de archivos, resultados, descarga)   [prevista]
api/       Función Python (FastAPI) que expone el motor               [prevista]
engine/    Motor de reglas en Python puro, sin dependencias de la web
tests/     Pruebas Pytest del motor
```

- El motor (`engine/`) es independiente de la interfaz y de la API, y se prueba por separado.
- El procesamiento es sin estado: cada solicitud recibe los archivos, los procesa en memoria y devuelve el resultado y el reporte.
- Si los límites de las funciones de Vercel (tamaño, duración) resultaran insuficientes, la API puede separarse a otro servicio sin cambiar el motor.

## 9. Estado actual

| Componente | Estado |
|---|---|
| Definición funcional y reglas de negocio | Definida (provisiones: preliminar) |
| Estructura del repositorio y dependencias | En desarrollo |
| Carga, validación y normalización | Pendiente |
| Conciliación económica | Pendiente |
| Control de OWNER | Pendiente |
| Alertas de MIGO y entrega vencida | Pendiente (reglas preliminares) |
| Reporte descargable | Pendiente |
| API e interfaz web | Pendiente |
| Despliegue en Vercel | Pendiente |
| IA generativa | Futuro |

Todavía no hay funcionalidades implementadas ni resultados medidos.

## 10. Roadmap

1. Estructura del repositorio, README y dependencias.
2. Resultados esperados sobre los datasets de ejemplo.
3. Carga, validación y normalización, con pruebas.
4. Conciliación económica, con pruebas por regla.
5. Control de OWNER, con pruebas.
6. Alertas preliminares de MIGO y entrega vencida.
7. Reporte descargable en Excel.
8. API, interfaz web y despliegue en Vercel.
9. IA generativa para explicar hallazgos y redactar borradores, siempre bajo revisión humana.
10. Evolución futura: integración con SAP, historial, permisos y otras áreas.

## 11. Instalación

Requisitos: Python 3.12 o superior.

```bash
python -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
pytest
```

Las instrucciones para la interfaz web se agregarán cuando exista.

## 12. Datos y confidencialidad

- El repositorio es público. Solo contiene datos ficticios o anonimizados.
- Los archivos Excel y CSV están excluidos por defecto en `.gitignore`.
- No se suben credenciales, archivos `.env`, claves ni datos reales.
- La aplicación no modifica SAP, no aprueba provisiones ni envía correos.

## 13. Equipo

<!-- Completar solo con nombres confirmados. -->

- _A completar._
