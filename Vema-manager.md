The vema manager provides the tools to effectively manage the solution.

## debug mode

In this mode you will be able to know the errors that occur in your development.

```python
python -m vema -dev
```

## Server mode

Launch the server to test the development without debugging.

```python
python -m vema -start
```

## Build the static pages

When building the pages, the router is generated if it does not exist. Also build in the build directory the static output of your web pages.

This option needs a valid domain as argument.

```python
python -m vema -build https://prueba.es
```

## Create routes

Important! This option overwrites existing routers.

```python
python -m vema -createRouters
```

## Create a new page

You can build a new page with any name you want, remember to put an html or md extension!

The page name will be converted to be your uri.

```python
python -m vema -createPage test.html
python -m vema -createPage test.md
```

## Create a new post

You can build a new post with any name you want, remember to put an html or md extension!

The page name will be converted to be your uri.

If there are no pages in the blog folder, the `/blog` page will not be generated.

```python
python -m vema -createPosttest.html
python -m vema -createPosttesttest.md
```