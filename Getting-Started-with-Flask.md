# Getting Started with Flask

Flask is a Python library that lets your Python code run a website. Python handles the data, and Flask sends web pages to the browser.

## 1. Install Flask

Open a terminal (in VS Code: **Terminal → New Terminal**) and run:

```
pip install flask
```

If an example draws graphs, also install matplotlib:

```
pip install matplotlib
```

If `pip` isn't recognised, try `python -m pip install flask`.

## 2. Get the example code

Download the repository from GitHub (**Code → Download ZIP**) or clone it:

```
git clone https://github.com/JFinnTeacher/LCCS-Flask.git
```

## 3. Run an example

From the terminal, run the example's Python file. For example:

```
python "Assets/Spurs Info System/Football Data.py"
```

Put the path in quotes when folder names contain spaces.

You should see something like:

```
 * Running on http://127.0.0.1:8080
```

## 4. Open the site

Open that address in your browser. The site keeps running until you press **Ctrl + C** in the terminal.

## The folder layout Flask expects

```
my_project/
├── app.py            ← your Python / Flask code
├── data.csv          ← your data
├── templates/        ← HTML pages go here
│   └── index.html
└── static/           ← CSS, images and JavaScript files go here
    └── styles.css
```

Flask looks for HTML pages **only** in `templates/`, and for CSS, images and JavaScript **only** in `static/`. If a file is in the wrong folder, Flask can't find it.

## Tip: turn on debug mode while building

Change the last line of your program to:

```python
app.run(debug=True)
```

With debug mode on:

- errors appear in the browser with the exact line that caused them
- the site restarts automatically when you save your Python file

Turn it off before you hand in or share your project.

Next: [[How Flask Works]]
