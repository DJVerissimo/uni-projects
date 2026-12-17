# Report Interpretation Notes

These notes are based on the saved report layout, field bindings, visual queries, and filters. They explain what can be assessed from that structure. The report was not refreshed or rendered in Power BI Desktop, and the review does not establish numerical KPI values, leading routes, or trends in the underlying records.

## Sales, profits, and ticket volume

The Profits page combines a measure labelled **Profits** with total sales, discounts, refund expenses, and ticket counts. These indicators answer different questions. A route can have many tickets but a lower average ticket value, so ticket volume alone does not establish its financial contribution.

The stored total-sales visual uses a **sum of ticket prices**. The decomposition tree on the Ticket Analysis page also sums price; its revised title is therefore **Total Sales by Ticket Class, Ticket Type and Railcard**. Its branches represent contributions to total sales, rather than average ticket prices. The separate average-price cards address a different question.

The DAX definition of Profits was not inspected in this review. Its name should not be taken as proof that all operating costs are included. Similarly, refund requests and the report's refund-expense measure should not automatically be treated as the same quantity.

## Journeys and geographic coverage

The journey page links departure stations and arrival destinations, using ticket count to size the flow-map connections. This supports an exploration of where ticket activity is concentrated. The lines show report relationships between locations; they do not establish actual rail infrastructure or the physical route followed.

The stored station treemaps include a **500-ticket threshold** in their visual filters. The flow map also contains a hidden destination filter excluding **Durham**. As a result, these views can cover different subsets of the data. A location missing from one visual should not be interpreted as having no activity, and totals across these visuals need not be directly comparable.

## Time, status, and refunds

The timeline combines purchase-time and departure-time concepts. They refer to different events, and interpreting a peak requires checking which measure and time field the visual uses. The revised Profits-page slicer title is **Purchase Time of Day**, matching its bound `Time Of The Day` field instead of the original date-oriented wording.

Journey-status visuals are weighted by the report's ticket-count measure. A displayed share can therefore describe tickets associated with delayed or cancelled journeys, rather than the percentage of distinct train services affected. A service-level punctuality conclusion would require a confirmed service identifier and denominator.

The delay-reason visual is restricted to **Cancelled** and **Delayed** statuses. Its composition describes those selected statuses, rather than all journeys. Likewise, a high refund-request share does not by itself establish the amount paid back or the reason for the request.

## Ticket and railcard comparisons

The 100% stacked charts compare category shares within each displayed group. Similar percentages can hide very different numbers of tickets, so the percentage views should be read alongside counts. Several railcard visuals count non-null values of payment method, purchase type, or ticket class; these are not automatically counts of unique passengers.

Differences between railcard categories are descriptive associations. They do not establish that railcard ownership causes a particular payment method, purchase behaviour, or refund outcome. Ticket mix, route choice, price, and other factors may differ between the groups.

## Tooltip percentages

The sales/refunds tooltip uses **Refund Expenses** and **Total Sales** as separate donut slices. A slice percentage is calculated relative to the combined slices; it should not be read as refund expenses divided by total sales. Measure definitions and the intended denominator need to be checked before interpreting this as a refund rate.

## Limits of this review

The English revision changes presentation labels while preserving the original data model and report logic. The original table and measure identifiers remain in place. The source-data provenance, reporting period, row count, DAX definitions, numerical findings, and final rendered appearance were not verified. These notes provide an interpretation guide and identify visible configuration issues; they do not substitute for checking the report in Power BI Desktop.
