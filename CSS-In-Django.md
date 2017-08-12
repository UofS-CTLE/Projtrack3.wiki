Django handles CSS, JavaScript, and images as static web content. This means that simply putting a stylesheet in the project directory and linking it as normal **will not work.** The `projtrack/` project directory contains a folder named `static/`. Any files that are required by any pages in the project should be stored in ths directory under `projtrack/`.

## CSS
CSS stands for **C**ascading **S**tyle **S**heets. A CSS document is referred to in a Django project by including
```
{% load static %}
<link rel="stylesheet" href="{% static "projtrack/[name].css" %}">
```
in the `<head></head>` section of your template.
<br>
CSS is simply a series of directives to the web browser in the format
```
tag {
	attribute: value;
}
```
For example, in order to set an `<h1>` tag to contain red text, the CSS would be
```
h1 {
	color: red;
}
```
<br>
A more detailed overview of CSS can be found at [W3Schools](https://www.w3schools.com/css/).