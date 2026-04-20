# Urgency Messaging Strategy for Online Travel Booking
### A Data-Driven Framework to Drive Earlier Conversions Through Demand-Backed Scarcity Signals

Note - *Case study prepared as part of a Senior Data Analyst portfolio. Dataset: 49K hotel bookings across 5 cities, Aug–Dec 2016.*
`Agoda_Case_Study.pptx` - Full presentation with analysis, charts, and strategy recommendations

---

## Problem Statement

In online travel booking, delayed decision-making is a structural revenue problem. Analysis of **49,000 bookings across 5 cities** revealed that **34% of all bookings occur within 3 days of check-in** — not because users aren't browsing early, but because current urgency messaging fails to create credible, timely signals that convert intent into action.

The existing approach relies on generic, price-based urgency claims (e.g., *"Prices are rising!"*) that are factually incorrect. Average Daily Rate (ADR) actually **drops 27% in the 0–3 day booking window** compared to the 15–30 day window. Users who discover this pattern learn to wait — reinforcing the very last-minute concentration the platform is trying to reduce.

---

## Business Impact

The late-booking concentration creates a compounding revenue problem across multiple dimensions:

| Impact Area | Observation |
|-------------|-------------|
| ADR compression | 27% ADR drop for 0–3 day bookings vs. 15–30 day window |
| Inventory quality degradation | Average star rating of booked property falls 0.21 stars for last-minute bookers |
| Mid-tier inventory depletion | Premium demand surges 34% → 43% last-minute as deal-seekers exploit hotel discounting |
| Missed revenue | A conservative 10% shift of last-minute bookers to an earlier window represents **$10.5K in incremental revenue** per booking cycle |

Last-minute bookers settle for lower-rated properties at discounted rates, while high-value early-window inventory goes underutilised — compressing both revenue per booking and booking quality simultaneously.

---

## Analytical Approach

### 1. Booking Behaviour Analysis

Exploratory analysis of the booking dataset focused on four key dimensions:

- **Demand Seasonality:** Booking activity peaks in October–November, with a consistent 7-day weekly cycle. Weekdays drive ~19% more bookings than weekends, with Tuesday peaking at 15.4% of weekly volume. This weekly pattern provided the foundation for time-series modelling.

- **City Tier Segmentation:** Cities were segmented into three tiers based on median ADR — Premium ($192), Mid ($95), and Budget ($83). Budget-tier cities account for 46% of all bookings and drive a 106% last-minute volume spike, making them the primary target for urgency intervention. Premium cities show no such last-minute surge, indicating their users plan ahead and respond better to availability signals than price signals.

- **Pricing Sensitivity by Booking Window:** ADR declines as check-in approaches across all city tiers — Premium tier falls from $203 to $176, Budget from ~$94 to ~$83. This ADR gap is the data foundation for early-booking nudges: users who delay are leaving value on the table, and the platform is leaving revenue on the table.

- **Star Rating Dynamics:** Booking volume is concentrated in 3-star and 4-star properties. Mid-segment share shrinks 6% as check-in approaches while premium share grows — driven by hotel discounting that attracts deal-seekers and depletes quality inventory before late planners arrive.

---

### 2. Predictive Modelling — Demand Forecasting

A **SARIMAX model** was trained on historical check-in volume by city to forecast future demand. The model captures the observed 7-day seasonal cycle (confirmed via ACF spikes at lag 7 and lag 14) and provides forward-looking demand estimates at the city × date level.

Forecasted demand is classified into three tiers:

| Demand Level | Trigger Condition | Urgency Message |
|---|---|---|
| **High** | Forecasted check-in volume crosses high threshold | *"High demand alert. Rooms are filling up fast for this date."* |
| **Medium** | Moderate demand growth detected | *"Good availability now, but this date is getting popular."* |
| **Low** | Below average demand | *"Book now and skip the last-minute rush."* |

The forecast is anchored to **check-in date demand** (not booking date) to reflect actual market pressure on the specific dates a user is considering.

> **Note:** The SARIMAX model in this analysis is a proof-of-concept trained on 3 months of data across 5 cities. A production-grade model would require 12+ months of historical data per city to reliably capture seasonal patterns, holiday effects, and demand spikes.

---

### 3. Messaging Strategy

The strategy is built on three pillars — **Honesty, Personalization, and Dynamic Intensity** — replacing generic claims with demand-backed signals:

**Why price messaging was rejected:** ADR drops as check-in approaches. Messaging that claims "prices are rising" is factually incorrect and erodes user trust. The data-backed alternative is scarcity and demand signals.

**Message personalisation by segment:**

| City Tier | Star Rating | Booking Window | Message Type |
|---|---|---|---|
| Mid-Tier | Premium | 15–30 days | *"Projected high demand for your dates. Book today."* |
| Budget | Budget | 15–30 days | *"Top picked economy stay last month."* |
| Premium | Mid | 31–60 days | *"Early scarcity — signature rooms filling faster than usual."* |

**Funnel placement strategy:**
- **Search Results Page** — Awareness-level demand signal based on city and dates
- **Property Details Page** — High-intent scarcity signal, most credible placement for conversion
- **Proactive channels** — Email (triggered 14 days and 7 days before check-in for unbooked searches) and push notifications (triggered when demand forecast crosses a threshold tier)

---

## Experimentation Framework

### A/B Test Design

The updated messaging strategy is validated through a **randomised controlled experiment** using an independent sample, one-tailed t-test.

- **Randomisation unit:** Cookie ID (to ensure session consistency)  
- **Split:** 50% Control (existing generic messaging) / 50% Treatment (demand-signal messaging)
- **H₀:** New urgency messaging has no effect on the average booking window  
- **H₁:** New urgency messaging increases average booking window (shifts bookings earlier)

### Metric Framework

| Category | Metrics |
|---|---|
| **Primary** | Average Booking Window (days between booking date and check-in date) |
| **Secondary** | Net Revenue, Booking Volume, Failed Checkout Rate |
| **Guardrail** | Session Bounce Rate, Page Latency (<100ms), Notification Disablement Rate |

### Launch Recommendation Criteria

A positive launch recommendation requires all four conditions to be met:
1. Statistically significant lift in average booking window
2. Guardrail metrics neutral or positive
3. Practical significance confirmed (lift is business-meaningful, not just statistically detectable)
4. No degradation in specific user segments

---

## Phased Rollout Plan

| Phase | Focus |
|---|---|
| **Phase 1 — Model Calibration** | Validate SARIMAX forecasting accuracy on historical data; finalise the data pipeline connecting demand signals to the UI layer |
| **Phase 2 — Experimentation** | Deploy A/B test in a single pilot market with real-time guardrail monitoring (latency, bounce rate) |
| **Phase 3 — Global Rollout** | Scale the framework globally following experiment success; quantify booking window shift impact on last-minute inventory pressure and revenue |
| **Phase 4 — Creative Optimisation** | Test diverse UI formats (text-only, interactive badges, icons) to identify highest-performing message presentation |

---

## Key Takeaways

- Generic urgency messaging based on false price signals actively harms conversion by teaching users to distrust platform nudges and wait for actual last-minute discounts.
- Demand forecasting provides the only credible, data-backed foundation for scarcity signals that can influence earlier booking decisions.
- Message effectiveness is highly segment-dependent — premium city users respond to availability signals; budget city users respond to scarcity around low-price inventory; mid-tier users are the highest-leverage target for urgency-driven upgrade nudges.
- A controlled A/B test anchored to average booking window shift is the only rigorous way to isolate the causal impact of messaging changes from seasonal or confounding effects.

---

## Tech Stack

| Component          | Tool                    |
|--------------------|-------------------------|
| Data Analysis      | Python (pandas, numpy)  |
| Demand Forecasting | SARIMAX (statsmodels)   |
| Visualisation      | Plotly, Matplotlib      |
| Presentation       | PowerPoint              |


