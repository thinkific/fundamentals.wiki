## Description

## Snippets
The following is a list of snippet imports found in the template:

+ [Affiliate Dashboard Menu](https://github.com/thinkific/fundamentals/wiki/Affiliate-Dashboard-Menu)

## Template Markup

```html
{% comment %}
  This is the Affiliate Links page.
  This is where affiliate users can view their affiliate links.
{% endcomment %}

<div class="affiliate">
  <div class="container">
    <div class="row">

      <div class="page__menu hidden-print">
        {% include 'affiliate_dashboard_menu' %}
      </div>

      <div class="page__content">
        <h2>{{ 'liquid.views.affiliate_links_page.header_affiliate_links' | translate }}</h2>

        <div class="affiliate__links">
          <h3>{{ 'liquid.views.affiliate_links_page.header_homepage_link' | translate }}</h3>
          <p>
            {{ page.homepage_link }}
          </p>
          <h3>{{ 'liquid.views.affiliate_links_page.header_product_links' | translate }}</h3>
          {% if page.has_affiliate_links %}
            <table class="affiliate__links">
              <thead>
                <tr>
                  <th>{{ 'liquid.views.affiliate_links_page.table_header_name' | translate }}</th>
                  <th>{{ 'liquid.views.affiliate_links_page.table_header_link' | translate }}</th>
                </tr>
              </thead>
              <tbody>
                {% for affiliate_link in page.affiliate_links %}
                  <tr>
                    <td>{{ affiliate_link.product_name }}</td>
                    <td>{{ affiliate_link.url }}</td>
                  </tr>
                {% endfor %}
              </tbody>
            </table>
          {% else %}
            {{ 'liquid.views.affiliate_links_page.message_no_products' | translate }}
          {% endif %}
        </div>
      </div>

    </div>
  </div>
</div>

```

## Style

[_page_affiliate.scss]()