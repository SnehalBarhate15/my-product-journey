# Supplier Order Collaboration: Catching Delays Before They Become Stockouts

*Independent case study using public information. Not affiliated with Kuehne+Nagel or Infor. All numbers are illustrative assumptions, not real data.*

## Summary

- **User:** Purchasing manager at an importer that sources from overseas suppliers
- **Problem:** Supplier delays surface too late to act on, forcing buffer inventory, rush shipping, and manual follow-up
- **North star:** % of delayed orders flagged at least 1 week before the planned ship date
- **Recommendation:** Start with supplier reminders and rule-based purchasing manager alerts, which work from day one. Add AI delay prediction next, once enough order history exists.
- **Skills shown:** Problem framing, north star and KPI tree, RICE prioritization, roadmap, user stories and acceptance criteria, AI product thinking

## 1. Context

Kuehne+Nagel's International Supply Chain (ISC) team has partnered with Infor Nexus since 2013 to give importers visibility and control across their supply chains [6]. Infor Nexus order collaboration gives buyers and suppliers a single shared view of order data, where they can confirm or negotiate order terms [5]. That shared view is only as useful as the updates suppliers put into it.

## 2. Problem and User

**Primary user:** Purchasing manager at an importer that sources from overseas suppliers

**Problem statement**

Purchasing managers at import companies that source from international markets need to know early if an order is going to be delayed, so they can act before the delay turns into a stockout. Once a purchase order goes to a supplier, buyers often cannot see its status until the goods arrive [1]. Even with order management tools, supplier confirmations can be late or missing, and updates may not come through in time (assumption to validate). The result is a time-consuming hassle: buffer inventory, urgent shipping rates, and manual follow-up with suppliers.

**Supporting evidence**

- Production problems such as material shortages or quality holds often go unreported until they can no longer be avoided [2].
- Only about half of supply chain leaders feel confident responding to disruption heading into 2026, and many name limited visibility into supplier performance as a key challenge [3].
- Ocean transit adds its own delays. Global schedule reliability was 62.6% in June 2026, and late vessels arrived 5.31 days behind on average [4]. An early warning at the order stage is the best buffer an importer has.

## 3. North Star and KPI Tree

**North star:** % of delayed orders flagged at least 1 week before the planned ship date

One week is assumed to be enough time for a purchasing manager to act, for example by expediting freight, moving stock between warehouses, or warning their sales team. This threshold should be validated with purchasing managers.

**Candidates considered**

| Candidate | Decision | Reason |
|---|---|---|
| Number of unexpectedly delayed shipments | Not chosen | Does not capture when the user finds out. A warning one day before the ship date leaves no time for a backup plan. |
| % of delayed orders flagged at least 1 week before the planned ship date | **Chosen** | Measures what the user actually needs: enough warning to make a backup plan. Stated as a rate, so it only improves when the product catches more delays, not when delays or customers increase. |
| Number of stockouts | Not chosen | Driven by many factors outside the product, such as demand spikes and buffer stock. The product's job is the advance warning. |

**KPI tree**

| Layer | KPI | Better when |
|---|---|---|
| Adoption | % of confirmed orders with a supplier update | Higher |
| Adoption | % of alerts acknowledged by the purchasing manager | Higher |
| Value delivered | % of customers who manually ask for order updates | Lower |
| Value delivered | Extra cost paid for expedited shipping, in dollars | Lower |
| Business health | % of recurring customers | Higher |
| Business health | % of customers who increase order volume | Higher |
| Guardrail | Supplier satisfaction | Holds at or above baseline |
| Guardrail | % of reroutes caused by false delay alerts | Lower |
| Guardrail | % of delay alerts that were accurate | Higher |

Because delay prediction relies on AI in later phases, the guardrails also measure whether its alerts can be trusted. If accuracy drops or false-alert reroutes rise, the model needs review before it is used more widely.

## 4. Solution Options

| Option | What it does | KPI it targets |
|---|---|---|
| AI delay prediction | Learns from each supplier's on-time history to flag likely delays before the supplier reports them | North star; % of delay alerts that were accurate |
| Supplier reminders | Prompts suppliers before the planned ship date to post an update or confirm the order is on track | % of confirmed orders with a supplier update |
| Supplier rating | Gives suppliers who update reliably a visible rating that sets them apart when buyers compare suppliers | % of confirmed orders with a supplier update |
| Purchasing manager alerts | Alerts the purchasing manager when a supplier posts a delay, or when simple rules flag an order as at risk, such as no confirmation in time or a pushed ship date | % of alerts acknowledged by the purchasing manager |
| Supplier training | Trains suppliers to use the platform, with a focus on new suppliers | % of confirmed orders with a supplier update; % of reroutes caused by false delay alerts |

**Insight:** Three of the five options target the supplier update rate. Supplier adoption is the main lever in this problem.

**Considered and set aside:** Weather tracking. Storms matter to the purchasing manager, but most weather delays happen at sea, after the planned ship date, so they fall outside this north star. It is a candidate for a future end-to-end visibility scope.

## 5. RICE Prioritization

**Assumption (illustrative, not real data):** One mid-size importer working with 50 suppliers, placing 500 orders per quarter, of which about 20% (100 orders) are delayed.

**Scoring:** Reach = orders affected per quarter. Impact on the north star: 3 massive, 2 high, 1 medium, 0.5 low. Confidence: 80% some evidence, 50% mostly a guess. Effort = person-months. Score = Reach x Impact x Confidence / Effort.

| Rank | Option | Reach | Impact | Confidence | Effort | Score |
|---|---|---|---|---|---|---|
| 1 | AI delay prediction | 400 | 3 | 80% | 4 | **240** |
| 2 | Supplier rating | 400 | 1 | 80% | 3 | **107** |
| 2 | Supplier training | 400 | 1 | 80% | 3 | **107** |
| 4 | Supplier reminders | 250 | 1 | 80% | 2 | **100** |
| 5 | Purchasing manager alerts | 100 | 1 | 80% | 2 | **40** |

**How each score was set**

**AI delay prediction**
- Reach 400: Excludes about 10 new suppliers without enough history to predict from.
- Impact 3: Moves the north star directly, without waiting for suppliers to update.
- Confidence 80%: Forecasting from historical patterns is an established commercial approach, for example IBM Planning Analytics [7]. Whether it works for supplier delays is still unproven.
- Effort 4: Prediction model plus platform and alert integration.

**Supplier rating**
- Reach 400: New suppliers start without a rating and earn one as their order history builds, so about 10 of the 50 suppliers are not affected at first.
- Impact 1: Motivates suppliers competing for business to update more often, but only if buyers actually look at the ratings.
- Confidence 80%: Ratings are a proven motivator in comparable settings, such as seller ratings on online marketplaces and supplier scorecards in procurement.
- Effort 3: A score based on update history, shown on the supplier's profile and visible to buyers when they compare suppliers.

**Supplier training**
- Reach 400: Existing suppliers are trained first, and new suppliers as they join.
- Impact 1: Trained suppliers update more often and more accurately.
- Confidence 80%: Training and enablement content is a standard way to drive platform adoption.
- Effort 3: Training materials, live sessions, ongoing onboarding for new suppliers, and versions in multiple languages, since suppliers are international.

**Supplier reminders**
- Reach 250: Reminders go out only for orders approaching their planned ship date.
- Impact 1: A fair share of suppliers respond and some delays surface earlier, but there is no incentive to respond.
- Confidence 80%: Reminders are a common pattern in supplier portals. Infor's supply management software already emails buyers about purchase order acknowledgements [8].
- Effort 2: Reminders plus a quick update form and a "no changes" option.

**Purchasing manager alerts**
- Reach 100: Only orders flagged by the rules as delayed or at risk.
- Impact 1: The rules, such as a missing confirmation, catch a fair share of delays a week or more early.
- Confidence 80%: Rule-based exception alerts are an established pattern. Infor's documentation describes acknowledgement reports that flag mismatched delivery dates [8].
- Effort 2: Alerts plus 2 or 3 simple detection rules.

**Sensitivity check**

Impact is the least certain input for AI delay prediction, since no model exists yet.

| AI impact | Score | Still ranked first? |
|---|---|---|
| 3 (as scored) | 240 | Yes |
| 2 | 160 | Yes |
| 1 | 80 | No, falls below the supplier options |

AI prediction stays the top option as long as its impact is at least high. Prediction accuracy is the first thing to validate before investing in it.

**Decision**

AI prediction scores highest, but it takes about 4 months to build and needs order history before it predicts well. I would start with rule-based purchasing manager alerts, which work from day one and build the alert system the AI will later reuse. AI prediction moves to Next.

**Tie-break:** Supplier rating, supplier training, and supplier reminders score about the same. Supplier reminders go to Now because they directly prompt suppliers to start updating. The rating depends on history that takes time to build, and training makes updating easier but does not prompt suppliers to do it.

## 6. Roadmap

| Phase | Item | Why here | KPI it moves | Trigger |
|---|---|---|---|---|
| Now | Supplier reminders | Low effort. Starts building the supplier update history that later phases depend on. | % of confirmed orders with a supplier update | Start now |
| Now | Purchasing manager alerts | Simple rules, such as no supplier confirmation in time or a pushed ship date, reach the purchasing manager from day one without needing history. | % of alerts acknowledged by the purchasing manager | Start now |
| Next | AI delay prediction | Builds on the supplier history and alert system from Now. | North star; % of delay alerts that were accurate | Start when 3 months of history exist and 80% of orders are confirmed. Scale up when the model predicts delays with 80% accuracy. |
| Later | Supplier rating | Needs enough update history per supplier to rate fairly. | % of confirmed orders with a supplier update | Start when each supplier has 3 months of update history. |
| Later | Supplier training | Most useful for new suppliers joining the platform. | % of confirmed orders with a supplier update; % of reroutes caused by false delay alerts | Start when new suppliers' update rate falls below existing suppliers'. |
| Later | AI-assisted supplier updates | AI reads supplier emails and documents and suggests a status update, so suppliers do not have to log in. | % of confirmed orders with a supplier update; supplier satisfaction | Start after AI delay prediction is scaled up. |

## 7. User Stories and Acceptance Criteria

Stories cover the two Now items only.

### Now item 1: Supplier reminders

Suppliers get a reminder before the planned ship date to post an update or confirm the order is on track.

**Story 1**
As a supplier, I want an "Anything to update?" notification 2 weeks before the planned ship date, so that I receive fewer follow-up emails from customers.

- **AC1:** Given I have confirmed the order on the platform, when its planned ship date is 2 weeks away, then I receive a reminder showing the order number and planned ship date, with the option to post an update or confirm no changes.
- **AC2:** Given I received a reminder for a confirmed order, when I post an update with a new estimated ship date, then the order shows my new estimate alongside the original planned ship date, and the purchasing manager is notified.
- **AC3:** Given I received a reminder for a confirmed order, when I select "No changes, order on track," then the order is marked as confirmed on track with the date of my confirmation, and the reminder closes.
- **AC4:** Given I received a reminder and took no action, when X days have passed, then I receive a second reminder for the same order. (See open question 3.)
- **AC5:** Given I have received two reminders and took no action, when Y days have passed, then the order is flagged to the purchasing manager as "No supplier response." (See open question 3.)

**Story 2**
As a supplier, I want to post an update any time before the planned ship date, so that I avoid last-minute escalation calls and penalties for late shipments.

- **AC1:** Given I have a confirmed order whose planned ship date has not passed, when I open that order, then I see a "Post update" option.
- **AC2:** Given I have a confirmed order whose planned ship date has not passed, when I submit an update with a new estimated ship date and a reason, then the order shows my new estimate alongside the original planned ship date, and the purchasing manager is notified.
- **AC3:** Given I have a confirmed order for which I have already posted an update, when its planned ship date is 2 weeks away, then I still receive the reminder, and it shows my most recent update so I do not have to re-enter it.

### Now item 2: Purchasing manager alerts

The purchasing manager is alerted when a supplier posts a delay, or when simple rules flag an order as at risk, such as no supplier response.

**Story 3**
As a purchasing manager with open orders, I want to be notified as soon as an order is at risk of missing its planned ship date, so that I can make alternative plans and keep my customers satisfied.

- **AC1:** Given an order is confirmed, when the supplier posts an update with an estimated ship date later than the planned ship date, then I immediately see an alert with the original and new dates and the supplier's reason.
- **AC2:** Given an order is confirmed, when the supplier has not responded after two reminders, then I receive an alert stating "No supplier response," showing the order number, the planned ship date, and the reminders that were sent.
- **AC3:** Given I received an alert for an order, when I click "Acknowledge," then the alert is marked as acknowledged with the date and time, and the supplier is notified that I have acknowledged their update.

**Story 4**
As a purchasing manager with multiple at-risk orders, I want to filter and sort my alerts, so that I can decide what to deal with first.

- **AC1:** Given I have more than one open alert, when I open the alerts view, then I see all open alerts in one list, each showing the order number, supplier, alert type, planned ship date, new estimated date if any, and days left until the planned ship date.
- **AC2:** Given I am viewing the alerts list, when I sort by days left until the planned ship date, then the orders closest to their planned ship date appear first.
- **AC3:** Given I am viewing the alerts list, when I filter by alert type (supplier delay or no supplier response) or by supplier, then only the matching alerts are shown.
- **AC4:** Given I have acknowledged an alert, when I view the alerts list, then that alert shows as acknowledged, and I can filter to show only alerts I have not acknowledged.

## 8. Open Questions

| # | Open question | Why it matters | Who decides |
|---|---|---|---|
| 1 | Should suppliers be able to change the planned ship date directly, or only submit a new estimate? | The importer set that date, so letting suppliers edit it affects trust and accountability. | Product, with input from customers |
| 2 | Should suppliers have a way to close a reminder without confirming anything? | Without it, some suppliers may confirm "on track" just to clear the reminder. | Product and UX |
| 3 | How many days between the first reminder, the second reminder, and the flag (X and Y)? | The flag must reach the purchasing manager at least a week before the planned ship date. | Product, with input from operations |
| 4 | When the purchasing manager acknowledges a "No supplier response" alert, should the supplier be notified? | It could prompt the supplier to respond, or feel like pressure. | Product, with input from customers |
| 5 | What should the default sort order of the alerts list be, and should acknowledged alerts stay in the list? | Sets what the purchasing manager sees first every time she opens it. | Product and UX, with input from purchasing managers |

## 9. Validation Plan

A classic A/B test is not practical here. There are relatively few large customers, order cycles take weeks or months, and contracts make it hard to give similar customers different products.

**Approach**
- **Pilot:** Roll out the Now items to 2 or 3 importers and their suppliers for one quarter.
- **Compare:** Measure pilot customers against their own previous quarter, and against similar customers not in the pilot.
- **Supplier-level test:** Within a pilot customer, send reminders to half of their suppliers to isolate the effect of reminders on update rates.

**Success criteria (illustrative)**
- North star improves by at least 10 percentage points over the pilot customers' baseline.
- Supplier update rate rises over baseline.

**Stop or rethink if**
- Supplier satisfaction drops below baseline.
- Reroutes caused by false delay alerts increase.

## 10. Risks and Next Steps

**Risks**
- **Suppliers ignore reminders:** Mitigated by escalating unanswered reminders to purchasing manager alerts. Rating and training later add incentive and ease.
- **Alert fatigue:** Too many alerts could lead purchasing managers to ignore them. Watch the acknowledgement rate and alert accuracy.
- **New suppliers lack history:** AI prediction and ratings cannot help at first. Rule-based alerts cover them from day one.
- **Supplier burden:** Extra requests could strain supplier relationships. Supplier satisfaction is a guardrail.
- **Core assumption unproven:** That supplier confirmations are often late or missing needs to be validated before building.

**Next steps**
1. Interview 5 to 8 purchasing managers to validate the problem and the 1-week threshold.
2. Resolve open questions 1 and 3 with operations and customers.
3. Pull baseline values for the north star and adoption KPIs from existing order data.

## Sources

1. IBM, [Challenges in Supply Chain Visibility](https://www.ibm.com/support/pages/challenges-supply-chain-visibility)
2. Container News, [Why B2B supply chain management starts before the container reaches the port](https://container-news.com/why-b2b-supply-chain-management-starts-before-the-container-reaches-the-port/)
3. Supply Chain 24/7, [Visibility and Supplier Gaps Emerge as Sourcing Risk, Survey Finds](https://www.supplychain247.com/article/visibility-supplier-gaps-sourcing-risk-2026/leadership)
4. Container News, [Sea-Intelligence: Global schedule reliability drops to 62.6% in June 2026](https://container-news.com/sea%e2%80%91intelligence-global-schedule-reliability-drops-to-62-6-in-june-2026/)
5. Infor, [Infor Nexus Financial Supply Chain Management brochure](https://dam.infor.com/api/public/content/5a5b51dd15654b3787ddba26d3d0587f)
6. Infor, [Kuehne+Nagel connects its customers to success with Infor Nexus](https://www.infor.com/resources/kuehne-nagel-connects-customers-to-success)
7. IBM, [AI forecasting in IBM Planning Analytics](https://www.ibm.com/products/planning-analytics/ai-forecasting)
8. Infor Supply Management documentation, [Purchase order acknowledgement results](https://docs.infor.com/ifsm/2026.x/en-us/ifsmolh/ifsmpurchug/cmo1450797951509.html)
