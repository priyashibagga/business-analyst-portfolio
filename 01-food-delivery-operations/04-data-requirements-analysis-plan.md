# 04 – Data Requirements & Analysis Plan

## 1. Project Overview

This document outlines the data required to investigate the increase in delivery time and order rejections in the food delivery operation.

The analysis will focus on understanding demand, delivery partner availability, order allocation, delivery distance, partner earnings, restaurant preparation time, and operational costs.

The objective is to identify the reasons behind the operational problems and evaluate possible improvements before recommending a wider implementation.

*Note: All numerical figures used in this case study are simulated for learning and portfolio purposes.*

---

## 2. Data Requirements

### 2.1 Order Data

The following information is required to understand order demand and delivery performance:

- Number of orders received per hour.
- Number of accepted, rejected, completed and cancelled orders.
- Rejection and cancellation reasons.
- Who initiated the cancellation (customer, restaurant, delivery partner or system).
- Order placement timestamp.
- Order assignment timestamp.
- Order acceptance timestamp.
- Restaurant preparation and waiting time.
- Delivery distance.
- Delivery completion time.
- Restaurant location and order destination.

This data will help identify demand patterns, rejection trends and delays throughout the order lifecycle.

### 2.2 Delivery Partner Data

Partner data is required to understand availability, workload, productivity and earnings.

- Total registered delivery partners in each zone.
- Partner availability status (available, busy or offline).
- Scheduled shift start and end times.
- Actual login and logout times.
- Number of orders assigned per partner per hour.
- Number of orders accepted and rejected.
- Number of orders completed per partner.
- Average delivery duration.
- Time between completing one delivery and receiving the next assignment.
- Reasons for going offline.
- Base payment per completed order.
- Base payment per kilometre, if applicable.
- Additional distance-based incentive.
- Total partner payment.
- Total incentive expenditure.
- Average earnings per working hour.
- Actual working hours per partner.

This data will help determine whether partners are available when demand is highest, whether workload is distributed efficiently and whether payment structures influence order acceptance.

### 2.3 Zone Data

Zone-level data will help compare operational performance across different locations.

- Orders received per zone per hour.
- Total registered partners per zone.
- Available, busy and offline partners per zone.
- Orders per available partner per hour.
- Average delivery time per zone.
- Average delivery distance per zone.
- Rejection and cancellation rates per zone.
- Average partner earnings per zone.
- Traffic conditions.
- Partner movement between zones.
- Demand and partner availability during peak hours.

This information will help identify zones where demand is higher than available delivery capacity.

### 2.4 Order Lifecycle and System Data

To identify where delays occur, the complete order process needs to be examined.

The following timestamps should be recorded:

1. Order placed.
2. Order assigned to a delivery partner.
3. Order accepted.
4. Partner arrives at the restaurant.
5. Order picked up.
6. Order delivered.
7. Partner becomes available again.

Additional system information required:

- Partner's location at the time of assignment.
- Number of eligible and available partners nearby.
- Order allocation rules.
- Time taken to assign an order.
- Delay between a partner's status change and the system updating that status.
- Delay between order placement and order visibility to partners.
- Actual versus expected travel time.
- Reasons for partner restrictions or ineligibility.

This information will help distinguish between allocation problems, system delays and operational delays.

---

## 3. Data Sources

The required information will be collected from different teams and stakeholders.

| Data required | Primary source |
|---|---|
| Orders, delivery times and cancellations | Operations Manager |
| Partner availability and zone performance | Operations Manager |
| Shift schedules and working hours | Delivery Partner Operations |
| Partner earnings and incentive payments | Finance Team |
| Order allocation rules and system logs | Technology Team |
| System delays and status updates | Technology Team |
| Restaurant preparation time | Restaurant Manager |
| Restaurant waiting time | Restaurant Manager and Delivery Partners |
| Reasons for order rejection | Delivery Partners |
| Partner feedback and working conditions | Partner surveys and interviews |

Where possible, information from different sources should be cross-checked.

For example, restaurant preparation time can be compared with system timestamps and delivery partner feedback to understand whether delays are actually occurring at the restaurant.

Partner surveys and interviews will also help understand issues that may not be visible in operational data, such as dissatisfaction with payment structures or reasons for logging out during peak hours.

---

## 4. Key Performance Indicators (KPIs)

The following KPIs will be used to evaluate operational performance.

| KPI | Purpose |
|---|---|
| Average delivery time | Measures total customer waiting time from order placement to delivery. Partner delivery duration should be measured separately, from order acceptance to delivery. |
| Order rejection rate | Measures the percentage of assigned orders rejected by partners |
| Order cancellation rate | Measures the percentage of orders cancelled |
| Orders per available partner per hour | Measures demand against available delivery capacity |
| Orders completed per partner per working hour | Measures partner productivity |
| Partner availability rate | Measures how many registered partners are available during a given period |
| Average partner earnings per hour | Measures partner earnings against working time |
| Average payment per completed order | Measures partner payment for completed deliveries |
| Average delivery distance | Helps identify changes in delivery distance |
| Average restaurant waiting time | Measures delays between partner arrival and food pickup |
| Cost per completed order | Measures the operational cost of completing an order |
| Profit per completed order | Measures profitability at the individual order level |
| Total operating profit | Measures the overall financial impact |

### Important KPI calculations

**Order rejection rate**

(Number of rejected partner order offers ÷ Total partner order offers) × 100

**Orders per available partner per hour**

(Total incoming orders during the hour ÷ Average number of available partners during that hour)

**Partner productivity**

(Total completed orders ÷ Actual working hours)

**Average partner earnings per hour**

(Total partner earnings ÷ Actual working hours)

**Cost per completed order**

(Total relevant operating costs ÷ Total completed orders)

**Profit per completed order**

(Total operating profit ÷ Total completed orders)

**Partner availability rate**

(Average available partners ÷ Total registered partners) × 100

The calculations should use consistent definitions and comparable time periods.

For example, partner productivity should be compared separately by zone and between equivalent weekday and weekend periods.

---

## 5. Data Analysis Methods

Five analysis methods will be used to investigate the operational problems and evaluate potential solutions.

### 5.1 Trend Analysis

Trend analysis means tracking how a metric changes over time.

It will be used to identify patterns in:

- Average delivery time.
- Order volume.
- Partner availability.
- Rejection rates.
- Average delivery distance.
- Partner earnings.

For example, if delivery time increases from Monday to Friday, I would investigate whether order demand, delivery distance or partner availability also changes during that period.

The objective is to identify patterns that may explain the deterioration in performance.

### 5.2 Comparative Analysis

Comparative analysis means comparing two or more groups or periods to identify differences.

It will be used to compare:

- Zone A against Zone B.
- Peak hours against non-peak hours.
- Weekdays against weekends.
- Before and after a proposed operational change.
- Rejection rates across different delivery distance categories.

For example:

| Metric | Zone A | Zone B |
|---|---:|---:|
| Orders per hour | 60 | 40 |
| Available partners | 10 | 15 |
| Average delivery time | 25 min | 16 min |
| Rejection rate | 30% | 10% |
| Orders per available partner | 6 | 2.7 |

Zone A has more orders per available partner, a higher rejection rate and a longer delivery time.

This suggests a possible capacity gap that requires further investigation.

### 5.3 Correlation Analysis

Correlation analysis means examining whether two variables are related and how they change together.

It will help investigate relationships such as:

- Delivery distance and rejection rate.
- Partner earnings and order acceptance.
- Order volume and delivery time.
- Partner availability and rejection rate.
- Restaurant waiting time and delivery duration.

For example, if rejection rates increase with delivery distance, I would investigate whether payment, traffic, delivery duration or restaurant waiting time also contributes to the pattern.

Correlation alone does not establish causation. Other influencing factors must be investigated before reaching a conclusion.

### 5.4 Root-Cause Analysis

Root-cause analysis means investigating the underlying reasons behind a problem rather than just identifying its symptoms.

For example, if Zone A has a 30% rejection rate, possible causes could include:

- Insufficient available delivery partners.
- Low compensation for longer-distance orders.
- High partner workload.
- Long restaurant waiting times.
- Inefficient order allocation.
- Incorrect or delayed partner availability updates.

I would investigate these possibilities using operational data, system records, partner surveys and interviews.

The objective is to identify the actual reasons behind the rejection rate rather than assume that one factor is responsible.

### 5.5 Pilot Analysis

Pilot analysis means testing a proposed solution on a small scale before implementing it across the business.

One proposed solution is introducing an additional distance-based incentive for longer deliveries.

A small group of delivery partners in Zone A could participate in a one-week pilot.

The pilot would measure:

- Order rejection rate.
- Average delivery time.
- Partner earnings per hour.
- Incentive cost.
- Cost per completed order.
- Profit per completed order.
- Total operating profit.

The results would be compared against the same zone's performance before the pilot, using equivalent time periods.

Where possible, another zone without the incentive could also be used as a comparison group.

The pilot would be considered operationally successful if rejection rates and delivery performance improve. However, financial performance must also be evaluated.

If total profit increases but profit per completed order decreases, I would investigate whether the incentive structure needs modification.

Possible adjustments include changing the incentive amount or the distance threshold.

The revised approach could then be tested again before wider implementation.

---

## 6. Business Questions the Analysis Should Answer

The analysis should answer the following questions before a final recommendation is made.

### 6.1 Does Zone A have enough delivery partners to handle peak-hour demand?

Information required:

- Total registered partners in Zone A.
- Number of available, busy and offline partners per hour.
- Scheduled shifts and actual login/logout times.
- Orders received per hour.
- Orders per available partner per hour.

This will help determine whether the issue is insufficient partner capacity, shift scheduling or availability during peak hours.

### 6.2 Why are delivery partners rejecting orders, particularly longer-distance orders?

Information required:

- Rejection rate by delivery distance, grouped into 2 km intervals.
- Orders completed per partner per hour.
- Partner earnings per hour.
- Payment per order and per kilometre.
- Average delivery duration.
- Restaurant waiting time.
- Partner feedback through surveys and interviews.

This will help determine whether distance, compensation, workload or other factors contribute to order rejection.

### 6.3 Are restaurant preparation delays contributing to longer delivery times?

Information required:

- Order placement timestamp.
- Food preparation and ready timestamps, where available.
- Partner arrival time.
- Food pickup time.
- Restaurant order volume per hour.
- Partner feedback and restaurant manager feedback.

This will help identify whether delays occur during preparation or while partners wait for completed orders.

### 6.4 Is the delivery allocation system assigning orders efficiently?

Information required:

- Number of eligible and available partners nearby.
- Partner locations at the time of assignment.
- Distance between partners and restaurants.
- Partner status and current workload.
- Allocation rules.
- Assignment timestamps.
- System delays and assignment history.

This will help determine whether the allocation system is following its rules and whether available partners are being selected appropriately.

### 6.5 Is the proposed distance-based incentive financially sustainable?

Information required:

- Rejection rate before and during the pilot.
- Partner earnings per hour.
- Incentive cost.
- Cost per completed order.
- Profit per completed order.
- Total operating profit.
- Number of completed orders.

This will help determine whether the incentive improves order acceptance and operational performance without making the business financially unsustainable.

---

## 7. Expected Outcome

The analysis should provide a clearer understanding of the reasons behind increased delivery times and order rejections.

It should also help determine whether the current delivery partner capacity is being used effectively, whether the allocation process needs improvement and whether a distance-based incentive can improve order acceptance.

Recommendations will be based on operational data, stakeholder feedback and pilot results rather than assumptions.

The final objective is to improve delivery performance while maintaining partner satisfaction and financial sustainability.
