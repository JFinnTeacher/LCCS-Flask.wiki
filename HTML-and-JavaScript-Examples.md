# HTML and JavaScript Examples

JavaScript runs **in the browser** and makes a page react to the user without reloading it. These examples don't need Flask. Download them and open the `.html` file in a browser.

All examples are in [Assets/HTML_JS Example Files](https://github.com/JFinnTeacher/LCCS-Flask/tree/main/Assets/HTML_JS%20Example%20Files).

| Example | What it shows |
| --- | --- |
| `firstFile.html` + `first.js` | A first HTML page linked to a separate JavaScript file |
| `OutputExample` | Different ways to show output on a page |
| `ButtonExample` | Running JavaScript when a button is clicked |
| `LoopExample` | Using loops to build page content |
| `Calculator` | Reading user input and doing calculations |
| `CtoFConverter` | A Celsius to Fahrenheit converter |
| `GraphExample2` | Drawing a graph on a web page |
| `GraphExample_ Student Heights` | Graphing a set of student data |
| `Graphing_ Screen Tracker Example` | Graphing data the user enters |
| `exampleCafe.html` | A styled example site |
| `interactiveExamples.html` | Several interactive elements on one page |

For a step-by-step guide to the Screen Time Tracker, see [[Graphing with Plotly]].

## Using JavaScript in a Flask project

Put your `.js` file in the `static/` folder and link it from your template:

```html
<script src="{{ url_for('static', filename='script.js') }}"></script>
```

Use **JavaScript** for things that happen instantly on the page, such as buttons, checking input and drawing graphs. Use **Flask** for things that need saving or reading on the server, such as storing survey answers in a CSV file.

## Finding JavaScript errors

If a button does nothing, press **F12** in the browser and open the **Console** tab. JavaScript errors appear there in red, with the line number.
