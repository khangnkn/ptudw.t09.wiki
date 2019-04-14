# View
* View engine: `handlebars`.
* View file extension: `*.handlebars` (Ex: `index.handlebars`)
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
