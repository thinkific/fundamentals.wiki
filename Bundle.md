## Description

## Available Sections
The following is a list of sections available to the page template:

+ [Banner](https://github.com/thinkific/fundamentals/wiki/Banner)
+ [Description](https://github.com/thinkific/fundamentals/wiki/Description)
+ [Bundle Includes](https://github.com/thinkific/fundamentals/wiki/Bundle-Includes)
+ [Course Cards](https://github.com/thinkific/fundamentals/wiki/Course-Cards)
+ [Instructor](https://github.com/thinkific/fundamentals/wiki/Instructor)
+ [Reviews](https://github.com/thinkific/fundamentals/wiki/Reviews)
+ [Bonus](https://github.com/thinkific/fundamentals/wiki/Bonus)
+ [Call To Action](https://github.com/thinkific/fundamentals/wiki/Call-To-Action)
+ [Checklist](https://github.com/thinkific/fundamentals/wiki/Checklist)
+ [Countdown Timer](https://github.com/thinkific/fundamentals/wiki/Countdown-Timer)
+ [Pricing Table](https://github.com/thinkific/fundamentals/wiki/Pricing-Table)
+ [Showcase](https://github.com/thinkific/fundamentals/wiki/Showcase)
+ [Testimonials](https://github.com/thinkific/fundamentals/wiki/Testimonials)
+ [Icon & Text](https://github.com/thinkific/fundamentals/wiki/Icon-&-Text)
+ [Image & Text](https://github.com/thinkific/fundamentals/wiki/Image-&-Text)
+ [Video](https://github.com/thinkific/fundamentals/wiki/Video)

## Snippets
The following is a list of snippet imports found in the template:

+ [product_landing_page_coupon_block]()
+ [product_action_buttons]()
+ [bundle_courses]()

## Template Markup

```html
{% layout 'theme' %}

{% comment %}
  This is the default Bundle landing page

  If a user enters a coupon URL ( yoursite.com?coupon=100) they
  will see a small section that displays details about the coupon.
{% endcomment %}

{% if page.bundle.coupon_supported and page.coupon_code_provided %}
  {% include "product_landing_page_coupon_block" %}
{% endif %}

{% assign bundle = page.bundle %}

<div class="bundle">
  {% if content_for_page != empty %}
    {{ content_for_page }}
  {% else %}
    <section class="banner {% if bundle.banner_image_url != blank %}full-width-background{% endif %}">
      <div class="container">
        <h1 class="section__heading">{{ bundle.name }}</h1>
        {% if bundle.tagline != blank %}
          <p class="section__heading">{{ bundle.tagline }}</p>
        {% endif %}
        {% include 'product_action_buttons' %}
      </div>
    </section>

    {% if bundle.description != blank %}
      <section class="description" data-preview-item="description">
        <div class="container">

          <div class="section__content">

            <div class="section__body">
              {{ section.settings.body }}
            </div>

          </div>

        </div>
      </section>
    {% endif %}
    {% include 'bundle_courses' with bundle %}
  {% endif %}
</div>

{% style %}
...
{% endstyle %}

{% schema %}
...
{% endschema %}
```

## Style
Alignment, Layout & Style modifiers will be encapsulated with {% style %} & {% endstyle %} tags.

```css
.bundle {

  section.banner {

    {% if bundle.banner_image_url != blank %}
      $background-image: '{{ bundle.banner_image_url }}';
    {% else %}
      $background-image: null;
    {% endif %}

    $background-color: {{ theme.settings.accent_color }};
    $background-overlay-color: $background-color;
    $background-overlay-opacity: {{ bundle.banner_overlay_opacity_percentage }} * 0.01;

    @if $background-overlay-opacity {
      $color: rgba($background-overlay-color, $background-overlay-opacity);
      $overlay: linear-gradient(
        $color,
        $color
      );
    } @else {
      $overlay: null;
    }
    $img: if($background-image, url('#{$background-image}'), null);

    @if $img {
      $background: ($overlay, $img);
    } @else {
      $background: (rgba($background-overlay-color, $background-overlay-opacity));
    }

    &.full-width-background {
      @include background-image($background...);
    }
  }
}
```

## Schema
Schema will be encapsulated with {% schema %} & {% endschema %} tags.

```
{
  "sections": {
    "options": [
      "banner",
      "description",
      "bundle_includes",
      "course_cards",
      "instructor",
      "reviews",
      "bonus",
      "call_to_action",
      "checklist",
      "countdown_timer",
      "pricing_table",
      "showcase",
      "testimonials",
      "icon_and_text",
      "image_and_text",
      "video"
    ],
    "defaults": [
      "banner",
      "icon_and_text",
      "description",
      "showcase",
      "video",
      "checklist",
      "image_and_text",
      "pricing_table",
      "testimonials",
      "instructors",
      "bonus",
      "reviews",
      "call_to_action"
    ]
  }
}
```