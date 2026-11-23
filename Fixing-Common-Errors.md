# Fixing Common Errors

**First rule:** when something goes wrong, look at the **terminal** where Flask is running. The browser often only says "500 Internal Server Error", but the terminal shows the real error and the line number. Read the **last line** of the error first.

## 500 Internal Server Error

This means your Python code crashed while building the page. Check the terminal for the real error. It's often one of the errors below.

## FileNotFoundError: No such file or directory: 'data.csv'

Python looks for a file like `'data.csv'` in the folder you **ran the program from**, not the folder your `.py` file is in. So the program works when run from one folder and crashes from another.

**Fix:** build the path from the folder your program is saved in:

```python
import os

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
data_file = os.path.join(BASE_DIR, 'data.csv')
```

Then use `data_file` everywhere instead of `'data.csv'`.

## TemplateNotFound: index.html

Flask can't find your HTML page. Check:

- the file is inside a folder called exactly `templates` (lowercase, with an "s")
- `templates/` is in the same folder as your Python file
- the name in `render_template('...')` matches the file name exactly

## My CSS or images don't show up

- CSS and images must be in a folder called `static/`, not `templates/`.
- Link them with `url_for`:
  ```html
  <link rel="stylesheet" href="{{ url_for('static', filename='styles.css') }}">
  ```
- Your browser may be showing an old copy. Press **Ctrl + F5** to reload properly.

## 400 Bad Request when submitting a form

A name in `request.form['...']` doesn't match any `name="..."` in your HTML form. Check the spelling and capitals on both sides.

## 405 Method Not Allowed

Your form sends `POST`, but the route doesn't accept it. Add `methods`:

```python
@app.route('/survey', methods=['GET', 'POST'])
```

## Graphs crash or freeze the site (matplotlib)

matplotlib tries to open a window, which a web server can't do. Add these lines **before** `import matplotlib.pyplot as plt`:

```python
import matplotlib
matplotlib.use('Agg')
```

## ValueError: invalid literal for int()

A value from your CSV isn't a whole number. It might be blank, contain text, or have a decimal point. Check the CSV for empty cells or typos. Use `float()` instead of `int()` for decimals.

## KeyError: 'Goals'

The column name in your code doesn't match the heading in your CSV. Check spelling, capitals and extra spaces in the CSV's first row.

## Address already in use / port is already in use

The site is already running in another terminal. Stop it with **Ctrl + C**, or change the port:

```python
app.run(port=5001)
```

## ModuleNotFoundError: No module named 'flask'

Flask isn't installed for the Python you're using. Run:

```
python -m pip install flask
```
