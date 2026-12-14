# Business Analysis Findings and Recommendations

## 1. Key Findings

The analysis of the 20-order sample identified several patterns that may be contributing to order rejections.
The original business problem involved increasing delivery times from 15 to 23 minutes and rejection rates from 10% to 30%, while the number of available delivery partners remained unchanged. This analysis explores possible contributing factors using a smaller simulated dataset.

### Zone Comparison
- Zone A recorded a 40% rejection rate.
- Zone B recorded a 20% rejection rate.
- Average delivery times were similar across both zones.

This suggests that Zone A requires further investigation to understand its higher rejection rate.

### Peak vs Off-Peak
- All 6 rejections occurred during peak hours.
- Peak-hour rejection rate was 46.15%.
- Off-peak rejection rate was 0%.

Peak-hour demand and partner availability should be investigated further.

### Distance and Partner Earnings
- Rejection rates increased across the longer-distance categories.
- 50% of orders above 6 km were rejected, although this category contained only 2 orders.
- Three rejections were recorded as distance-related and three as low earnings.
- Completed orders received the same base payment of ₹35, regardless of distance.


This indicates that distance and partner earnings may be contributing factors. However, further investigation is needed before identifying them as root causes.

## 2. Root Cause Investigation

Before implementing changes, the following areas should be investigated:

- Partner availability during peak hours.
- Partner working hours and shift patterns.
- Order allocation rules and partner locations.
- Distance between partners, restaurants and customers.
- Partner earnings in relation to delivery distance and time.
- Restaurant preparation and order handover time.

## 3. Recommendations

### Distance-Based Incentive Pilot

Test a distance-based incentive structure to evaluate whether additional compensation for longer-distance orders reduces rejection rates.

The pilot should begin with a small group of delivery partners in Zone A.
Different incentive amounts should be tested to identify an effective balance between reducing order rejections, improving partner earnings and controlling additional operating costs.

### Peak-Hour Operations

Investigate partner availability and order demand during peak hours before introducing any changes to working schedules or availability requirements.

### Order Allocation

Review whether orders are being assigned to suitable and available partners based on location, distance and existing allocation rules.

### Restaurant Preparation

Investigate restaurant preparation time and handover delays to identify whether they contribute to longer delivery times.

## 4. Pilot Evaluation

The pilot should be evaluated using the following metrics:

| Metric | Purpose |
|---|---|
| Rejection rate | Measure whether fewer orders are rejected |
| Average delivery time | Measure operational improvement |
| Completed orders | Measure delivery completion |
| Partner earnings per hour | Evaluate partner benefit |
| Cost per completed order | Measure additional operating cost |
| Profit per completed order | Evaluate unit profitability |
| Overall profit | Evaluate total business impact |


A reduction in rejection rates alone does not establish pilot success. Operational improvements must be evaluated alongside financial outcomes.

If operational performance improves and overall profit increases, the pilot can be considered successful, even if profit per completed order decreases slightly.
Both profit per completed order and overall profit should be compared before and after the pilot. This helps determine whether the increase in completed orders justifies the additional incentive expenditure.

Further optimisation should be considered where opportunities exist, without compromising fair partner compensation.

## 5. Scaling the Solution

A successful pilot in Zone A should not automatically be implemented in Zone B.

Each zone has its own operational conditions. A separate analysis should be conducted to understand its order volume, delivery distances, partner availability and rejection patterns.

The incentive structure should only be introduced in another zone if the findings support it.

## 6. Data Limitations

This analysis uses a simulated dataset containing 20 order offers. The sample is useful for demonstrating the analytical approach but is not sufficient to establish actual business root causes or predict the impact of a proposed solution.

Real operational data and a controlled pilot would be required before making implementation decisions.

## 7. Business Analyst Conclusion

The analysis suggests that order distance, partner earnings and peak-hour operations may be contributing to order rejections. However, the available data is insufficient to confirm the root causes.

The next step is to investigate operational data, validate assumptions with stakeholders and conduct a controlled pilot. Any solution should improve delivery performance while maintaining fair partner compensation and business profitability.
