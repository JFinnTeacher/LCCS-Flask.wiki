# Graphing with Plotly

This page shows you how to take data the user types into a form and draw it as an interactive graph with **Plotly**. Plotly is a JavaScript library, so it all runs in the browser and **doesn't need Flask**.

The full example is in the [Graphing with JS and Plotly](https://github.com/JFinnTeacher/LCCS-Flask/tree/main/Graphing%20with%20JS%20and%20Plotly) folder. Download `tracker.html` and `script.js`, keep them in the same folder, and open `tracker.html` in a browser.

## Key vocabulary

| Word | Meaning |
| --- | --- |
| **Form** | An HTML element that collects input from the user |
| **Event listener** | JavaScript code that waits for something to happen, like a click or a submit |
| **List (array)** | An ordered collection of values stored in one variable |
| **DOM** | The page structure that JavaScript can read and change |
| **Library** | Pre-written code (like Plotly) that we include rather than write ourselves |
| **Trace** | Plotly's word for one data series on a graph |
| **Layout** | Plotly's settings for the title, axes and appearance |

## Who does what

| Technology | Job in this project |
| --- | --- |
| HTML | Builds the form and an empty box (a `div`) where the graph will appear |
| JavaScript | Reads the input, stores it in lists, and tells Plotly to draw the graph |
| Plotly | Draws the interactive graph |

## Adding Plotly to a page

Include Plotly with a `<script>` tag in the `<head>`. This downloads the library from the internet each time the page loads, so you need an internet connection.

```html
<script src="https://cdn.plot.ly/plotly-2.35.2.min.js"></script>
```

## How Plotly draws a graph

Plotly needs three things:

1. **A target:** the `id` of the `div` where the graph should go.
2. **Data:** a list of traces. Each trace says what to plot: the x values, the y values and the chart type.
3. **A layout:** the title and axis labels.

```javascript
Plotly.newPlot("graph", [trace], layout);
```

## Example: Screen Time Tracker

The page asks the user for:

- the **day** (text)
- the **hours** of screen time (number)
- whether it was a **school day** (checkbox)

Each time they press **Add data**, the graph updates. School days are shown in blue and other days in orange.

### Step 1: The HTML

Save this as `tracker.html`.

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>Screen Time Tracker</title>
    <script src="https://cdn.plot.ly/plotly-2.35.2.min.js"></script>
</head>

<body>
    <h1>Screen Time Tracker</h1>

    <form id="dataForm">
        <label for="dayInput">Day:</label>
        <input type="text" id="dayInput" required>

        <label for="hoursInput">Hours of screen time:</label>
        <input type="number" id="hoursInput" min="0" max="24" step="0.5" required>

        <label>
            <input type="checkbox" id="schoolDay"> School day
        </label>

        <button type="submit">Add data</button>
    </form>

    <div id="graph"></div>

    <!-- Link to our own JavaScript file (must be in the same folder) -->
    <script src="script.js"></script>
</body>

</html>
```

- `required` stops the form being submitted with an empty box.
- `type="number"` with `min`, `max` and `step` is a simple form of **validation**.
- The `id` attributes are how JavaScript finds each element.
- The empty `<div id="graph">` is where Plotly will draw.
- `<script src="script.js">` links the JavaScript file. It sits at the **end of the `<body>`** so the form and the `div` already exist when the JavaScript runs. The name must match the file exactly, and both files must be in the same folder.

### Step 2: Store the input in lists

Create a new, empty file called `script.js` in the same folder as `tracker.html`. A `.js` file holds plain JavaScript, so it needs no `<script>` tags.

```javascript
// Lists to store the data
let days = [];
let hours = [];
let schoolDays = [];

// Run this code when the form is submitted
document.getElementById("dataForm").addEventListener("submit", function (event) {
    event.preventDefault();   // stop the page from reloading

    // Read the values from the form
    let day = document.getElementById("dayInput").value;
    let hrs = Number(document.getElementById("hoursInput").value);
    let isSchoolDay = document.getElementById("schoolDay").checked;

    // Store them in the lists
    days.push(day);
    hours.push(hrs);
    schoolDays.push(isSchoolDay);

    drawGraph();     // update the graph
    this.reset();    // clear the form for the next entry
});
```

- `event.preventDefault()`: submitting a form normally reloads the page, which would wipe the lists.
- `.value` always gives **text**. `Number(...)` converts it so it can be plotted as a number.
- A checkbox uses `.checked`, which gives `true` or `false`, not `.value`.
- `push()` adds an item to the end of a list.
- The three lists are **parallel**: item 0 in each list belongs to the first entry, item 1 to the second, and so on.

### Step 3: Draw the graph

Add this function to the bottom of `script.js`, below the code from Step 2.

```javascript
function drawGraph() {
    // Choose a colour for each bar using a loop and a condition
    let colours = [];
    for (let i = 0; i < schoolDays.length; i++) {
        if (schoolDays[i] === true) {
            colours.push("royalblue");
        } else {
            colours.push("orange");
        }
    }

    // The data: one trace
    let trace = {
        x: days,
        y: hours,
        type: "bar",
        marker: { color: colours }
    };

    // The layout: title and axis labels
    let layout = {
        title: "Daily Screen Time (blue = school day, orange = not)",
        xaxis: { title: "Day" },
        yaxis: { title: "Hours" }
    };

    // Draw it in the div with id="graph"
    Plotly.newPlot("graph", [trace], layout);
}
```

- The `x` and `y` properties are our lists. This is where the lists "become" the graph.
- The `colours` list is built in parallel with the other lists, so bar 0 uses colour 0.
- Calling `Plotly.newPlot` again redraws the whole graph from the current lists.
- Hovering over a bar shows its value. Plotly gives you this interactivity for free.

## Changing the type of graph

To draw a different graph, change the `type` in the trace. For example, a line graph with dots:

```javascript
let trace = {
    x: days,
    y: hours,
    type: "scatter",
    mode: "lines+markers"
};
```

A pie chart uses `labels` and `values` instead of `x` and `y`:

```javascript
let trace = {
    labels: days,
    values: hours,
    type: "pie"
};
```

To show more than one series on the same graph, make two traces and pass both in the list: `Plotly.newPlot("graph", [trace1, trace2], layout);`

## Common problems

| What you see | Likely cause | How to fix it |
| --- | --- | --- |
| No graph, and the Console says `Plotly is not defined` | The Plotly `<script>` tag is missing, misspelled, or there's no internet | Check the tag is in the `<head>` and the address is correct |
| No graph, and the Console says `Cannot read properties of null` | `script.js` runs before the form or `div` exists, or an `id` doesn't match | Put `<script src="script.js">` at the end of the `<body>` and check every `id` |
| The page flashes and the data disappears | The page reloaded when the form was submitted | Make sure `event.preventDefault();` is the first line of the event listener |
| The bars are in the wrong order or heights look odd | The hours were stored as text | Wrap the value in `Number(...)` |
| Nothing happens at all | `script.js` isn't linked | Check the file name, and that both files are in the same folder |

Press **F12** and open the **Console** tab to see JavaScript errors.

**Tip:** this page uses Plotly **2.35.2**. In Plotly 3 and later, a title must be written as `title: { text: "Hours" }` instead of `title: "Hours"`. If you change the version in the `<script>` tag and your titles disappear, this is why.

## Types of graph Plotly can draw

Plotly can draw many types of graph. You choose one by setting `type` in the trace. The ones most useful for ALT1 are in the first table.

### Basic charts

| Graph | `type` | Good for |
| --- | --- | --- |
| Bar chart | `"bar"` | Comparing amounts across categories. Add `orientation: "h"` for horizontal bars |
| Line graph | `"scatter"` with `mode: "lines"` | Showing change over time |
| Scatter plot | `"scatter"` with `mode: "markers"` | Looking for a relationship between two numbers |
| Bubble chart | `"scatter"` with `marker: { size: [...] }` | A scatter plot where the dot size shows a third value |
| Filled area chart | `"scatter"` with `fill: "tozeroy"` | Showing totals building up over time |
| Pie / donut chart | `"pie"` (add `hole: 0.4` for a donut) | Showing parts of a whole |
| Table | `"table"` | Showing the data itself in rows and columns |
| Sunburst | `"sunburst"` | Data with levels, shown as rings |
| Treemap | `"treemap"` | Data with levels, shown as nested rectangles |
| Icicle | `"icicle"` | Data with levels, shown as stacked bars |
| Sankey diagram | `"sankey"` | Showing flows from one group to another |

### Statistical charts

| Graph | `type` | Good for |
| --- | --- | --- |
| Histogram | `"histogram"` | Showing how often values fall into ranges |
| Box plot | `"box"` | Showing the median, quartiles and outliers |
| Violin plot | `"violin"` | Showing the shape of the data's spread |
| 2D histogram / density | `"histogram2d"`, `"histogram2dcontour"` | Showing where pairs of values are most common |
| Scatter plot matrix | `"splom"` | Comparing many numeric columns at once |
| Parallel categories | `"parcats"` | Showing how categories connect across several columns |
| Error bars | any trace with `error_y` | Showing uncertainty on each value |

### Scientific charts

| Graph | `type` |
| --- | --- |
| Heatmap | `"heatmap"` |
| Contour plot | `"contour"` |
| Polar / radar chart | `"scatterpolar"`, `"barpolar"` (wind rose) |
| Ternary plot | `"scatterternary"` |
| Parallel coordinates | `"parcoords"` |
| Carpet plot | `"carpet"` |
| Log axes | any trace, with `type: "log"` on an axis in the layout |

### Financial charts

| Graph | `type` |
| --- | --- |
| Waterfall | `"waterfall"` |
| Funnel | `"funnel"`, `"funnelarea"` |
| Candlestick | `"candlestick"` |
| OHLC | `"ohlc"` |
| Indicator / gauge | `"indicator"` |

### Maps

| Graph | `type` |
| --- | --- |
| Points or lines on a world map | `"scattergeo"` |
| Coloured regions (choropleth) | `"choropleth"` |
| Street-level tile maps | `"scattermap"`, `"choroplethmap"`, `"densitymap"` |

### 3D charts

| Graph | `type` |
| --- | --- |
| 3D scatter and line | `"scatter3d"` |
| 3D surface | `"surface"` |
| 3D mesh | `"mesh3d"` |
| Cone and streamtube | `"cone"`, `"streamtube"` |
| Isosurface and volume | `"isosurface"`, `"volume"` |

For examples of every type, see the [Plotly JavaScript documentation](https://plotly.com/javascript/).

Next: [[HTML and JavaScript Examples]]
