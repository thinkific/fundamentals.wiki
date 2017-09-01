## Description

## Available Sections
The following is a list of sections available to the page template:

+ [Page Header](https://github.com/thinkific/fundamentals/wiki/Page-Header)
+ [Footer](https://github.com/thinkific/fundamentals/wiki/Footer)

## Imports
The following is a list of imports found in the template:

+ [meta_tags]()
+ [theme_wide_css]()
+ [page_specific_css]()
+ [theme_wide_footer_scripts]()
+ [site_wide_footer_scripts]()

## Template Markup

```html
{% comment %}
  This document defines the base html.
{% endcomment %}

<!DOCTYPE html>
<html>
  <head>
    {{ required_header_content }}
    {% include 'meta_tags' %}
    {% include 'theme_wide_css' %}
    {% include 'page_specific_css' %}
  </head>
  <body class="{{ page.page_identifier | kebab_filter }}">
    {% section 'page_header' %}
    {{ content_for_layout }}
    {% section 'footer' %}
    {% include 'theme_wide_footer_scripts' %}
    {% include 'site_wide_footer_scripts' %}
    {{ required_footer_content }}
  </body>
</html>
```