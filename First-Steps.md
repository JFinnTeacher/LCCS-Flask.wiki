# First Steps

This page shows you how to set up a Flask project so it works first time. Follow the sections in order.

## Folder Structure

### 1. Create a project folder

Make one folder for your whole project, for example `Documents/ALT1/my_project`. Give it a short name with **no spaces**.

Every file for your project goes inside this folder.

### 2. Create the folders and files inside it

Your project should look like this:

```
my_project/
├── app.py            ← your Python / Flask code
├── data.csv          ← your data (if you have any)
├── templates/        ← HTML pages go here
│   └── index.html
└── static/           ← CSS, JavaScript and images go here
    ├── styles.css
    └── script.js
```

- `templates` and `static` must be spelled **exactly** like this, in lowercase.
- Both folders sit **next to** `app.py`, not inside another folder.

### 3. Open the folder in VS Code

1. Open VS Code.
2. Click **File → Open Folder...**
3. Select your `my_project` folder and click **Select Folder**.

The **Explorer** panel on the left should now show your project folder's name at the top.

Always open the **folder**, not just a single file. Then the VS Code terminal starts inside your project folder, and Python can find your files.

To create a file or folder, hover over the project name in the Explorer and use the **New File** and **New Folder** buttons.

## Dependencies

Your project needs two Python libraries: **Flask** (to run the website) and **matplotlib** (to draw graphs).

### Check if they're installed

Open a terminal in VS Code (**Terminal → New Terminal**) and run:

```
python -m pip show flask
```

- If you see `Name: Flask` and a `Version:` line, Flask is installed.
- If you see `WARNING: Package(s) not found: flask`, you need to install it.

Do the same for matplotlib:

```
python -m pip show matplotlib
```

### Install anything that's missing

```
python -m pip install flask matplotlib
```

### Quick test

Run this line. If it prints `All good`, you're ready:

```
python -c "import flask, matplotlib; print('All good')"
```

### VS Code still underlines `import flask`?

Your computer may have more than one version of Python, and VS Code may be using a different one from the terminal.

1. Press **Ctrl + Shift + P**.
2. Type **Python: Select Interpreter** and press Enter.
3. Choose the Python version you installed Flask into (usually the newest one, or the one marked **Recommended**).

## Guidance on file names, extensions and locations

Most first-time problems come from a file with the wrong name or in the wrong place. Follow these rules.

### Naming rules

- Use **lowercase** letters, with **no spaces**. Use an underscore instead of a space: `about_page.html`, not `About Page.html`.
- The name in your code must match the file name **exactly**, including capitals and the extension.
- **Never** name your Python file `flask.py`, `matplotlib.py` or `csv.py`. Python will load your file instead of the real library and nothing will work. Use a name like `app.py`.

### Where each file goes

| File type | Extension | Where it goes |
| --- | --- | --- |
| Python / Flask code | `.py` | Main project folder |
| Data | `.csv` | Main project folder |
| Web pages | `.html` | `templates/` |
| Styles | `.css` | `static/` |
| JavaScript | `.js` | `static/` |
| Images | `.png`, `.jpg` | `static/` |

### Check your file extensions

Windows hides file extensions by default, so a file can look like `styles.css` but really be `styles.css.txt`. To show them in File Explorer, click **View → Show → File name extensions**.

The safest way to make new files is in VS Code, which always shows the full name.

## Basic HTML page structure

This section builds a working project with all four files talking to each other. Copy each file into the right place, then run it.

### The Python file: `app.py`

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return render_template('index.html')

if __name__ == '__main__':
    app.run(debug=True)
```

- `Flask(__name__)` creates the website.
- `@app.route('/')` says "when someone visits the home page, run `home()`".
- `render_template('index.html')` finds `index.html` in the `templates/` folder and sends it to the browser.
- `debug=True` shows errors clearly and restarts the site when you save. Turn it off before you hand in.

### The HTML page: `templates/index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Project</title>

    <!-- Link to the CSS file in static/ -->
    <link rel="stylesheet" href="{{ url_for('static', filename='styles.css') }}">
</head>
<body>
    <h1>Hello from Flask!</h1>
    <button id="myButton">Click me</button>

    <!-- Link to the JavaScript file in static/. Keep this at the end of the body. -->
    <script src="{{ url_for('static', filename='script.js') }}"></script>
</body>
</html>
```

- The CSS link goes in the `<head>`.
- The `<script>` tag goes at the **end of the `<body>`**, so the page loads before the JavaScript looks for the button.
- `url_for('static', filename='...')` builds the correct address for a file in `static/`. Use it for every CSS, JavaScript and image file. A plain `href="styles.css"` won't work in Flask.

### The CSS file: `static/styles.css`

```css
body {
    font-family: Arial, sans-serif;
    background-color: #f0f4f8;
}

h1 {
    color: darkblue;
}
```

### The JavaScript file: `static/script.js`

```javascript
document.getElementById('myButton').addEventListener('click', function () {
    alert('JavaScript is working!');
});
```

### Run it

1. In the VS Code terminal, run:
   ```
   python app.py
   ```
2. Open **http://127.0.0.1:5000** in your browser.
3. Check that all three parts work:
   - The page shows **Hello from Flask!** → Python and HTML are connected.
   - The background is light blue-grey and the heading is dark blue → CSS is connected.
   - Clicking the button shows a pop-up → JavaScript is connected.

Press **Ctrl + C** in the terminal to stop the site.

## Common errors and how to fix them

When something goes wrong, check the **terminal** first. It shows the real error and the line number.

| What you see | Likely cause | How to fix it |
| --- | --- | --- |
| `ModuleNotFoundError: No module named 'flask'` | Flask isn't installed for the Python you're using | Run `python -m pip install flask`. If it still fails, select the right interpreter (see [Dependencies](#dependencies)). |
| `'python' is not recognized`, or the Microsoft Store opens | Python isn't installed, or Windows can't find it | Try `py app.py` instead. If that fails, reinstall Python from python.org and tick **Add python.exe to PATH**. |
| `can't open file 'app.py': No such file or directory` | The terminal isn't in your project folder | Open the project **folder** in VS Code (**File → Open Folder...**), then open a new terminal. |
| `ImportError: cannot import name 'Flask'` | Your Python file is called `flask.py` | Rename it to `app.py` and delete any `__pycache__` folder. |
| `TemplateNotFound: index.html` | The HTML file isn't in `templates/`, or the name doesn't match | Move it into `templates/` and check the spelling in `render_template(...)`. |
| Page loads but has no styling | The CSS isn't in `static/`, or the link is wrong | Move it into `static/` and use `url_for('static', filename='styles.css')`. Press **Ctrl + F5** to reload. |
| Button does nothing | The JavaScript isn't linked, or has an error | Check the `<script>` tag is at the end of the `<body>` and uses `url_for`. Press **F12** and look at the **Console** tab for errors. |
| `404 Not Found` | There's no route for that address | Check the address in the browser matches an `@app.route(...)` in your Python file. |
| `Address already in use` | The site is already running in another terminal | Press **Ctrl + C** in the other terminal, or close it. |
| Changes don't show up | The file isn't saved, or the browser is showing an old copy | Save with **Ctrl + S**, make sure `debug=True` is on, then press **Ctrl + F5**. |
| `FileNotFoundError: ... 'data.csv'` | Python is looking in the wrong folder | See [[Fixing Common Errors]]. |

For more errors, see [[Fixing Common Errors]].

Next: [[How Flask Works]]
