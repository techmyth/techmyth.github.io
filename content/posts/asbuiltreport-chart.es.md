---
title: 'AsBuiltReport.Chart: Añadir gráficas a módulos de reportes de PowerShell'
date: '2026-12-20T10:00:00-04:00'
author: 'Jonathan Colon'
draft: false
tags:
    - AsBuiltReport
    - Powershell
    - Automation
    - Reporting
---

Hola desde el Caribe 🥥🌴🌺🌅🌊,

La documentación técnica es mucho más fácil de entender cuando los valores importantes se presentan visualmente. Una tabla muestra los datos en detalle, pero una gráfica puede revelar rápidamente distribuciones, capacidad, tendencias o excepciones.

En este artículo mostraré cómo utilizar [AsBuiltReport.Chart](https://github.com/AsBuiltReport/AsBuiltReport.Chart) para añadir gráficas a un módulo de [AsBuiltReport](https://www.asbuiltreport.com/). Los ejemplos están basados en la guía oficial [Adding Charts to a Report Module](https://www.asbuiltreport.com/dev-guide/adding-charts-to-a-report-module/).

## ¿Qué es AsBuiltReport.Chart?

`AsBuiltReport.Chart` es un módulo opcional de PowerShell que añade cmdlets para generar gráficas en los módulos de AsBuiltReport. Las gráficas se generan en memoria como imágenes codificadas en Base64 y se integran directamente en el reporte de PScribo, por lo que no es necesario crear archivos de imagen intermedios.

Actualmente el módulo admite ocho tipos de gráficas:

* Pie
* Donut
* Barras
* Barras apiladas
* Barra apilada individual
* Radar
* Heatmap
* Signal

> Las imágenes de gráficas actualmente requieren Windows debido a la restricción de plataforma de `System.Drawing.Common` en las versiones modernas de .NET. Los reportes generados en Linux o macOS no pueden renderizar estas imágenes.

## Instalación

Instala el módulo desde PowerShell Gallery:

```powershell
Install-Module -Name AsBuiltReport.Chart -Scope CurrentUser
```

Si el módulo de gráficas es una dependencia de tu módulo de reportes, decláralo en el manifiesto:

```powershell
RequiredModules = @(
    @{
        ModuleName    = 'AsBuiltReport.Core'
        ModuleVersion = '1.6.4'
    }
    @{
        ModuleName    = 'AsBuiltReport.Chart'
        ModuleVersion = '0.3.4'
    }
)
```

Declarar la dependencia permite que PowerShell instale y cargue el módulo requerido cuando se instala el módulo de reportes.

## Patrón de integración

El flujo básico es:

1. Obtener los datos de la infraestructura.
2. Convertir las etiquetas a `[string[]]`.
3. Convertir los valores numéricos a `[double[]]`.
4. Generar la gráfica utilizando `-Format base64`.
5. Pasar el resultado al cmdlet `Image` de PScribo.

```powershell
$sampleData = [ordered]@{
    'Exitoso' = 85
    'Advertencia' = 12
    'Fallido' = 3
}

$chartLabels = [string[]]$sampleData.Keys
$chartValues = [double[]]$sampleData.Values

$chartFileItem = New-PieChart `
    -Title 'Resultados de validación del reporte' `
    -Values $chartValues `
    -Labels $chartLabels `
    -Width 600 `
    -Height 400 `
    -Format base64 `
    -EnableLegend `
    -LegendOrientation Vertical `
    -LegendAlignment UpperRight

if ($chartFileItem) {
    Image `
        -Text 'Distribución de resultados de validación' `
        -Align Center `
        -Percent 100 `
        -Base64 $chartFileItem
}
```

El cmdlet `Image` debe ejecutarse dentro de un bloque `Section` de PScribo, igual que el resto del contenido del reporte.

## Preparación correcta de los datos

Convierte explícitamente los arreglos que se pasan al cmdlet de gráficas. Esto evita problemas de conversión cuando los valores provienen de propiedades calculadas, consultas a bases de datos o resultados de un pipeline de PowerShell.

```powershell
$chartLabels = [string[]]$data.Label
$chartValues = [double[]]$data.Value
```

Para una gráfica con varias series, utiliza un arreglo de arreglos y mantén consistente el orden de las etiquetas, categorías y valores.

## Selección del tipo de gráfica

Utiliza una gráfica **pie** o **donut** para mostrar proporciones como estados de máquinas virtuales, cumplimiento de parches o consumo de licencias. Una gráfica de **barras** es útil para comparar valores discretos, como los resultados de trabajos de respaldo por estado.

Utiliza una gráfica de **barras apiladas** para mostrar la composición de cada total, por ejemplo, la capacidad utilizada y disponible de los repositorios. Una **barra apilada individual** es útil cuando un recurso se divide entre varias categorías de carga.

Utiliza una gráfica **signal** para datos de series de tiempo, como utilización de CPU o rendimiento de almacenamiento. Una gráfica de **radar** permite comparar varias dimensiones entre sitios o sistemas. Un **heatmap** es útil para mostrar la intensidad o el estado de valores distribuidos en dos dimensiones.

## Ejemplo: resultados de trabajos de respaldo

El siguiente ejemplo agrupa los trabajos de respaldo por su estado más reciente y presenta el resultado como una gráfica de barras:

```powershell
$jobs = @(
    [pscustomobject]@{ LatestStatus = 'Success' }
    [pscustomobject]@{ LatestStatus = 'Success' }
    [pscustomobject]@{ LatestStatus = 'Warning' }
    [pscustomobject]@{ LatestStatus = 'Failed' }
    [pscustomobject]@{ LatestStatus = 'None' }
)

$sampleData = [ordered]@{
    'Success' = ($jobs | Where-Object LatestStatus -eq 'Success').Count
    'Warning' = ($jobs | Where-Object LatestStatus -eq 'Warning').Count
    'Failed'  = ($jobs | Where-Object LatestStatus -eq 'Failed').Count
    'None'    = ($jobs | Where-Object LatestStatus -eq 'None').Count
}

$chartFileItem = New-BarChart `
    -Title 'Resultados de trabajos de respaldo' `
    -Values ([double[]]$sampleData.Values) `
    -Labels ([string[]]$sampleData.Keys) `
    -LabelXAxis 'Estado' `
    -LabelYAxis 'Cantidad de trabajos' `
    -Width 600 `
    -Height 400 `
    -Format base64

if ($chartFileItem) {
    Image -Text 'Resultados de trabajos de respaldo' -Align Center -Percent 100 -Base64 $chartFileItem
}
```

El resultado puede integrarse en el reporte generado:

![Gráfica de resultados de trabajos de respaldo](/img/2026/asbuiltreport-chart/backup-job-results.png#center)

## Recomendaciones

Las gráficas deben apoyar la narrativa del reporte, no reemplazar los datos originales. Conserva disponible la tabla o lista detallada, utiliza etiquetas claras y selecciona una gráfica que responda una pregunta específica. Para mantener consistencia entre reportes, utiliza los mismos colores, dimensiones y títulos en todos los módulos.

Como las imágenes se generan en memoria, este enfoque mantiene limpio el proceso de generación y evita archivos temporales que tendrían que administrarse o eliminarse.

Para consultar la lista completa de parámetros y ejemplos, visita la [guía de desarrollo de AsBuiltReport.Chart](https://www.asbuiltreport.com/dev-guide/adding-charts-to-a-report-module/).

¡Hasta la Próxima!

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/F1F8DEV80)
