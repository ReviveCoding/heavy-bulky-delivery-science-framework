# A paired design for heavy and bulky delivery planning

Technical report · heavy-bulky-delivery-science-framework

This design specifies an offline comparison of route and staffing plans for bulky deliveries. A forecast error becomes operationally relevant when it changes a vehicle assignment, leaves a job without a qualified crew or pushes service beyond a promised window. The study would measure these consequences on the same demand realizations for both policies.

## Planning problem

Index delivery jobs by $j$, vehicles by $v$ and planning days by $t$. At the dispatch cutoff, freeze the known order book, demand forecast, vehicle capacities, crew availability and travel estimates. Record which service durations and handling requirements come from observation and which are scenario assumptions.

For each feasible job assignment, account for load, crew size, travel, on-site service and time windows. Unassigned work must remain visible. A proposed daily cost is $C_t=c_h H_t+c_o O_t+c_l L_t+c_u U_t$, with scheduled labor hours, overtime hours, late jobs and unserved jobs measured separately. Set the four unit costs before comparing policies. Report the components even when costs are uncertain.

## Proposed comparisons

| Replay | Keep fixed | Vary | Diagnostic |
| --- | --- | --- | --- |
| Forecast | Routing and staffing rule | Demand estimates | Cost attributable to forecast choice |
| Capacity | Forecast and demand draw | Crew and vehicle limits | Binding constraints |
| Service stress | Planned routes | Handling and travel times | Late and unserved work |

Use earlier days to select the baseline. Reserve later days for paired replay. For each day, subtract candidate cost from baseline cost and retain zero or negative savings. Resample days in blocks if demand or backlog persists. Publish uncovered jobs by route and handling class so that a cheap plan cannot appear successful by dropping difficult work.

## Evidence needed before estimation

This repository contains a design only. It supplies no fitted model, service-time sample, executable solver or measured effect. A reproducible study would need dated inputs, scenario seeds, both frozen policies, feasibility logs and per-day outcomes. The separate implemented benchmark linked in the project documentation has its own assumptions and results.

## Source record

- [Project documentation at 0b5d836c7](https://github.com/ReviveCoding/heavy-bulky-delivery-science-framework/blob/0b5d836c735d5d7a588aec6ec3467d1288fc6bc1/README.md)
