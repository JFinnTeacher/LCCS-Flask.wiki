# How Flask Works

This page explains the four ideas you need to build a Flask site: **routes**, **templates**, **passing data** and **forms**.

## Routes: which Python function runs for which page

A route connects a web address to a Python function.

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return render_template('index.html')

@app.route('/about')
def about():
    return render_template('about.html')
```

- Visiting `http://127.0.0.1:5000/` runs `home()`.
- Visiting `http://127.0.0.1:5000/about` runs `about()`.

## Templates: the HTML pages

`render_template('index.html')` finds `index.html` in the `templates/` folder and sends it to the browser.

To link to a CSS file or image in `static/`, use `url_for`:

```html
<link rel="stylesheet" href="{{ url_for('static', filename='styles.css') }}">
<img src="{{ url_for('static', filename='logo.png') }}">
```

## Passing data from Python to a page

Python reads the data, then passes it to the template:

```python
import csv

@app.route('/')
def home():
    players = []
    with open('data.csv', 'r') as file:
        reader = csv.DictReader(file)
        for row in reader:
            players.append(row)
    return render_template('index.html', players=players)
```

In the HTML, `{{ }}` shows a value and `{% %}` runs a loop or `if`:

```html
<table>
  {% for player in players %}
  <tr>
    <td>{{ player['Player'] }}</td>
    <td>{{ player['Goals'] }}</td>
  </tr>
  {% endfor %}
</table>
```

The name before the `=` in `render_template` (here `players`) is the name you use in the HTML.

## Forms: getting data from the user back to Python

In the HTML, each input needs a `name`:

```html
<form method="POST" action="/survey">
  <input type="text" name="favourite_player">
  <button type="submit">Submit</button>
</form>
```

In Python, the route must accept `POST`, and `request.form` reads the values by `name`:

```python
from flask import request, redirect, url_for

@app.route('/survey', methods=['GET', 'POST'])
def survey():
    if request.method == 'POST':
        fav = request.form['favourite_player']
        with open('survey.csv', 'a', newline='') as file:
            csv.writer(file).writerow([fav])
        return redirect(url_for('survey'))
    return render_template('survey.html')
```

The `name` in the HTML and the key in `request.form['...']` must match **exactly**. If they don't, you get a **400 Bad Request** error.

## See it all together

The [Spurs Info System](https://github.com/JFinnTeacher/LCCS-Flask/tree/main/Assets/Spurs%20Info%20System) example uses all four ideas, plus a matplotlib graph saved into `static/`.

Next: [[Fixing Common Errors]]
