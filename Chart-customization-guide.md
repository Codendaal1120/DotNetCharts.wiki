_See [Home](https://github.com/Codendaal1120/NetCharts/wiki) for information on the chart layout structure_
## Line chart properties

#### Height & Width
The size (height & width) determines the bounds of the chart, displaying or hiding components will scale within these bounds. So the height & width determines the complete size of the chart.

#### Padding
Set the **left**, **right**, **top**, and **bottom** padding

#### LineType
Specify the line type [ Smooth, Curved ]

## Legend properties

#### Legend.LegendIcon
Specify the icon type [ Circle ]

#### Legend.LabelStyle
Specify the style for the legend label. Can specify the fill, size and stroke width. Setting size to 0 will hide the element.

#### Legend.Padding
Add padding to legend area.

## Axis properties
_Axis properties are nearly identical for X & Y axis._

#### Axis.LabelStyle
Specify the style for the label. Setting size to 0 will hide this element.

#### Axis.BaseLineStyle
Specify the style for the x axis baseline. Setting fill to "none" will hide this element.

#### Axis.StartOnMajor (XAxis Only)
Specify weather the chart should start on a major tick, or on a minor tick.

#### Axis.MajorTickStyle
Specify the style for the major tick style. Setting length to 0 will hide this element.

#### Axis.MinorTickStyle
Specify the style for the major tick style. Setting length to 0 will hide this element.

## Title properties
#### Title.Text
Set the title of the chart. 

#### Title.LabelStyle
Specify the style for the label. Setting size to 0 will hide this element. Setting the text to null or empty will hide this element.

#### Title.Padding
Add padding to the title area.

## Chart area properties
_This is the main area of the chart._

#### ChartArea.DrawDefaultDataMarkers
When using the default series style pools, the default data points markers should be drawn. This property is set via the chart constructor.

#### ChartArea.DrawDefaultDataPointLabels
When using the default series style pools, the default data points labels should be drawn. This property is set via the chart constructor.

#### ChartArea.ChartAreaStyle
Specify the style for the chart area, not the series. This includes the block section.

#### ChartArea.XGridLineStyle.MajorLineStyle
Specify the style for the major horizontal grid line. Setting the strokeWidth to 0 will hide this element.

#### ChartArea.XGridLineStyle.MinorLineStyle
Specify the style for the minor horizontal grid line. Setting the strokeWidth to 0 will hide this element.

#### ChartArea.YGridLineStyle.MajorLineStyle
Specify the style for the major vertical grid line. Setting the strokeWidth to 0 will hide this element.

#### ChartArea.YGridLineStyle.MinorLineStyle
Specify the style for the minor vertical grid line. Setting the strokeWidth to 0 will hide this element.

#### ChartArea.SeriesStyles
By default series will be assigned a style from a pool of predefined styles. This property can be used to override the default pool and provide a custom pool. Note that if a style is specified on a series explicitly, it will take preference over the SeriesStyles pool.

```csharp
var chart = new LineChart(testData.series, testData.labels)
{
  Height = 500,
  Width = 800,
  ChartArea = { SeriesStyles = new[]
  {
      new LineSeriesStyle()
      {
          LabelStyle =
          {
              Fill = "black", 
              Size = 3
          },
          DataPointLabelPosition = Position.Bottom,
          ElementStyle =
          {
              Fill = "black", 
              StrokeColor = "green"
          },
          MarkerStyle = new MarkerStyle()
          {
              StrokeColor = "black",
              Radius = 3
          }
      }, 
  } }
};        
```