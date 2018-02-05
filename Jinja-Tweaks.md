# Jinja Tweaks in a ViUR-powered environment

## Dynamic copyright date

Do it this way, using the dateTime() function returning Python's `datetime.datetime`.

```jinja2
<div>Copyright © 2006-{{ dateTime().now().strftime("%Y") }} by Author</div>
```