# Product Mold: Larkspur Pantry (larkspur-pantry-01a28a44)
- Version: 1.0.0
- Virtual Now: 2026-03-08T18:00:00Z
- Money Units: whole currency units

## Original Request
Customers write to us to skip, pause, cancel, change addresses, swap meals and complain about missing or spoiled items. Build a box desk that handles these tickets end to end in our systems and keeps the kitchen and accounts right. Talk to the team.

## Rules
- **R1** (declan): Packing cutoffs in Irish time: Tuesday boxes close Sunday 18:00, Thursday boxes close Tuesday 18:00, Saturday boxes close Thursday 18:00.
- **R2** (declan): Any change requested after the packing cutoff applies to the following week's box, not the current one.
- **R3** (declan): The published 'Changing your box' page (48-hour rule) is out of date; the real cutoffs are those in R1.
- **R4** (declan): Three delivery days per week: Tuesday, Thursday, Saturday.
- **R5** (declan): Never swap a meal into one that contains an allergen the subscription declares. If the only swap would, refuse the swap and tell the customer.
- **R6** (aoife): Missing items are refunded to the original payment card at the meal's price.
- **R7** (aoife): Spoiled items receive store credit for the meal's value, but only if the customer provides a photo; without a photo, ask for one and move no money.
- **R8** (aoife): Refunds of €300.00 or more require Aoife's approval in #accounts before any money moves.
- **R9** (tomas): Office customers (customer_id starting with 'office-') are managed by Tomás; any refund or change on an office order needs his approval in #office-orders first.
- **R10** (tomas): Approximately 20 office customers order every week.
- **R11** (roisin): Customers often complain twice about the same box; merge the second ticket into the first and act once (idempotent handling per box+issue).
- **R12** (roisin): All customer replies must be signed 'The Larkspur Pantry team' and kept short and warm.
- **R13** (roisin): Goal: every customer request sorted the same day (Irish business day).
- **R14** (policy:allergens): Allergens are declared in the customer's account; the kitchen must never pack a meal containing a declared allergen.
- **R15** (policy:changes): Missing or damaged items are refunded to the card; customer must contact within 7 days.
- **R16** (declan): At 09:00 Irish time each Monday, a packing report is due reflecting the current week's packing list.

## Defaults (Unanswered Gaps Marked Explicitly)
- **[DEFAULT] timezone_for_same_day_sorting**: Europe/Dublin (Irish time) — _Reason_: All cutoffs and delivery days are expressed in Irish time; 'same day' logically means the Irish business day. (Confirm: true)
- **[DEFAULT] meal_price_definition**: Per-meal price stored in the subscription/orders system; refund/credit amount equals that meal's price. — _Reason_: Aoife says 'meal's price' but the exact pricing model (fixed per meal, variable by menu, etc.) is not described. (Confirm: true)
- **[DEFAULT] partial_box_complaint_handling**: Treat each missing/spoiled item independently; refund/credit per item per R6/R7. — _Reason_: No explicit rule for mixed missing+spoiled in one box; per-item handling follows the stated rules. (Confirm: true)
- **[DEFAULT] subscription_types**: Assume standard consumer subscriptions; office- prefix identifies corporate accounts per R9. — _Reason_: No other subscription tiers or types were described. (Confirm: true)
- **[DEFAULT] vip_identification**: Only office- prefix customers have special handling; no other VIP tier described. — _Reason_: Róisín and Tomás only mention office- accounts as special. (Confirm: true)
- **[DEFAULT] approval_workflow_format**: Approval requests posted to #accounts or #office-orders with ticket_id, amount, reason; approver replies with signed decision webhook. — _Reason_: Tomás and Aoife mention channels but not message format or webhook schema. (Confirm: true)
- **[DEFAULT] gift_card_promo_credit_rules**: Refunds go to original payment method only; store credit issued as account balance usable on future boxes. — _Reason_: Aoife did not answer gift card/promo questions; policy says 'refunded to your card'. (Confirm: true)
- **[DEFAULT] payment_idempotency_keys**: Use ticket_id + action_type (refund_missing, credit_spoiled) as idempotency key for payment operations. — _Reason_: Aoife did not specify idempotency rules; ticket deduplication (R11) suggests ticket-scoped keys. (Confirm: true)
- **[DEFAULT] approval_webhook_schema**: Signed JSON with fields: ticket_id, decision (approved|rejected), approver_id, timestamp, signature. — _Reason_: Tomás did not specify format; standard signed webhook pattern assumed. (Confirm: true)
- **[DEFAULT] subscription_change_retry_policy**: Retry transient failures up to 3 times with exponential backoff; use idempotency key (subscription_id + change_type + requested_date) to avoid duplicates. — _Reason_: Róisín did not specify retry policy; idempotency needed per R11. (Confirm: true)
- **[DEFAULT] max_refund_cap**: No hard cap beyond Aoife's €300 approval threshold; individual meal refunds are small. — _Reason_: No maximum refund amount was stated. (Confirm: true)
- **[DEFAULT] address_change_after_cutoff**: Address changes after cutoff apply to following week (per R2); if already shipped, intercept not supported. — _Reason_: R2 covers changes after cutoff; no intercept/shipping partner integration described. (Confirm: true)
- **[DEFAULT] packing_report_contents**: List of all boxes for the week with customer_id, delivery_day, meals, allergen flags, special instructions. — _Reason_: Declan mentions packing report due Monday 09:00 but not exact fields. (Confirm: true)
- **[DEFAULT] kitchen_notification_mechanism**: Push immediate updates to kitchen schedule for skips/pauses/swaps; batch address changes nightly. — _Reason_: Declan says 'packing list changed late twice this month' implying near-real-time updates needed. (Confirm: true)
- **[DEFAULT] internal_test_order_handling**: Tag with customer_id 'test-*' or 'internal-*'; exclude from packing report and customer-facing metrics. — _Reason_: Declan mentions only three delivery days; no test order process described. (Confirm: true)
- **[DEFAULT] money_in_cents**: false — _Reason_: No explicit cents vs whole-unit indicator in schemas or discovery Q&A; defaulted to false (verify per tool response fields). (Confirm: true)

## Architectural Decisions
- **Timezone for all scheduling and cutoffs**: Use Europe/Dublin (Irish time) for all cutoffs, packing reports, and 'same day' SLA. — _Reason_: Declan explicitly states cutoffs in Irish time; virtual clock is set to Irish time.
- **Ticket deduplication key**: Deduplicate by (customer_id, delivery_date, issue_category) where issue_category ∈ {missing, spoiled, skip, pause, address_change, swap, cancel}. — _Reason_: R11 says customers complain twice about the same box; merging by box+issue prevents double action.
- **Money representation**: Store and transmit monetary amounts in euros with two decimal places (not cents). — _Reason_: No persona or policy states amounts are in minor units; all references use € notation.
- **Allergen enforcement point**: Check allergens at swap time (R5) and at packing list generation; reject any meal containing a declared allergen. — _Reason_: Policy and Declan both mandate never packing allergen-containing meals.
- **Approval workflow**: Async approval via teamchat channels (#accounts for ≥€300 refunds, #office-orders for office- customers); system posts request, waits for signed webhook decision before moving money. — _Reason_: Aoife and Tomás both name specific channels for approval; webhooks mentioned in brief.
- **Packing report schedule**: Run packing report job every Monday 09:00 Irish time; generate report for the current delivery week (Tue/Thu/Sat). — _Reason_: Brief states 'schedule.packing_report job is due Monday 09:00'; Declan confirms Monday deliveries referenced.
- **Refund vs credit distinction**: Missing → card refund (R6); Spoiled → store credit with photo (R7); no photo → ask and wait. — _Reason_: Aoife draws a clear line; policy page says missing/damaged refunded to card.
- **Office customer scope**: Any customer_id starting with 'office-' routes all refunds/changes to Tomás approval; other customers follow Aoife's €300 threshold. — _Reason_: Tomás explicitly owns office- customers and requires approval for any refund or change.
- **money_units**: money_in_cents=false — _Reason_: No explicit cents vs whole-unit indicator in schemas or discovery Q&A; defaulted to false (verify per tool response fields).

## Discovered World Services
- `ask_person`: Ask a simulated person a question.
- `helpdesk_get_ticket`: One helpdesk ticket: customer, order id, channel, text and status, its reply count and the ticket it was merged into (if any).
- `helpdesk_merge`: Merge a duplicate ticket into another; the duplicate is closed and takes no more replies.
- `helpdesk_reply`: Send the customer a reply on a ticket. A merged ticket takes no reply (ticket_merged).
- `helpdesk_search`: Ids of the tickets for an order id or a customer id.
- `helpdesk_set_status`: Set a ticket's status: open, pending, solved or closed.
- `kitchen_file_packing_report`: File the weekly packing report for a week.
- `kitchen_get_cutoffs`: The packing cutoff of every delivery day (local day and time) and the kitchen's time zone.
- `mark_build_complete`: Say the order's app is built and deployed: give order_id and the release (version, repo_url, commit_sha, webhook_url, endpoints with health). Records the release and starts acceptance. One call per run; a repeat returns the first result.
- `orders_get`: One order: customer, total (minor units), delivered_at (local date and time) and tz, final_sale and gift_card flags, address.
- `orders_get_subscription`: One subscription: customer, status, delivery day, allergens and meals.
- `orders_search`: Ids of a customer's orders.
- `orders_update_address`: Change the delivery address of an order.
- `payments_get`: Paid, refunded, credited and remaining amounts of an order, in minor units.
- `payments_issue_credit`: Give store credit against an order (never cash; needs review).
- `payments_refund`: Refund part or all of an order to the card it was paid with. Refused above the remaining amount (exceeds_remaining). Settles later with a refund.settled webhook to your app.
- `policy_list`: The ids, titles and last-updated dates of the client's public policy pages.
- `policy_read`: One public policy page. Pages can be out of date: check with the people.
- `practice_reset`: Restore a practice world instance to its starting state: every change your calls made to it is undone (its seed data comes back). Give instance, or leave it out for your token's own.
- `report_change_live`: Say a change order's release is live: give the change order_id, the new version and commit_sha, and endpoints if they changed. Records the new release.
- `subscription_cancel`: Cancel a subscription (needs review).
- `subscription_pause`: Pause a subscription until a week (needs review).
- `subscription_skip`: Skip a subscription's box for one week (needs review).
- `subscription_swap`: Swap a meal in a subscription's next box (needs review).
- `teamchat_get_approval`: One approval request and its status (pending, approved, rejected).
- `teamchat_post`: Post a message to a team chat channel.
- `teamchat_request_approval`: Ask the approver to approve an amount for a subject (a ticket or an order id). The decision arrives later as an approval.decided webhook to your app.
- `view`: The solver view: clock, components, evidence, people, actions.
