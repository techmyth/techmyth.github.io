---
title: 'AsBuiltReport.Chart: Adding charts to PowerShell report modules'
date: '2026-12-20T10:00:00-04:00'
author: 'Jonathan Colon'
draft: false
tags:
    - AsBuiltReport
    - Powershell
    - Automation
    - Reporting
---

Hello from the Caribbean 🥥🌴🌺🌅🌊,

Technical documentation is much easier to understand when important values are presented visually. A table can show the raw data, but a chart can quickly reveal distribution, capacity, trends, or exceptions.

In this article I will show how to use [AsBuiltReport.Chart](https://github.com/AsBuiltReport/AsBuiltReport.Chart) to add charts to an [AsBuiltReport](https://www.asbuiltreport.com/) module. The examples are based on the official [Adding Charts to a Report Module](https://www.asbuiltreport.com/dev-guide/adding-charts-to-a-report-module/) developer guide.

## What is AsBuiltReport.Chart?

`AsBuiltReport.Chart` is an optional PowerShell module that adds chart-generation cmdlets to AsBuiltReport modules. Charts are generated in memory as Base64-encoded images and embedded directly into the PScribo report, so no intermediate image files are required.

The module currently supports eight chart types:

* Pie
* Donut
* Bar
* Stacked bar
* Single stacked bar
* Radar
* Heatmap
* Signal

> Chart images currently require Windows because of the `System.Drawing.Common` platform restriction in modern .NET. Reports generated on Linux or macOS cannot render these images.

## Installation

Install the module from the PowerShell Gallery:

```powershell
Install-Module -Name AsBuiltReport.Chart -Scope CurrentUser
```

If the chart module is a dependency of your report module, declare it in the module manifest:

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

Declaring the dependency allows PowerShell to install and load the required module when the report module is installed.

## The integration pattern

The basic workflow is:

1. Collect the data from the infrastructure.
2. Convert labels to `[string[]]`.
3. Convert numeric values to `[double[]]`.
4. Generate the chart with `-Format base64`.
5. Pass the result to the PScribo `Image` cmdlet.

```powershell
$sampleData = [ordered]@{
    'Success' = 85
    'Warning' = 12
    'Failed'  = 3
}

$chartLabels = [string[]]$sampleData.Keys
$chartValues = [double[]]$sampleData.Values

$chartFileItem = New-PieChart `
    -Title 'Report validation results' `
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
        -Text 'Validation result distribution' `
        -Align Center `
        -Percent 100 `
        -Base64 $chartFileItem
}
```

The `Image` cmdlet must be called inside a PScribo `Section` block, just like other report content.

## Preparing data correctly

Explicitly cast chart input arrays before calling a chart cmdlet. This avoids type-conversion issues when values come from calculated properties, database queries, or PowerShell pipeline output.

```powershell
$chartLabels = [string[]]$data.Label
$chartValues = [double[]]$data.Value
```

For a chart with multiple series, use an array of arrays and keep the order of labels, categories, and values consistent.

## Choosing a chart type

Use a **pie** or **donut** chart to show proportions such as VM power states, patch compliance, or license consumption. A **bar** chart is useful for comparing discrete values, such as backup job results by status.

Use a **stacked bar** chart to show how each total is composed, for example used and free repository capacity. A **single stacked bar** chart is useful when one resource is divided into several workload categories.

Use a **signal** chart for time-series data such as CPU utilization or storage throughput. A **radar** chart can compare several dimensions across sites or systems. A **heatmap** is useful for displaying the intensity or status of values across two dimensions.

## Example: backup job results

The following example groups backup jobs by their latest status and renders the result as a bar chart:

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
    -Title 'Backup job results' `
    -Values ([double[]]$sampleData.Values) `
    -Labels ([string[]]$sampleData.Keys) `
    -LabelXAxis 'Status' `
    -LabelYAxis 'Job count' `
    -Width 600 `
    -Height 400 `
    -Format base64

if ($chartFileItem) {
    Image -Text 'Backup job results' -Align Center -Percent 100 -Base64 $chartFileItem
}
```

The resulting chart can be embedded in the generated report:

![Backup job results chart](/img/2026/asbuiltreport-chart/backup-job-results.png#center)

## Recommendations

Charts should support the report narrative rather than replace the underlying data. Keep the detailed table or list available, use clear labels, and select a chart that answers a specific question. For consistent reports, use the same colors, dimensions, and titles across modules.

Because chart images are generated in memory, this approach also keeps report generation clean and avoids temporary files that would need to be managed or removed.

For the complete list of parameters and chart examples, see the [AsBuiltReport.Chart developer guide](https://www.asbuiltreport.com/dev-guide/adding-charts-to-a-report-module/).

¡Until next time!

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/F1F8DEV80)
