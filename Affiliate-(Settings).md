## Description

## Snippets
The following is a list of snippet imports found in the template:

+ [Affiliate Dashboard Menu](https://github.com/thinkific/fundamentals/wiki/Affiliate-Dashboard-Menu)

## Template Markup

```html
{% comment %}
  This is the Affiliate Settings page.
  This is where affiliate users can edit their affiliate settings.
{% endcomment %}

<div class="affiliate">
  <div class="container">
    <div class="row">

      <div class="page__menu hidden-print">
        {% include 'affiliate_dashboard_menu' %}
      </div>

      <div class="page__content">
        <h2>{{ 'liquid.views.affiliate_settings_page.header_affiliate_information' | translate }}</h2>

        {% form 'affiliate_settings' %}
          {% if errors.size > 0 %}
            {% include 'form_errors' %}
          {% endif %}

          {% assign field = fields.affiliate_code %}

          <div class="form__group">
            <label class="form__label" for="{{ field.name }}">{{ field.label }}</label>
            <input class="form__control" type="text" name="{{ field.name }}" value="{{ field.value }}" disabled />
          </div>

          {% assign field = fields.affiliate_commission %}

          <div class="form__group">
            <label class="form__label" for="{{ field.name }}">{{ field.label }}</label>
            <input class="form__control" type="text" value="{{ field.value }}" disabled />
          </div>

          {% assign field = fields.affiliate_payout_email %}

          <div class="form__group">
            <label class="form__label" for="{{ field.name }}">{{ field.label }}</label>
            <input class="form__control" type="email" name="{{ field.name }}" value="{{ field.value }}" />
          </div>

          <div class="form__button-group">
            <input class="button button-primary" type="submit" value="{{ fields.submit.label }}" />
          </div>

        {% endform %}
      </div>
    </div>
  </div>
</div>
```

## Style

[_page_affiliate.scss]()