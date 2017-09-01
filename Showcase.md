## Description

## Used On
+ [Bundle](https://github.com/thinkific/fundamentals/wiki/Bundle)
+ Course Landing
+ Site Landing

## Template Markup

```html
<section class="showcase {% if section.settings.background_color_preset != 'none' %}{{ section.settings.background_color_preset | append: '-section-color-preset' }}{% endif %}" data-preview-item="showcase">
  <div class="container">

    <div class="section__content">

      {% if section.settings.heading != blank %}
        <h3 class="section__heading">{{ section.settings.heading }}</h3>
        {% if section.settings.subheading != blank %}
          <h4 class="section__subheading">{{ section.settings.subheading }}</h4>
        {% endif %}
      {% endif %}

      <div class="showcase__list">
      {% for block in section.blocks %}
        <div class="showcase__list-item">
          <h5>{{ block.settings.showcase_name }}</h5>
          <img src="{{ block.settings.showcase_image }}" alt="{{ block.settings.showcase_name }}" title="{{ block.settings.showcase_name }}" />
        </div>
      {% endfor %}
    </div>

    </div>

  </div>
</section>

{% style %}
...
{% endstyle %}

{% schema %}
...
{% schema %}
```

## Style
Alignment, Layout & Style modifiers will be encapsulated with {% style %} & {% endstyle %} tags.

```css
section.showcase {

  .section__heading,
  .section__subheading {
    text-align: {{ section.settings.heading_alignment }};
  }
}
```

## Schema
Schema will be encapsulated with {% schema %} & {% endschema %} tags.

```
{
  "label": "Pricing Table",
  "settings": [
    {
      "label": "Headings",
      "settings": [
        {
          "type": "text",
          "id": "heading",
          "label": "Heading",
          "default": "As seen in"
        },
        {
          "type": "text",
          "id": "subheading",
          "label": "Subheading",
          "default": ""
        },
        {
          "type": "radio",
          "id": "heading_alignment",
          "label": "Alignment",
          "description": "Headings will inherit the same alignment",
          "default": "left",
          "options": [
            {
              "value": "left",
              "label": "Left"
            },
            {
              "value": "center",
              "label": "Center"
            },
            {
              "value": "right",
              "label": "Right"
            }
          ]
        }
      ]
    },
    {
      "label": "Background",
      "settings": [
        {
          "type": "select",
          "id": "background_color_preset",
          "label": "Color Preset",
          "description": "Presets can be configured in the Colors configuration menu",
          "default": "primary",
          "options": [
            { "value": "none", "label": "None" },
            { "value": "primary", "label": "Primary" },
            { "value": "secondary", "label": "Secondary" },
            { "value": "tertiary", "label": "Tertiary" }
          ]
        }
      ]
    }
  ],
  "blocks": {
    "label": "Add Showcase item",
    "limit": 9,
    "types": [
      {
        "type": "showcase_item",
        "label": "",
        "settings": [
          {
            "type": "text",
            "id": "showcase_name",
            "label": "Name"
          },
          {
            "type": "text",
            "id": "showcase_image",
            "label": "image"
          }
        ]
      }
    ],
    "defaults": [
      {
        "type": "showcase_item",
        "values": {
          "showcase_name": "Amazon",
          "showcase_image": ""
        }
      },
      {
        "type": "showcase_item",
        "values": {
          "showcase_name": "Airbnb",
          "showcase_image": ""
        }
      },
      {
        "type": "showcase_item",
        "values": {
          "showcase_name": "IBM",
          "showcase_image": ""
        }
      },
      {
        "type": "showcase_item",
        "values": {
          "showcase_name": "HBO",
          "showcase_image": ""
        }
      },
      {
        "type": "showcase_item",
        "values": {
          "showcase_name": "Fox",
          "showcase_image": ""
        }
      }
    ]
  }
}
```