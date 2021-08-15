# Welcome to the vema wiki!

Vema is a solution for developing static web pages, from Python + Flask, which has the basic tools and already configured to focus on the design of the pages.

## Features

* Render pages made in HTML or MD.
* Build static pages, so you only have to upload them to your hosting.
* Seo optimization.
* Routes generator.
* Optimization of the resources of your pages.

## How to start?

Step 1 - Create a Python virtual environment
```python
python -v venv env
```

Step 2 - Install the dependencies (With the virtual environment enabled)

```python
pip install -r requirements/dev.txt
```

Step 3 - Create the pages or post you want to create

```python
python -m vema -createPage test.md
python -m vema -createPage test.html

python -m vema -createPost test.md
python -m vema -createPost test.html
```

Step 4 - Test your development

```python
python -m vema -start
```

Step 5 - Build your static pages and upload them wherever you like

```python
python -m vema -build https://miweb.es
```

## What is not Vema?

Vema is not a solution for large development, CMS work or custom development. But it strongly helps the creation of simple websites with a custom design, and especially those people who have less knowledge of development.

It is still an early version and may contain problems.