# Feature Specification: Production Order Electricity Cost Impact Check

**Feature Branch**: `001-order-power-check`  
**Created**: 2026-02-25  
**Status**: Draft  
**Input**: User description: "下午三點我要趕大出的那張單，電費會爆嗎？"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Check Order Electricity Impact (Priority: P1)

A production planner selects a specific large production order and a target start time (e.g., 3:00 PM), then asks the system whether running that order at that time will cause the electricity bill to exceed acceptable cost thresholds.

**Why this priority**: This is the core value proposition of the feature — giving planners instant feedback on cost impact before committing to a schedule. Without this, users have no way to assess risk.

**Independent Test**: Can be fully tested by selecting any order and a time slot, then verifying that the system returns a clear cost impact assessment (safe / at-risk / will exceed threshold), delivering actionable insight with zero infrastructure beyond the estimation engine.

**Acceptance Scenarios**:

1. **Given** the planner has selected a production order and entered 3:00 PM as the scheduled start time, **When** they request a cost impact check, **Then** the system displays an estimated electricity cost increase and a clear status (e.g., "Within budget", "Approaching limit", or "Will exceed limit").
2. **Given** a large order whose equipment demand would push peak power draw above the threshold, **When** the check runs at a peak-tariff hour (e.g., 3 PM on a weekday), **Then** the system flags the result as "Will exceed limit" with an estimated overage amount.
3. **Given** a small order that does not significantly increase power draw, **When** the check runs at any time, **Then** the system returns a "Within budget" status.

---

### User Story 2 - Suggest Safer Time Slots (Priority: P2)

After receiving a "Will exceed limit" warning, the planner wants the system to suggest alternative time windows within the same day (or the next few days) where running the same order would result in acceptable electricity costs.

**Why this priority**: Knowing the cost will spike is only half the problem — planners need actionable alternatives to reschedule without trial and error.

**Independent Test**: Can be fully tested by triggering a cost-exceed scenario and verifying the system returns at least one alternative time slot with a projected cost within budget.

**Acceptance Scenarios**:

1. **Given** a cost impact check has returned "Will exceed limit", **When** the planner requests alternative time suggestions, **Then** the system presents up to 3 alternative time windows with a projected cost for each.
2. **Given** no off-peak windows exist in the same day due to continuous production load, **When** alternatives are requested, **Then** the system notifies the planner that no same-day alternatives are available and suggests the next available window.

---

### User Story 3 - Configure Electricity Cost Thresholds (Priority: P3)

A production manager configures daily and monthly electricity cost limits so the system knows what "exceeding the limit" means for the plant.

**Why this priority**: The threshold is what makes the check meaningful. Without configurable limits, the system cannot determine "safe" vs "risky" and only defaults apply for all plants.

**Independent Test**: Can be fully tested by setting a threshold, running a cost check against a known order, and confirming the status label reflects the new threshold correctly.

**Acceptance Scenarios**:

1. **Given** the manager accesses threshold settings, **When** they set a daily electricity cost limit, **Then** subsequent cost impact checks use that limit to determine the status label.
2. **Given** the threshold is updated, **When** previously "safe" orders are re-checked, **Then** their status updates to reflect the new threshold.

---

### Edge Cases

- What happens when the electricity tariff schedule is unavailable or outdated?
- How does the system handle orders with variable equipment usage (e.g., partial runs or multi-stage processes)?
- What if two large orders are already scheduled in the same time window — does the check account for cumulative load?
- What if the planner enters a past time for the same day?
- What happens when the order has no associated equipment or power consumption data?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST allow users to select a production order and a target start time, then request an electricity cost impact assessment.
- **FR-002**: System MUST calculate the estimated electricity cost impact based on the order's power consumption profile and the applicable time-of-use tariff at the specified time.
- **FR-003**: System MUST compare the estimated cost impact against the configured threshold and return a clearly labeled status: "Within budget", "Approaching limit" (within 10% of threshold), or "Will exceed limit".
- **FR-004**: System MUST display the estimated cost increase (in currency) alongside the status result.
- **FR-005**: System MUST account for already-scheduled production loads in the same time window when calculating cumulative power demand.
- **FR-006**: System MUST provide up to 3 alternative time slot suggestions when the result is "Will exceed limit", each with a projected cost.
- **FR-007**: Authorized managers MUST be able to configure daily and monthly electricity cost thresholds per facility.
- **FR-008**: System MUST use the current electricity tariff schedule (including peak, off-peak, and super-peak rates) when calculating cost estimates.
- **FR-009**: System MUST display a clear warning when an order lacks power consumption data, rather than silently producing incorrect estimates.
- **FR-010**: System MUST [NEEDS CLARIFICATION: Should cost estimates separately break out demand charges (peak kW fees) from energy charges (kWh), or present a single combined cost figure?]

### Key Entities *(include if feature involves data)*

- **Production Order**: A work order specifying which equipment will run, for how long, and the associated power consumption profile (total energy draw and peak power demand).
- **Time Slot**: A specific date and time window proposed for running the order, used as the input for cost calculation.
- **Electricity Tariff Schedule**: The applicable rate structure defining peak, off-peak, and super-peak pricing periods throughout the day and week.
- **Electricity Budget Threshold**: A configured daily or monthly cost limit used to evaluate whether a planned run is within acceptable range.
- **Cost Impact Assessment**: The output of the check — includes estimated cost increase, status label, and optional alternative time slot suggestions.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Planners can complete a full cost impact check for any order and time slot in under 30 seconds from initiating the request.
- **SC-002**: The system correctly identifies "Will exceed limit" scenarios with at least 90% accuracy compared to actual billed electricity costs, validated over a 30-day period.
- **SC-003**: At least 80% of planners report that the feature reduces the time spent manually estimating electricity cost risk per order, measured via post-adoption survey.
- **SC-004**: Month-end electricity bill overruns caused by unplanned peak-time production runs decrease by at least 50% within 3 months of feature adoption.
- **SC-005**: Alternative time slot suggestions are surfaced within 5 seconds of the user requesting them.

## Assumptions

- The production environment operates under an electricity tariff that includes distinct peak and off-peak pricing periods, making time-of-scheduling decisions financially significant.
- Each production order already has associated equipment and estimated power draw data available in the system.
- 3:00 PM is a peak-tariff hour in the target market, making electricity cost spikes a real operational risk for planners.
- "大出" (large/rush order) refers to an order with significantly higher equipment utilization than typical runs, not merely a high output-volume order.
- A single facility-level threshold is sufficient for the initial version; per-department thresholds are out of scope.
- Historical electricity bills are accessible for validating estimation accuracy during the 30-day evaluation period.
