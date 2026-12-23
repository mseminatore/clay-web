# web/template

HTML templates for Clay in the style of Jinja and Django: `{{ }}` output that is HTML-escaped by
default, filters, `if`/`for`/`set`, `include`, and layouts with `extends`/`block`.

```clay norun
import("web/template")
```

## Quick start

Keep templates in a directory and render them by name:

```clay norun
views = TemplateEngine new("views")
html = views render("todos.html", #{title: "Todos", todos: Todo all})
server html(200, html)
```

```html
{# views/layout.html #}
<!DOCTYPE html>
<html><head><title>{% block title %}My App{% endblock %}</title></head>
<body>{% block content %}{% endblock %}</body></html>
```

```html
{# views/todos.html #}
{% extends "layout.html" %}
{% block title %}{{ title }} - {{ block.super }}{% endblock %}
{% block content %}
<ul>
  {% for todo in todos %}
    <li{% if todo.done %} class="done"{% endif %}>{{ todo.title }}</li>
  {% empty %}
    <li>Nothing to do.</li>
  {% endfor %}
</ul>
{% endblock %}
```

Templates can also be kept in memory, which is handy for small apps and tests:

```clay
import("web/template")

engine = TemplateEngine new
engine add("hello", "Hello, {{ name|capitalize }}!")
engine render("hello", #{name: "world"}) println                 // Hello, World!
engine renderString("{{ 1 + 2 }} {{ s }}", #{s: "<b>"}) println   // 3 &lt;b&gt;
```

## The engine

| Method | Description |
|--------|-------------|
| `TemplateEngine new(dir)` | An engine that reads templates from `dir`; `new` with no argument has only in-memory templates |
| `render(name, data)` | Renders the named template; `data` is a Dict (or nil) |
| `renderString(source, data)` | Compiles and renders source text |
| `compile(source, name)` | A compiled template, to `render(data)` many times |
| `load(name)` | The compiled template with this name (cached) |
| `add(name, source)` | Keeps a template in memory under `name`; `include` and `extends` find it too |
| `addFilter(name, block)` | Adds a filter: the block gets the value, then the filter's arguments (up to 4) |
| `addGlobal(name, value)` | A value every template sees (the render data hides it) |
| `safe(s)` | Marks `s` as HTML that is not escaped again |
| `escape(s)` | `s` with `& < > " '` escaped |

Settings (slots, set them after `new`):

| Slot | Default | Meaning |
|------|---------|---------|
| `autoescape` | `true` | Escape `{{ }}` output unless it is safe |
| `strict` | `false` | An undefined variable is an error rather than nil |
| `trimBlocks` | `false` | A `{% %}` or `{# #}` tag alone on its line leaves no blank line |
| `autoReload` | `false` | Reread a template file when it changes (for development); otherwise compiled templates are cached |

Template names are paths under the engine's directory; a name that is absolute or contains a `..`
segment is never read.

## Syntax

| Syntax | Meaning |
|--------|---------|
| `{{ expr }}` | Output, escaped |
| `{% tag %}` | A statement |
| `{# text #}` | A comment |
| `{%-`, `-%}`, `{{-`, `-}}` | Trim the whitespace before / after the tag |

### Expressions

- Variables and attributes: `user.name`, `items.0`, `row["title"]`. An attribute is a Dict's entry,
  an Array's or String's element, an object's slot, or what the object's `get(key)` gives (so ORM
  records work: `todo.title`). Slots whose names start with `_` are not readable. A missing name or
  attribute is nil, which prints as nothing.
- Literals: `"text"`, `'text'`, `42`, `1.5`, `true`, `false`, `nil` (or `none`), `[1, 2]`.
- Operators, loosest first: `or`, `and`, `not`, comparisons (`==`, `!=`, `<`, `>`, `<=`, `>=`, `in`,
  `not in`), `~` (joins as text), `+` `-`, `*` `/` `%`, unary `-`, then filters (`|`), which bind
  tightest: `-x|abs` is `-(x|abs)`.
- `and`/`or` give one of their operands, so `name or "anonymous"` works.
- Truth: `nil`, `false`, `0`, `""`, `[]` and an empty Dict are false.

### Tags

```html
{% if user.admin %}...{% elif user %}...{% else %}...{% endif %}

{% for item in items %}...{% empty %}shown when items is empty{% endfor %}
{% for key, value in dict %}...{% endfor %}
{% for a, b in pairs %}...{% endfor %}

{% set total = price * qty %}

{% include "parts/nav.html" %}

{% extends "layout.html" %}
{% block content %}...{{ block.super }}...{% endblock %}

{% raw %}{{ shown as is }}{% endraw %}
```

Inside a `for` loop, `loop` has `index` (from 1), `index0`, `revindex`, `revindex0`, `first`,
`last`, `length` and `parent` (the enclosing loop's `loop`). A `set` inside a loop lasts until the
end of that run of the loop. An included template sees the variables where it is included.

`extends` makes a template a child of another: the child's blocks replace the parent's blocks of
the same name, and anything outside them is ignored. Chains of any length work, and
`{{ block.super }}` is the overridden block's content.

## Filters

| Filter | Result |
|--------|--------|
| `escape`, `e` | Escaped HTML (safe) |
| `safe` | Marks the value as HTML that needs no escaping |
| `upper`, `lower`, `capitalize`, `title`, `trim` | Changed text |
| `replace(old, new)` | Text with every `old` replaced |
| `truncate(n, end="...")` | At most `n` bytes (whole UTF-8 characters), then `end` |
| `length`, `count` | Size of a string, Array or Dict |
| `default(value, falsy=false)` | `value` when nil (or, with `true`, when false in a test) |
| `join(sep="")` | Elements joined as text |
| `first`, `last`, `reverse`, `sort`, `sort(attr)` | Of an Array (or string) |
| `sum`, `min`, `max` | Of an Array of numbers |
| `int`, `float`, `string`, `abs`, `round(places=0)` | Conversions |
| `urlencode` | Percent-encoded text for URLs |
| `nl2br` | Escaped text with `<br>` at line breaks (safe) |
| `pluralize(suffix="s")` | `""` for 1, else `suffix`; `pluralize("y,ies")` gives the singular and plural endings |

String filters keep safe text safe: `{{ html|safe|upper }}` is not escaped.

```clay
import("web/template")

engine = TemplateEngine new
engine addFilter("money", { |cents| "$" + (cents / 100.0) toFixed(2) })
engine renderString("{{ price|money }}", #{price: 1999}) println   // $19.99
```

## Errors

Every error in a template, while compiling or rendering it, raises a `RuntimeError` whose message
names the template and line: `TemplateError: todos.html:12: unknown filter 'uper'`. Unknown tags
and filters, unclosed tags and unmatched end tags are found when the template is compiled.
