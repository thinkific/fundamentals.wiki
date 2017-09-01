## Description

## Snippets
The following is a list of snippet imports found in the template:

+ [Affiliate Dashboard Menu](https://github.com/thinkific/fundamentals/wiki/Affiliate-Dashboard-Menu)

## Template Markup

```html
{% comment %}
  This is the Affiliate Reports page.
  This is where affiliate users can view how much commission they are owed.
{% endcomment %}

<div class="affiliate">
  <div class="container">
    <div class="row">

      <div class="page__menu hidden-print">
        {% include 'affiliate_dashboard_menu' %}
      </div>

      <div class="page__content">
        <h2>Financial Reports</h2>

        <div class="affiliate__commissions-overview">
          <div class="affiliate__commissions-owed">
            <h3>{{ 'liquid.views.affiliate_reports_page.label_total_commissions_owed' | translate }}</h3>
            <p>{{ page.total_commission_owed_in_dollars }}</p>
          </div>

          <div class="affiliate__commissions-paid">
            <h3>{{ 'liquid.views.affiliate_reports_page.label_total_commissions_paid' | translate }}</h3>
            <p>{{ page.total_commission_paid_in_dollars }}</p>
          </div>
        </div>

        <h3>
          {{ 'liquid.views.affiliate_reports_page.header_commissions' | translate }}
        </h3>
        {% if page.has_commissions %}
          <table class="affiliate__commissions">
            <thead>
              <tr>
                <th>{{ 'liquid.views.affiliate_reports_page.table_header_product' | translate }} </th>
                <th>{{ 'liquid.views.affiliate_reports_page.table_header_date' | translate }} </th>
                <th>{{ 'liquid.views.affiliate_reports_page.table_header_sale' | translate }} </th>
                <th>{{ 'liquid.views.affiliate_reports_page.table_header_commission' | translate }} </th>
              </tr>
            </thead>
            <tbody>
              {% for commission in page.commissions %}
                <tr>
                  <td>{{ commission.product_name }}</td>
                  <td>{{ commission.date | long_date }}</td>
                  <td>{{ commission.sale_total }}</td>
                  <td>
                    {% if commission.sale_was_refunded %}
                      <span class="affiliate-commission--refunded">
                        {{ commission.amount_without_refunds }}
                      </span>
                    {% endif %}
                    <span>{{ commission.amount_with_any_refunds }}</span>
                  </td>
                </tr>
              {% endfor %}
            </tbody>
          </table>
        {% else %}
          {{ 'liquid.views.affiliate_reports_page.message_no_commissions' | translate }}
        {% endif %}

        <h3>
          {{ 'liquid.views.affiliate_reports_page.header_payouts' | translate }}
        </h3>
        {% if page.has_payouts %}
          <table class="affiliate__payouts">
            <thead>
              <tr>
                <th>{{ 'liquid.views.affiliate_reports_page.table_header_date' | translate }} </th>
                <th>{{ 'liquid.views.affiliate_reports_page.table_header_amount' | translate }} </th>
              </tr>
            </thead>
            <tbody>
              {% for payout in page.payouts %}
                <tr>
                  <td>{{ payout.date | long_date }}</td>
                  <td>{{ payout.amount }}</td>
                </tr>
              {% endfor %}
            </tbody>
          </table>
        {% else %}
          {{ 'liquid.views.affiliate_reports_page.message_no_payouts' | translate }}
        {% endif %}

        <h3>
          {{ 'liquid.views.affiliate_reports_page.header_visitors' | translate }}
        </h3>
        {% if page.has_visitors %}
          <table class="affiliate__visitors">
            <thead>
              <tr>
                <th>{{ 'liquid.views.affiliate_reports_page.table_header_date' | translate }} </th>
                <th>{{ 'liquid.views.affiliate_reports_page.table_header_total' | translate }} </th>
              </tr>
            </thead>
            <tbody>
              {% for visitor_date in page.visitor_dates %}
                <tr>
                  <td>{{ visitor_date.date | long_date }}</td>
                  <td>{{ visitor_date.total_visitors }}</td>
                </tr>
              {% endfor %}
            </tbody>
          </table>
        {% else %}
          {{ 'liquid.views.affiliate_reports_page.message_no_visitors' | translate }}
        {% endif %}
      </div>

    </div>
  </div>
</div>
```

## Style

[_page_affiliate.scss]()