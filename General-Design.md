Welcome to the glow-rewards-estimator wiki!

# General design:

## Information entered by the user about a farm:
- Location 
- Capacity
- Glow join date
- End date for rewards
- Dilution rate (how fast new farms are added)

## Data extracted from input:
- Location -> avg_peak_sun_hours_per_day, carbon_credits_per_kwh, electricity_price
- Capacity -> protocol_fee

## Data obtained from Glow:
- Average carbon credits produced by a Glow farm in a given week
- Average protocol fee per farm
- Weekly farm count -> Best fit linear function (use in dilution rate - multiply slope by n)

## Output:

Counters:
- Total USDC rewards
- Total Glow rewards
- Total value of electricity prduced

Charts:
- Farm count over time
- USDC rewards over time
- Glow token rewards over time
- Dollar value of electricity produced over time


