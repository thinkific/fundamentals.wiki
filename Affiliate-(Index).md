## Description

## Snippets
The following is a list of snippet imports found in the template:

+ [Affiliate Dashboard Menu](https://github.com/thinkific/fundamentals/wiki/Affiliate-Dashboard-Menu)

## Template Markup

```html
{% comment %}
  This is the Affiliate Index page.
  This is where affiliate users can view general affiliate information.
{% endcomment %}

<div class="affiliate">
  <div class="container">
    <div class="row">

      <div class="page__menu hidden-print">
        {% include 'affiliate_dashboard_menu' %}
      </div>

      <div class="page__content">
        <h2>{{ 'liquid.views.affiliate_index_page.header_general_affiliate_information' | translate }}</h2>

        {{ 'liquid.views.affiliate_index_page.msg_affiliate_comission_percent_of_sales_1' | translate }}
        {{ page.affiliate_commission_percentage }}
        {{ 'liquid.views.affiliate_index_page.msg_affiliate_comission_percent_of_sales_2' | translate }}
      </div>

    </div>
  </div>
</div>
```

## Style

[_page_affiliate.scss]()