### NetChart

A server side SVG chart library.

This project started as I had a requirements to generate charts in the background, which could be embedded into a PDF document. The only solutions I found relied on either a JS rendering engine or a reporting engine like Crystal or Reporting services. I wanted a solution to generate charts, which was HTML compatible without using any front-end technologies or fancy libraries.

This project uses only System.Drawing to generate a SVG output, which could be embedded into html, styled with CSS and then embedded into a PDF.

## Chart structure

A chart is made up of the following components

![chart struct](https://raw.githubusercontent.com/Codendaal1120/NetCharts/master/Documentation/images/chart_structure.png)

* Chart area - this is the main area of the chart
* X Axis
* Y Axis
* Legend
* Title

## How to?
You can generate a chart with default options using the following code :

```csharp
var series = new[]
{
    new ChartSeries("Series1", new[] {10.0, 0, 20, 25, 5, 60, 30 })
};

var labels = new[] { "One", "Two", "Three", "Four", "Five", "Six", "Seven" };

var chart = new LineChart(series , labels )
{
    Height = 500,
    Width = 800,
};

var xml = chart.ToSvg();
```

## Tutorials

* [Chart customization guide](https://github.com/Codendaal1120/NetCharts/wiki/Chart-customization-guide)
