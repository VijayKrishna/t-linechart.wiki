This is an element used to display a line chart. A maximum of 5 lines are allowed (up for debate?). The tabular dataset used for a line chart needs one column for x values and a minimum of one column for y values. No width needs to be specified for the chart; it just takes the width of the container.

### Data Needed
**1. Line Colors**  
* Used to specify the color of the lines representing the data. Only the color value can be changed, not the opacity or any other visual property.
* Shown as a list in the property panel. The list takes string values, so the user can write 'yellow' or '#ffca05', both will work.
* Default Values: '#07c5f2', '#', '#', '#', '#'.

**2. Data Arrays**
* These are the actual input to the chart for plotting. There is an array per line to plot.
* Shown as a pill button in the property panel, the user can choose from one of four possible data sources - Google Sheet, Excel Sheet, Custom Data, or API. (Details of how an array will be passed from any of these sources to the chart are not discussed here & will be developed later.) 
* Possible range of values & number of records: The data array for a line can contain positive or negative integers or decimals. The maximum absolute value supported is (?) and the maximum number of records supported is (?).
* Default value: Two lines with sample data sets will be present by default. 
* Note: The line chart component will not judge the quality of incoming data & will display it as is. Large differences in data amplitude or other similar conditions might yield charts that are visually not nice. Missing values will simply not be displayed. In cases of corrupt data, the chart will not be displayed & the user will be notified of the error.  

**3. X Axis Label**  
* Used to annotate and display the quantity being measured on the x axis.
* Shown as an input field in the property panel.
* Default Value: x-axis.

**4. Y Axis Label**  
* Used to annotate and display the quantity being measured on the y axis.
* Shown as an input field in the property panel.
* Default Value: y-axis.

**5. Height**  
* Used to define the height of the chart. 
* Shown as an input field in the property panel. 
* Possible Range of Values(in pixels): 300 to 900.
* Default Value(in pixels): 400.

### Properties Exposed

**1. Smoothed Curve**  
* Smooths the curve both in case of the single or multiple lines present.
* Shown as a checkbox in the property panel.
* Default Value: Unchecked.

**2. Horizontal Grid Lines**
* Shows horizontal gridlines in the background.
* Shown as a checkbox in the property panel.
* Default Value: Unchecked.

**3. Vertical Grid Lines**
* Shows vertical gridlines in the background.
* Shown as a checkbox in the property panel.
* Default Value: Unchecked. 
  
**4. X Axis Scale**
* Used to select the scale for visualising data along the x axis. 
* Shown as a Pill Button in the property panel.
* Possible Values: 'Linear', 'Log', 'Date', 'Categorical'.
* Default Value: 'Linear'.

**5. Y Axis Scale**
* Used to select the scale for visualising data along the y axis. 
* Shown as a Pill Button in the property panel.
* Possible Values: 'Linear', 'Log'.
* Default Value: 'Linear'.  

**6. Interactive (cursor, tooltip)**  
* TBD.

### Interactive Properties
(Does this need a separate section?)

###Other Attributes
1. Number of Ticks on either axes.  
2. Label Formats for numbered-labels along X and Y axes using something like [NumberFormatter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NumberFormat) or [Numeral.js](http://numeraljs.com)  
3. Label text wrapping and/or label text truncating for textual labels.  

### Rationale for not doing an Area or Stacked-Area or Stacked Chart

[Stacked Area Chart vs. Line Chart](http://vizwiz.blogspot.com/2012/10/stacked-area-chart-vs-line-chart-great.html)