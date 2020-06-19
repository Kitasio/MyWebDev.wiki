# Quickstart with flask
```
from flask import Flask
app = Flask(__name__)

@app.route('/')
@app.route('/home')
def hello_world():
    return 'Hello, World!'

if __name__ == '__main__':
    app.run(debug=True)
```
Every decorator is a link, can use multiple

---
# Templates 
Create `templates` folder where you will store all your html files.

Import `render_templates`

Create `layout.html`, here repeated code will be stored

### layout.html
```
<!DOCTYPE html>
<html>
<head>
    {% if title %}
        <title>Flask Blog - {{ title }}</title>
    {% else %}
        <title>Flask Blog</title>
    {% endif %}
</head>
<body>
    {% block content %}{% endblock %}
</body>
</html>
```

