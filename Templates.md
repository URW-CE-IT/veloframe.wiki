# WebFramework Templating Engine

The WebFramework templating engine provides two main ways to organize and reuse HTML: Templates and Components.

## Templates

Templates are HTML files that can contain special syntax for including variables or embedding other templates. They're useful for creating static structures that can later be filled with dynamic content.

Typically, each web page has one main template. This main template can include sub-templates (such as headers or footers) to reuse common sections across multiple pages.

### Including Sub-Templates

To include a sub-template in your main template, use:
```html
{![subtemplate_name]}
```

In your code, you import the actual sub-template like this:

```php
$template->includeTemplate("subtemplate_name", new WebFramework\Template("subtemplate_name"));
```

This will insert the content of `subtemplate_name.htm` into your template at the `{![subtemplate_name]}` placeholder.

**Important Note:**
Currently, included sub-templates are rendered into HTML immediately upon inclusion. This means:
- If a variable is set in Template A before including it in Template B, you cannot change that variable afterward in Template B.
- Variables not set in Template A can still be defined later in Template B, until Template B itself is rendered.

**Example:**
```php
use WebFramework as WF;

$index_tpl = new WF\Template("index");

$head = new WF\Template("head");
$head->setVariable("page", "Home"); // sets variable "page" in head.htm

$index_tpl->includeTemplate("head", $head); // head.htm is now rendered into "head"

$index_tpl->setVariable("page", "Home"); // This will not work since "page" is already rendered
```

**Recommended Strategy:**
Include all required sub-templates first, then set the variables in your main (root) template.

## Components

Components are reusable HTML blocks designed to simplify repeated code structures. They contain variables with special placeholders for easy substitution.

### Component Example

File: `templates/components/container.htm`

```html
<div class="row">
    <div class="col-sm-0 col-lg-1">{[left_sidebar]}</div>
    <div class="col">
        {[content]}
    </div>
    <div class="col-sm-0 col-lg-1">{[right_sidebar]}</div>
</div>
```

### Using Components

Components can be used in two ways:

- **In your code:** Create and render components, then insert their output into templates.
- **Inline in templates:** Define and set components directly within the template file (requires `ALLOW_INLINE_COMPONENTS` to be set to `TRUE`).

Example of an inline component usage:

```html
<_container left_sidebar="Left Sidebar Content" right_sidebar>
    <h1>Hello, World!</h1>
</_container>
```

- `left_sidebar` is set to "Left Sidebar Content"
- `right_sidebar` is initialized as a boolean without a value (empty but present)
- `content` automatically includes the inner HTML (`<h1>Hello, World!</h1>`)

