# Pulso TI — Dashboard de Indicadores de Soporte Informático

Dashboard web orientado al análisis de incidencias y mantenimientos de un área de soporte TI. Su objetivo es transformar registros técnicos en indicadores y visualizaciones que faciliten el seguimiento de la atención.

**Alcance de este repositorio:** demostración interactiva del frontend. La implementación integral con API PHP y MySQL se preparó por separado; no está alojada en GitHub Pages y queda pendiente su validación de integración.

## Funcionalidades

- Visualización de indicadores de gestión (KPIs).
- Total de registros, tasa de resolución y tiempo medio de resolución.
- Gráficos por mes y categoría de atención.
- Filtros interactivos por fecha, categoría y estado.
- Tabla de registros y exportación del conjunto filtrado en CSV.
- Recalculo de indicadores según la selección del usuario.
- Visualización con Chart.js cuando está disponible y gráficos HTML de respaldo.

## Stack tecnológico

| Capa | Versión integral | Demo web |
|---|---|---|
| Frontend | HTML5, CSS3 y JavaScript | HTML5, CSS3 y JavaScript |
| Visualización | Chart.js y gráficos HTML | Chart.js y gráficos HTML |
| Backend | PHP 8.1+ y API JSON de lectura | Datos sintéticos en JavaScript |
| Datos | MySQL/MariaDB mediante PDO | Datos sintéticos |

## Arquitectura de la versión integral

```mermaid
flowchart LR
    A[(MySQL: eventos de soporte)] --> B[API PHP / JSON]
    B --> C[Procesamiento JavaScript]
    C --> D[KPIs, gráficos y tabla]
```

La API preparada devuelve los registros del conjunto de datos de soporte en JSON. El frontend procesa los registros, aplica filtros y calcula los indicadores para mantener sincronizados los gráficos y la tabla.

## Cálculo de KPIs

- **Registros totales:** cantidad de eventos seleccionados.
- **Tasa de resolución:** registros resueltos / registros seleccionados × 100.
- **Tiempo medio:** promedio de horas de los registros resueltos con duración registrada.
- **Mantenimientos:** cantidad de registros de la categoría Mantenimiento.

## Probar la demostración

Abre `index.html` en un navegador moderno. Puedes cambiar los filtros y comprobar la actualización de los indicadores, gráficos y exportación. Sin conexión a la CDN, los gráficos HTML de respaldo mantienen visible la información.

## Despliegue y estado

La demo puede publicarse en GitHub Pages. La versión integral requiere PHP 8.1+, PDO MySQL y un servidor compatible, como XAMPP. Su código backend y esquema SQL se encuentran en la distribución independiente del proyecto; deben validarse en un entorno local antes de un despliegue real.

La demostración contiene exclusivamente datos sintéticos y no consulta una base de datos remota.

## Competencias aplicadas

JavaScript, visualización de datos, Chart.js, consumo de API JSON, SQL, cálculo de KPIs y análisis de información de soporte TI.
