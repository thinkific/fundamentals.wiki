## Description

## Snippets
The following is a list of snippet imports found in the template:

+ [Affiliate Dashboard Menu](https://github.com/thinkific/fundamentals/wiki/Affiliate-Dashboard-Menu)

## Template Markup

```html
<div class="affiliate">
  <div class="container">
    <div class="row">
      <aside class="page__menu hidden-print">
        {% include 'affiliate_dashboard_menu' %}
      </aside>
      <main class="page__content" id="main-content" role="main">
        <h1 class="page__heading">{{ 'liquid.views.affiliate_index_page.header_general_affiliate_information' | translate }}</h1>
        {{ 'liquid.views.affiliate_index_page.msg_affiliate_comission_percent_of_sales_1' | translate }}
        <strong>{{ page.affiliate_commission_percentage }}</strong>
        {{ 'liquid.views.affiliate_index_page.msg_affiliate_comission_percent_of_sales_2' | translate }}
      </main>
    </div>
  </div>
</div>
```

## Style

+ [page_affiliate.scss](https://github.com/thinkific/fundamentals/wiki/page_affiliate.scss)
