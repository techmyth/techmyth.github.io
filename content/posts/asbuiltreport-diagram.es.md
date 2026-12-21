---
title: 'AsBuiltReport.Diagram: Añadir diagramas de infraestructura a un módulo de reportes'
date: '2026-12-20T11:00:00-04:00'
author: 'Jonathan Colon'
draft: false
tags:
    - AsBuiltReport
    - Powershell
    - Automation
    - Diagram
---

Hola desde el Caribe 🥥🌴🌺🌅🌊,

Los reportes de infraestructura son más útiles cuando explican relaciones y no solamente valores de configuración. Un diagrama puede mostrar cómo se conectan los sistemas, qué componentes pertenecen a un nivel y dónde encaja un proceso o dependencia dentro del ambiente.

En este artículo mostraré cómo crear un diagrama con [AsBuiltReport.Diagram](https://github.com/AsBuiltReport/AsBuiltReport.Diagram) e integrarlo en un módulo de AsBuiltReport. Los ejemplos están basados en [Example15.ps1](https://github.com/AsBuiltReport/AsBuiltReport.Diagram/blob/dev/Examples/Example15.ps1) y en el diagrama de procesos utilizado por [AsBuiltReport.System.Resources](https://github.com/AsBuiltReport/AsBuiltReport.System.Resources/blob/dev/AsBuiltReport.System.Resources/Src/Private/Get-AbrProcessDiagram.ps1).

## ¿Qué es AsBuiltReport.Diagram?

`AsBuiltReport.Diagram` es un módulo de PowerShell que combina el lenguaje DSL de [PSGraph](https://psgraph.readthedocs.io/en/latest/) con Graphviz y los asistentes de AsBuiltReport. Proporciona cmdlets para crear nodos, conexiones, grupos, tablas, iconos, formas y espaciadores.

El flujo de trabajo tiene dos partes:

1. Construir un objeto de diagrama con PSGraph y los cmdlets de AsBuiltReport.Diagram.
2. Renderizar el diagrama en uno o más formatos para guardarlo o integrarlo en un reporte.

## Instalación

Instala el módulo desde PowerShell Gallery:

```powershell
Install-Module -Name AsBuiltReport.Diagram -Scope CurrentUser
```

Si un módulo de reportes requiere diagramas, declara la dependencia en su manifiesto:

```powershell
RequiredModules = @(
    @{
        ModuleName    = 'AsBuiltReport.Core'
        ModuleVersion = '1.6.4'
    }
    @{
        ModuleName    = 'AsBuiltReport.Diagram'
        ModuleVersion = '1.0.15'
    }
)
```

La versión exacta debe corresponder a las funcionalidades y requisitos mínimos del módulo de reportes.

## Crear un diagrama independiente

El primer paso es definir la carpeta de salida, el directorio de iconos y el diccionario de imágenes. Graphviz necesita la ruta de los iconos cuando se utilizan imágenes personalizadas.

```powershell
$OutputFolderPath = Resolve-Path -Path '~\Desktop\'
$IconPath = Join-Path -Path $PSScriptRoot -ChildPath 'Icons'

$Images = @{
    'Server' = 'Server.png'
    'Router' = 'Router.png'
    'Cloud'  = 'Cloud.png'
}
```

Las claves de `$Images` son nombres lógicos utilizados por los cmdlets. Los valores son archivos almacenados en el directorio de iconos. Para obtener mejores resultados, utiliza iconos de aproximadamente 100–150 píxeles.

### Añadir nodos y conexiones

`Add-NodeIcon` crea un nodo con un icono y propiedades opcionales. `Add-NodeEdge` conecta dos nodos y permite controlar etiquetas, colores, grosor, dirección y estilo de línea.

```powershell
$ServerInfo = [PSCustomObject][ordered]@{
    'OS'      = 'Windows Server'
    'Version' = '2022'
    'Role'    = 'Application'
}

Add-NodeIcon `
    -Name 'App-Server-01' `
    -AditionalInfo $ServerInfo `
    -ImagesObj $Images `
    -IconType 'Server' `
    -NodeObject

Add-NodeIcon `
    -Name 'Core-Router' `
    -ImagesObj $Images `
    -IconType 'Router' `
    -NodeObject

Add-NodeEdge `
    -From 'Core-Router' `
    -To 'App-Server-01' `
    -EdgeLabel 'HTTPS' `
    -EdgeStyle 'dashed' `
    -EdgeThickness 2
```

### Agrupar objetos con SubGraph

`SubGraph` crea un clúster de Graphviz que agrupa nodos relacionados. Es útil para niveles de aplicación, clústeres, sitios o límites lógicos de infraestructura.

```powershell
$Diagram = & {
    SubGraph Application -Attributes @{
        Label    = 'Application Tier'
        fontsize = 22
        style    = 'dashed,rounded'
        color    = 'darkgray'
    } {
        Add-NodeIcon -Name 'Web-01' -ImagesObj $Images -IconType 'Server' -NodeObject
        Add-NodeIcon -Name 'App-01' -ImagesObj $Images -IconType 'Server' -NodeObject
        Add-NodeEdge -From 'Web-01' -To 'App-01' -EdgeLabel 'gRPC'
    }
}
```

El valor que devuelve el bloque de script es el objeto de diagrama que puede pasarse al cmdlet de renderizado.

### Controlar el diseño

Graphviz selecciona el diseño final, pero puedes guiarlo utilizando `Rank`, atributos de conexiones y nodos espaciadores. El ejemplo `Example15.ps1` utiliza `Rank` para alinear nodos horizontalmente y `Add-NodeSpacer` para corregir un diseño desigual.

```powershell
Add-NodeSpacer -Name 'SpaceLeft' -ShapeWidth 2 -ShapeHeight 1 -ShapeOrientation 0
Add-NodeSpacer -Name 'SpaceRight' -ShapeWidth 2 -ShapeHeight 1 -ShapeOrientation 0

Rank -Nodes 'SpaceLeft', 'Web-Server-Farm', 'SpaceRight'
```

Los espaciadores son especialmente útiles cuando una granja, clúster o tabla debe permanecer centrada sobre varios nodos posteriores.

## Añadir tablas y formas personalizadas

Los diagramas no tienen que contener únicamente nodos con iconos. `Add-HtmlTable` puede añadir información estructurada, mientras que `Add-NodeShape` puede representar componentes como firewalls, balanceadores o límites lógicos.

```powershell
$Interfaces = @(
    'G0/0:'
    '192.168.5.10/24'
    'S0/0:'
    '164.42.203.10/30'
)

Add-HtmlTable `
    -Name 'RouterNetworkInfo' `
    -Rows $Interfaces `
    -ColumnSize 2 `
    -TableBorder 1 `
    -Subgraph `
    -SubgraphLabel 'Interfaces'

Add-NodeShape `
    -Name 'Firewall' `
    -Shape rectangle `
    -ShapeStyle filled `
    -ShapeFillColor 'red:white' `
    -ShapeLabelPosition center
```

`Add-HtmlSignatureTable` también puede añadir información del autor o la compañía como pie del diagrama. El ejemplo completo `Example15.ps1` demuestra cómo combinar una tabla de firma, iconos personalizados, una granja de servidores web, un router, un firewall y un nodo de nube.

## Renderizar el diagrama

Cuando el diagrama está listo, utiliza `New-AbrDiagram` para generar los formatos solicitados:

```powershell
New-AbrDiagram `
    -InputObject $Diagram `
    -OutputFolderPath $OutputFolderPath `
    -Format @('png', 'svg') `
    -MainDiagramLabel 'Application Infrastructure' `
    -Filename 'ApplicationInfrastructure' `
    -Direction top-to-bottom `
    -IconPath $IconPath `
    -ImagesObj $Images
```

El parámetro `-Format` puede generar formatos como PNG, SVG y PDF, dependiendo de la configuración disponible de Graphviz. Utiliza `-DraftMode:$true` durante el desarrollo para hacer visibles los elementos auxiliares.

## Integrar un diagrama en un módulo de reportes

En un módulo de AsBuiltReport, normalmente el diagrama se construye en una función privada y se devuelve como un objeto de diagrama. Luego, la función del reporte pasa ese objeto a un asistente de exportación.

La implementación `Get-AbrProcessDiagram` de AsBuiltReport.System.Resources sigue este patrón:

1. Lee las opciones del reporte y la configuración del tema.
2. Selecciona los datos que se mostrarán.
3. Crea un `SubGraph` que contiene el sistema y los nodos de procesos.
4. Añade iconos y propiedades adicionales de CPU y memoria.
5. Conecta los nodos con líneas.
6. Devuelve el objeto de diagrama al invocador.

El diagrama de procesos puede resumirse así:

```powershell
$Process = Get-Process |
    Sort-Object -Property CPU -Descending |
    Select-Object -First 5

SubGraph ProcessH -Attributes @{
    Label     = 'Process Hierarchy'
    style     = 'dashed,rounded'
    color     = $EdgeColor
    fontcolor = $FontColor
} {
    Add-NodeIcon `
        -Name 'System' `
        -IconType 'Process' `
        -ImagesObj $Images `
        -NodeObject

    $Process | ForEach-Object {
        Add-NodeIcon `
            -Name $_.Name `
            -IconType 'Process' `
            -ImagesObj $Images `
            -AditionalInfo @{
                'CPU Usage'    = $_.CPU
                'Memory Usage' = $_.WorkingSet
            } `
            -NodeObject

        Add-NodeEdge `
            -From 'System' `
            -To $_.Name `
            -EdgeStyle 'dashed' `
            -EdgeColor $EdgeColor
    }
}
```

La implementación de producción también cambia los estilos de conexiones, fuentes, fondos y depuración según `DiagramTheme` y `EnableDiagramDebug`. Es un patrón útil: mantén separada la lógica del diagrama de la recopilación de datos y permite que las opciones del reporte controlen la presentación.

El resultado del diagrama de jerarquía de procesos puede verse así:

![Diagrama de jerarquía de procesos](/img/2026/asbuiltreport-diagram/process-hierarchy.png#center)

Después de devolver el diagrama, el reporte puede renderizarlo con una función de exportación:

```powershell
$Diagram = Get-AbrProcessDiagram

Export-AbrSystemDiagram `
    -DiagramObject $Diagram `
    -MainDiagramLabel 'Process Hierarchy Diagram' `
    -FileName 'ProcessDiagram'
```

El asistente y sus parámetros exactos dependen del módulo de reportes. El límite importante es que la función privada construye el diagrama, mientras la capa del reporte controla dónde y cómo se renderiza.

## Recomendaciones prácticas

Utiliza nombres de nodos estables, mantén las etiquetas cortas y recopila únicamente los datos que ayuden a explicar la relación. Utiliza `DraftMode` o `EnableDiagramDebug` para solucionar problemas de diseño y luego oculta las conexiones auxiliares y los nodos espaciadores en el resultado final.

Mantén el diccionario de iconos junto a los recursos del módulo y valida que cada `IconType` tenga una imagen correspondiente. Si el diagrama se vuelve demasiado denso, divídelo en diagramas enfocados en lugar de intentar mostrar todo el ambiente en una sola imagen.

Para consultar más ejemplos, revisa los [ejemplos de AsBuiltReport.Diagram](https://github.com/AsBuiltReport/AsBuiltReport.Diagram/tree/dev/Examples) y el [diagrama de procesos de AsBuiltReport.System.Resources](https://github.com/AsBuiltReport/AsBuiltReport.System.Resources/blob/dev/AsBuiltReport.System.Resources/Src/Private/Get-AbrProcessDiagram.ps1).

¡Hasta la Próxima!

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/F1F8DEV80)
