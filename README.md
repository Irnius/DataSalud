# DataSalud · Vigilancia de IRA en La Libertad (2022–2024)

Proyecto del Grupo 8, **Data Salud Perú**. Integra la vigilancia de infecciones respiratorias agudas (IRA) y el directorio de establecimientos de salud (IPRESS) de La Libertad para apoyar la gestión epidemiológica de la DIRESA.

**Pregunta de gestión.** ¿Cómo se distribuyen los casos, hospitalizaciones y defunciones por IRA por provincia, distrito y semana en La Libertad entre 2022 y 2024, y qué red de establecimientos de salud existe en cada distrito?

## Equipo

| Integrante | Bloque |
|---|---|
| Carlos Mercado | Automatización; ETL |
| Abraham Pereda | Seguridad |
| Diego Rodriguez | Inteligencia de negocios |

## Estructura del repositorio

```
DataSalud/
├── README.md              este archivo
├── datos/                 ficha de datasets y CSV recortados
├── sql/                   scripts de SQL Server, del 00 al 13
├── mongodb/               CRUD de MongoDB
├── analitica/             ETL y cubo con PySpark
├── cubo/                  proyecto de Analysis Services
├── dashboard/             proyecto de Power BI
├── informe/               informe, anexos y matriz de trazabilidad
└── evidencias/            capturas de pantalla
```

## Orden de ejecución

Todos los scripts se ejecutan en SSMS sobre SQL Server Express, en este orden. Los CSV deben estar en `C:\DataSalud\datos\` y los respaldos se guardan en `C:\DataSalud\respaldo\`.

| Paso | Script | Qué hace |
|---|---|---|
| 1 | `00_Crear_BD.sql` | Crea la base DataSalud |
| 2 | `01_Tablas_Stg.sql` | Crea las tablas de entrada y la bitácora de cargas |
| 3 | `02_Carga_version_completada.sql` | Carga los dos CSV con transacción y registro de errores |
| 4 | `03_Verificacion.sql` | Compara conteos y sumas de control contra el origen |
| 5 | `04_Capa_Limpia.sql` | Crea las tablas limpias, de rechazos y de auditoría |
| 6 | `05_Funciones.sql` | Funciones `fn_EsUbigeoValido` y `fn_ResumenIRA` |
| 7 | `06_Procedimientos.sql` | Procedimientos de carga con TRY/CATCH, transacciones y SAVEPOINT |
| 8 | `07_Triggers.sql` | Triggers de auditoría e integridad |
| 9 | `07b_Ejecutar_Cargas.sql` | Ejecuta las cargas, primero en simulación |
| 10 | `07c_Pruebas_Triggers_y_Excepciones.sql`, `07d_Evidencia_Automatizacion.sql` | Pruebas y evidencia de la automatización |
| 11 | `08_Roles_Seguridad.sql`, `9_Pruebas_Roles.sql` | Tres roles y pruebas de rechazo de escritura |
| 12 | `10_Respaldo.sql` | Respaldo FULL y DIFFERENTIAL, y restore en una copia |
| 13 | `11_Indice_Rendimiento.sql` | Índice con métricas antes y después |
| 14 | `12b_DW_Unificado_ETL.sql` | Modelo dimensional y procedimiento `usp_ETL_DW` |
| 15 | `13_Cubo_OLAP.sql` | Vistas del cubo OLAP y del dashboard |

Fuera de SQL Server:

- **MongoDB:** `mongodb/12_MongoDB_CRUD.js`, en mongosh, un comando a la vez.
- **PySpark:** ver `analitica/README.md`.
- **Dashboard:** abrir el proyecto de `dashboard/` en Power BI Desktop.

## Requisitos

- SQL Server 2025 Express y SQL Server Management Studio.
- MongoDB Community Server y MongoDB Compass.
- Power BI Desktop.
- Python 3.9 o posterior con Java 17 o 21, para PySpark.
- Visual Studio con la extensión de proyectos de Analysis Services, para el cubo.

## Resultados verificados

| Control | Resultado |
|---|---:|
| Registros de vigilancia IRA | 12 451 |
| Establecimientos del directorio | 677 |
| Combinaciones de distrito, año y semana | 11 886 |
| Distritos de vigilancia con IPRESS en el directorio | 83 de 84 |
| IRA sin neumonía | 211 245 |
| Neumonías | 4 081 |
| Hospitalizados | 2 134 |
| Defunciones | 355 |
| Filas del hecho en el Data Warehouse | 37 353 |
| Pruebas de roles | 19 de 19 correctas |
| Restore de respaldo | Conteos idénticos en cinco tablas |
| Índice por año y provincia | Lecturas lógicas de 172 a 11 |

Los totales del origen, del Data Warehouse y del cubo se conciliaron con diferencia cero.

## Datos y protección

- Los datos provienen del Ministerio de Salud (MINSA): el directorio IPRESS y la vigilancia epidemiológica de IRA.
- Se retiró la columna con los nombres de los responsables de cada establecimiento por tratarse de datos personales (Ley N.º 29733). No se corrigió ningún valor.
- El repositorio no incluye los archivos originales con esa columna, ni los respaldos `.bak`, ni credenciales.

## Trazabilidad

La matriz que enlaza cada logro con su tema, paso, sección del informe, criterio y evidencia está en `informe/`.

## Limitaciones

- Un distrito de vigilancia no tiene establecimientos en el directorio entregado.
- Los datos no incluyen población, por lo que no se calculan tasas por habitante.
- Las defunciones pasan de 34 en 2022 a 164 en 2023, y la fuente no explica el cambio.
