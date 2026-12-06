# Food Delivery Operations – Requirements Analysis

## 1. Project Overview

### Background

A food delivery company has been experiencing delays in its delivery operations. Average delivery time has increased from 15 to 23 minutes, while order volumes and average delivery distances have also gone up.

At the same time, more delivery partners are rejecting orders and customer cancellations have increased.

The company needs to understand why this is happening and what changes could improve delivery performance.

### Problem Statement

Average delivery time has increased from 15 to 23 minutes. During the same period, order volumes and delivery distances have increased, while delivery partner rejections and customer cancellations have also gone up.

There are several possible reasons for this decline in performance, including increased workload, limited partner availability and longer delivery distances.

I also want to investigate whether the current payment structure is contributing to higher rejection rates. If partners are travelling longer distances without additional compensation, this could influence their willingness to accept orders.

These are initial assumptions that need to be investigated using operational data and feedback from delivery partners.

### Project Objectives

The main objectives are to:

- Bring average delivery time down from 23 to 18 minutes.
- Reduce the order rejection rate from 30% to 15%.
- Identify the reasons behind order cancellations.
- Explore a distance-based incentive structure to improve delivery partner earnings.
- Check whether the proposed changes are financially sustainable for the company.

### Scope of Analysis

The project will focus on:

- Order volume by zone and time of day.
- Delivery partner availability and workload.
- Delivery distance and rejection rates.
- Current delivery partner payment structure.
- Order acceptance and cancellation patterns.
- Delivery time and cost per completed order.

---

## 2. Business Requirements

These are the outcomes the company wants to achieve through this project.

| ID | Requirement | Proposed Target |
|---|---|---|
| BR-01 | Reduce average delivery time | 23 minutes to 18 minutes |
| BR-02 | Reduce order rejection rate | 30% to 15% |
| BR-03 | Reduce order cancellations | Establish a target after analysing the current cancellation rate |
| BR-04 | Improve delivery partner earnings | Increase average earnings per completed delivery |
| BR-05 | Maintain profitability | Evaluate the additional incentive cost against profit per completed order |

The targets above are proposed for the case study. They will need to be validated using actual business data.

---

## 3. Functional Requirements

These requirements describe what the system should allow the operations team to do.

### FR-01: Track Delivery Partner Availability

The system should track whether delivery partners are available, busy or offline. The system should also record the time of each status change to support historical availability analysis.

The Operations Manager should be able to see this information for each delivery zone. Partner status should update whenever there is a change, rather than relying only on hourly updates.

### FR-02: Monitor Orders by Zone

The system should track the number of incoming, accepted and rejected orders in each delivery zone. The system should also track the number of orders assigned to each delivery partner per hour to help identify workload imbalances.

This will help the Operations Manager identify areas where order demand is higher than the available delivery capacity.

### FR-03: Track Delivery Performance

The system should record important delivery details, including:

- Order assignment time.
- Order acceptance time.
- Delivery completion time.
- Distance travelled for each order.
- Whether an order was rejected or cancelled.

This information will help identify where delays are occurring.

### FR-04: Calculate Distance-Based Incentives

The system should calculate additional delivery partner payments based on approved distance-based incentive rules.

The incentive amount and distance thresholds should be configurable by authorised users.

### FR-05: Generate Operational Reports

The system should provide reports showing:

- Delivery partner availability by zone.
- Incoming, accepted and rejected orders.
- Average delivery time.
- Cancellation and rejection rates.
- Delivery costs and incentive payments.

The Operations Manager should be able to compare these figures across zones and time periods.

---

## 4. Non-Functional Requirements

These requirements focus on how the system should perform and who should be allowed to use it.

### NFR-01: Reliability and Scalability

The dashboard should continue working properly when multiple authorised employees access it at the same time.

It should also be able to handle an increase in users and data without crashing or becoming significantly slower.

### NFR-02: Data Security

Not every employee should have access to all delivery partner information.

Access should depend on the employee's role:

- Operations Managers should be able to view partner availability and delivery performance.
- Finance employees should be able to access relevant payment and incentive information.
- Delivery partners should only be able to view their own assignments and earnings.

Personal and payment information should not be available to employees who do not need it for their work.

### NFR-03: Dashboard Update Time

When a delivery partner's status changes, the dashboard should reflect the update within 3 seconds.

---

## 5. Acceptance Criteria

These conditions will be used to check whether the requirements have been implemented correctly.

### AC-01: Delivery Partner Availability

- The Operations Manager should be able to view available, busy and offline partners in each delivery zone.
- The dashboard should reflect changes in partner activity status.
- The displayed status should match the information recorded in the system.
- Status changes should appear on the dashboard within 3 seconds.
- The system must record the date and time whenever a partner's status changes.

### AC-02: Order Monitoring

- Incoming orders should be visible by delivery zone.
- Accepted and rejected orders should be shown separately.
- The Operations Manager should be able to compare order activity across zones.
- The Operations Manager must be able to view the number of orders assigned to each delivery partner per hour.

### AC-03: Delivery Performance

- The system should record order assignment and completion times.
- Delivery distance should be recorded for each order.
- Rejected and cancelled orders should be identifiable in the reports.

### AC-04: Incentive Calculation

- The system should calculate additional payments using the approved incentive rules.
- The incentive amount should appear in the delivery partner's payment record.
- Authorised users should be able to review the calculation.

---

## 6. Success Metrics

The following metrics will help determine whether the proposed changes have improved the business.

| Metric | Current Figure | Target / Evaluation |
|---|---:|---|
| Average delivery time | 23 minutes | 18 minutes |
| Order rejection rate | 30% | 15% |
| Cancellation rate | Not available | Reduction against baseline |
| Average earnings per completed delivery | Not available | Improvement against baseline |
| Cost per completed order | ₹35 (simulated) | Evaluate after incentives |
| Delivery partner availability | Not available | Improvement during peak hours |
| Profit per completed order | Not available | Monitor for financial sustainability |

### How the Incentive Pilot Will Be Evaluated

I would recommend testing the distance-based incentive structure in selected delivery zones before introducing it across the company.

The results should be compared with the performance of those zones before the pilot and, where possible, with similar zones that are not using the new incentive structure.

The main things to monitor are:

1. Has the rejection rate decreased?
2. Are more delivery partners available during busy hours?
3. Have cancellation rates improved?
4. Has average delivery time decreased?
5. Are delivery partners earning more per completed delivery?
6. Has the additional incentive cost affected the company's profit per order?

An improvement in rejection and cancellation rates would indicate operational progress. However, if profit per order decreases, I would not recommend abandoning the incentive structure immediately.

Instead, I would review the payment model. For example, incentives could be adjusted for longer-distance deliveries or introduced only during peak hours in zones experiencing shortages.

The aim would be to retain the operational improvements while making the incentive structure more financially viable.

---

## 7. Assumptions and Limitations

### Assumptions

- Longer delivery distances may be one of the reasons behind increased order rejection.
- Increased order volumes may be putting additional pressure on delivery partners.
- Compensation may influence a partner's decision to accept or reject an order.
- Delivery partner availability differs across zones and time periods.
- The company can provide sufficient historical delivery and payment data to investigate these factors.

### Limitations

- All figures used in this case study are simulated and do not represent actual company records.
- A higher rejection rate for longer-distance orders does not automatically prove that distance is the cause.
- Actual delivery partner earnings and company profitability cannot be calculated without detailed financial information.
- Restaurant preparation time and customer behaviour may also contribute to delivery delays.
- Proposed targets will need to be reviewed once actual data is available.

---

## 8. Expected Outcome

By the end of this analysis, the company should have a clearer understanding of where delivery operations are falling behind and what factors may be contributing to the problem.

The findings will help determine whether delivery partner availability, workload, distance or compensation needs to be addressed first.

The proposed incentive structure will be tested before wider implementation. Its success will depend not just on reducing rejection rates and delivery times, but also on whether the company can afford to maintain the improvements.
