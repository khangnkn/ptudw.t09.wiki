# View Description
* View engine: `handlebars`.
* View file extension: `*.handlebars` (Ex: `index.handlebars`)
## Pages
* Directory: `/views/pages`
* Discribe the structure of any page.
* Just write the code in the body, no need of `<body>` element, no need of `<head>` element.
* Example: `index.handlebars`
* Code:
```html
{{> navbar}}
<h1>{{title}}</h1>
<p>Welcome to {{title}}</p>
<p>This is the web project!</p>
```
## Layouts
* Directory: `/views/layouts`
* Default layout: `main.handlebars`
* Default layout includes `Bootstrap/JQuery`
## Partials:
* Directory: `/views/partials`
* Define partials that will be reused in multiple pages.
* Example: `navbar.handlebars`
* Usage:
   * In the page we want to use partials, put the partials' name in `{{> <partial-name>}}`
   * Ex: `{{> navbar}}`
