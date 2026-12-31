# SolventLoop

SolventLoop examines how much external energy a vacuum distillation column could save while recovering N-methyl-2-pyrrolidone (NMP) from water. I used DWSIM flowsheets and MATLAB checks to compare a conventional column, feed preheating, and four-stage mechanical vapour recompression (MVR).

| Engineering question | Result on the stated basis |
| --- | --- |
| What did feed preheating save after allowing for exchanger losses? | The corrected nominal case used 2.51% less reboiler duty per kilogram of recovered NMP. It assumed a 2 kPa pressure drop on each exchanger side and 0.5 kW of heat loss. |
| Did the preheating result survive changes in the feed and exchanger performance? | Sixteen matched comparisons passed the study criteria. The lowest calculated exchanger temperature approach was 14.33 K across these comparisons. |
| How much energy did MVR displace? | For 16 deterministic scenarios, external heat plus electricity, counted equally in kWh, fell 70.55–73.99% against the corresponding same-column passive case. |
| Would that justify a retrofit? | Against the same-column passive case, the illustrative USD 500,000 installation had an NPV of about −USD 332,098. The capital break-even point was approximately USD 235,756. |

The passive case uses a 1,000 kg/h feed at 40 wt% NMP. The original idealised screen covered 18 matched pairs. The corrected comparison includes exchanger losses. The MVR economics depend on the reference case, utility prices and assumed capital cost.

This was a self-directed, AI-assisted computational study. High-temperature fluid properties, equipment quotes and plant measurements would be needed for an installation decision.

## Retrofit decision

![Capital cost decision chart. Break-even at USD 235,756. The assumed USD 500,000 installation falls in the negative-NPV region.](figures/retrofit-decision.png)

Against the same-column passive case, the assumed installation costs **about USD 264,244 more** than the model can justify. Its estimated net present value (NPV) is **−USD 332,098**. The gap between the two capital costs and the discounted NPV are different quantities. The threshold depends on the study’s utility prices and cash-flow assumptions. [MVR technical review](reports/mvr-technical-review.pdf)

## Languages and engineering tools

| Language or tool | Contribution |
| --- | --- |
| DWSIM | Simulated the vacuum distillation column, feed preheating and vapour recompression flowsheets. |
| MATLAB | Compared heat and electricity demand across cases and plotted the retrofit economics against the assumed capital cost. |

## Engineering reports and technical reviews

| Study | Engineering report | Technical review |
| --- | --- | --- |
| Vacuum distillation and feed preheating | [Simulation report](reports/passive-engineering-report.pdf) | [Passive heat-recovery review](reports/passive-technical-review.pdf) |
| Four-stage vapour recompression | [Intensified engineering report](reports/mvr-engineering-report.pdf) | [MVR technical review](reports/mvr-technical-review.pdf) |

These reports document the original studies. The corrected results above include pressure loss and heat loss for the passive exchanger. The MVR comparison depends on the selected reference and the relative value of heat and electricity.

## Flowsheet and thermal analysis

![Native DWSIM flowsheet for the selected vapour recompression configuration.](figures/dwsim-flowsheet.png)

Native DWSIM flowsheet for the selected vapour recompression configuration.

![Composite curves and the grand composite curve show the heating and cooling temperature levels.](figures/heat-integration.png)

Composite curves and the grand composite curve show the heating and cooling temperature levels.

![Heat-capacity comparison for two property options across 110 distinct experimental states. This checks the property model.](figures/heat-capacity.svg)

Heat-capacity comparison for two property options across 110 distinct experimental states. This checks the property model.

![MATLAB comparison of heat and electricity demand across the modeled configurations.](figures/energy-carriers.png)

MATLAB comparison of heat and electricity demand across the modeled configurations.

![MATLAB retrofit economics screen. The assumed capital cost and choice of reference affect the investment decision.](figures/economic-threshold.png)

MATLAB retrofit economics screen. The assumed capital cost and choice of reference affect the investment decision.

[View the SolventLoop Intensified technical poster](figures/technical-poster.png)

For access to my working files or permission to reuse my original materials, [Contact me on LinkedIn](https://www.linkedin.com/in/rohith-s-ragavan/). Published research is available under the terms stated by its publisher.
