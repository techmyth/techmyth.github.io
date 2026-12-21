---
title: 'AsBuiltReport.Diagram: Adding infrastructure diagrams to a report module'
date: '2026-12-20T11:00:00-04:00'
author: 'Jonathan Colon'
draft: false
tags:
    - AsBuiltReport
    - Powershell
    - Automation
    - Diagram
---

Hello from the Caribbean 🥥🌴🌺🌅🌊,

Infrastructure reports are more useful when they explain relationships, not only configuration values. A diagram can show how systems connect, which components belong to a tier, and where a process or dependency fits in the environment.

In this article I will show how to create a diagram with [AsBuiltReport.Diagram](https://github.com/AsBuiltReport/AsBuiltReport.Diagram) and integrate the result into an AsBuiltReport module. The examples are based on the [Example15.ps1](https://github.com/AsBuiltReport/AsBuiltReport.Diagram/blob/dev/Examples/Example15.ps1) example and the process diagram used by [AsBuiltReport.System.Resources](https://github.com/AsBuiltReport/AsBuiltReport.System.Resources/blob/dev/AsBuiltReport.System.Resources/Src/Private/Get-AbrProcessDiagram.ps1).

## What is AsBuiltReport.Diagram?

`AsBuiltReport.Diagram` is a PowerShell module that combines the [PSGraph](https://psgraph.readthedocs.io/en/latest/) DSL with Graphviz and AsBuiltReport helpers. It provides cmdlets for creating nodes, edges, groups, tables, icons, shapes, and spacers.

The diagram workflow has two distinct parts:

1. Build a Graphviz graph object with PSGraph and AsBuiltReport.Diagram cmdlets.
2. Render the graph to one or more formats and either save it or embed it in a report.

## Installation

Install the module from the PowerShell Gallery:

```powershell
Install-Module -Name AsBuiltReport.Diagram -Scope CurrentUser
```

If a report module requires diagrams, declare the dependency in its module manifest:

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

The exact version should match the features and minimum requirements of your report module.

## Creating a standalone diagram

The first step is to define the output folder, icon directory, and image dictionary. Graphviz needs the icon path when custom images are used.

```powershell
$OutputFolderPath = Resolve-Path -Path '~\Desktop\'
$IconPath = Join-Path -Path $PSScriptRoot -ChildPath 'Icons'

$Images = @{
    'Server' = 'Server.png'
    'Router' = 'Router.png'
    'Cloud'  = 'Cloud.png'
}
```

The keys in `$Images` are logical names used by the diagram cmdlets. The values are image files stored in the icon directory. For best results, keep icons close to 100–150 pixels.

### Add nodes and edges

`Add-NodeIcon` creates a node with an icon and optional properties. `Add-NodeEdge` connects two nodes and can control labels, colors, thickness, direction, and line style.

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

### Group related objects with SubGraph

`SubGraph` creates a Graphviz cluster that groups related nodes. It is useful for application tiers, clusters, sites, or logical infrastructure boundaries.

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

The value returned by the script block is the graph object that can be passed to the rendering cmdlet.

### Control layout

Graphviz chooses the final layout, but you can guide it with `Rank`, edge attributes, and spacer nodes. The `Example15.ps1` example uses `Rank` to align nodes horizontally and `Add-NodeSpacer` to correct an uneven layout.

```powershell
Add-NodeSpacer -Name 'SpaceLeft' -ShapeWidth 2 -ShapeHeight 1 -ShapeOrientation 0
Add-NodeSpacer -Name 'SpaceRight' -ShapeWidth 2 -ShapeHeight 1 -ShapeOrientation 0

Rank -Nodes 'SpaceLeft', 'Web-Server-Farm', 'SpaceRight'
```

Spacers are especially useful when a farm, cluster, or table needs to remain centered over several downstream nodes.

## Add tables and custom shapes

Diagrams do not have to contain only icon nodes. `Add-HtmlTable` can add structured information, while `Add-NodeShape` can represent components such as firewalls, load balancers, or logical boundaries.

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

`Add-HtmlSignatureTable` can also add author or company information as a footer. The full Example15 script demonstrates how to combine a signature table, custom icons, a web-server farm, a router, a firewall, and a cloud node.

## Render the diagram

When the graph is ready, use `New-AbrDiagram` to generate the requested output formats:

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

The `-Format` parameter can generate formats such as PNG, SVG, and PDF, depending on the available Graphviz configuration. Use `-DraftMode:$true` while developing a layout to make invisible helper elements visible.

## Integrating a diagram into a report module

Inside an AsBuiltReport module, a diagram is normally built in a private function and returned as a graph object. The report function then passes that object to an export helper.

The `Get-AbrProcessDiagram` implementation in AsBuiltReport.System.Resources follows this pattern:

1. Read report options and theme settings.
2. Select the data to display.
3. Create a `SubGraph` containing the system and process nodes.
4. Add node icons and additional CPU and memory properties.
5. Connect the nodes with edges.
6. Return the graph object to the caller.

The core process diagram is conceptually:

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

The production implementation also changes edge, font, background, and debug styles according to `DiagramTheme` and `EnableDiagramDebug`. This is a useful pattern: keep the diagram logic independent from the data collection and let report options control presentation.

The resulting process hierarchy can look like this:

![Process hierarchy diagram](/img/2026/asbuiltreport-diagram/process-hierarchy.png#center)

After the graph is returned, the report can render it with an export function such as:

```powershell
$Diagram = Get-AbrProcessDiagram

Export-AbrSystemDiagram `
    -DiagramObject $Diagram `
    -MainDiagramLabel 'Process Hierarchy Diagram' `
    -FileName 'ProcessDiagram'
```

The exact export helper and parameters depend on the report module. The important boundary is that the private diagram function builds the graph, while the report layer controls where and how the diagram is rendered.

## Practical recommendations

Use stable node names, keep labels short, and collect only the data that helps explain the relationship. Use `DraftMode` or `EnableDiagramDebug` while troubleshooting layouts, then hide helper edges and spacer nodes in the final output.

Keep the icon dictionary close to the module assets and validate that every `IconType` has a matching image. If a diagram becomes too dense, split it into focused diagrams instead of trying to show the entire environment in one image.

For more examples, review the [AsBuiltReport.Diagram examples](https://github.com/AsBuiltReport/AsBuiltReport.Diagram/tree/dev/Examples) and the [AsBuiltReport.System.Resources process diagram](https://github.com/AsBuiltReport/AsBuiltReport.System.Resources/blob/dev/AsBuiltReport.System.Resources/Src/Private/Get-AbrProcessDiagram.ps1).

¡Until next time!

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/F1F8DEV80)
