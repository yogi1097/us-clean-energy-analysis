# U.S. Electricity Generation and Clean Energy Planning

**Central Michigan University · BIS 582 · Team Project**

![Tableau](https://img.shields.io/badge/Tableau-Data%20Visualization-E97627?style=flat)
![Analytics](https://img.shields.io/badge/Analytics-Scenario%20Analysis-0078D4)
![Period](https://img.shields.io/badge/Period-2001--2024-2E8B57)

An interactive Tableau project examining how U.S. electricity
generation has evolved alongside population growth and how
future population changes could affect clean electricity requirements.

**[Explore the Interactive Tableau Story](https://public.tableau.com/app/profile/yogesh.kumar5522/viz/Global_Clean_Energy_Analysis/U_S_CleanElectricityPlanningStory)** | [Download Tableau Workbook](workbook/US_Clean_Energy_Analysis.twbx)

![Dashboard Overview](screenshots/dashboard-overview.png)

## Business Problem

As population grows and electricity generation shifts toward cleaner
sources, energy planners need to understand how much additional clean
electricity may be required to meet future targets.

This project investigates four questions.

- Has electricity generation kept pace with population growth?
- How has the electricity generation mix changed?
- Which sources contribute most to clean electricity generation?
- How would population growth affect clean electricity requirements?

## Key Findings

| Metric | Result |
|---|---:|
| Population growth | +19.3% |
| Total electricity generation growth | +17.7% |
| Electricity generation per resident | −1.4% |
| Clean electricity generation per resident | +46.7% |
| Fossil electricity generation per resident | −20.2% |

The results show that electricity generation per resident remained
relatively stable between 2001 and 2024, while the underlying generation
mix shifted substantially toward cleaner sources.

## Analysis and Visualizations

### 1. Electricity Generation per Resident

Electricity generation per resident declined slightly from 13.08 MWh
in 2001 to 12.90 MWh in 2024. Population growth slightly outpaced
electricity generation growth over this period.

![Electricity Generation per Resident](screenshots/electricity-per-resident.png)

### 2. Clean vs. Fossil Electricity Generation

Clean electricity generation per resident increased by 46.7%,
while fossil electricity generation per resident declined by 20.2%.

![Clean vs Fossil Generation](screenshots/clean-vs-fossil.png)

### 3. Clean Energy Sources

Nuclear power was the largest contributor to U.S. clean electricity
generation in 2024. The visualization compares the contributions
of individual clean energy sources.

![Clean Energy Sources](screenshots/clean-energy-sources.png)

### 4. Population Growth and Clean Energy Planning

An interactive Tableau parameter allows users to adjust the target
clean electricity share and evaluate different population growth
scenarios.

At a 50% clean electricity target, the model produces the following
results.

| Population Scenario | Additional Clean Generation Required per Resident |
|---|---:|
| Population unchanged | 1.05 MWh |
| Population growth of 5% | 1.31 MWh |
| Population growth of 10% | 1.54 MWh |

![Population Growth Scenarios](screenshots/population-growth-scenarios.png)

The model assumes electricity generation per resident and baseline
total clean electricity output remain at 2024 levels. These scenarios
illustrate hypothetical planning requirements.

## Data Sources

| Dataset | Purpose |
|---|---|
| Electricity generation dataset | Historical clean and fossil electricity generation by source |
| [World Bank Population Data](https://data.worldbank.org/indicator/SP.POP.TOTL?locations=US) | Annual U.S. population estimates |

**Analysis period:** 2001–2024

## Methodology

- Integrated electricity generation and population datasets.
- Filtered records to the United States.
- Standardized generation measures for per-resident comparisons.
- Indexed population and electricity generation using 2001 as the base year.
- Compared historical trends across clean and fossil energy sources.
- Developed parameter-driven population growth scenarios.
- Presented findings through an interactive Tableau dashboard and story.

## Tools and Techniques

| Category | Tools and Techniques |
|---|---|
| Visualization | Tableau |
| Data Integration | Multiple data connections |
| Data Analysis | Calculated fields, growth rates and indexed comparisons |
| Scenario Modeling | Parameters and hypothetical population growth |
| Data Storytelling | Interactive dashboards and story points |

## Planning Implications

- Population growth increases the clean electricity generation
  required to achieve a fixed clean energy target.
- Per-resident analysis helps distinguish changes in electricity
  generation from changes driven by population growth.
- Scenario analysis helps planners evaluate alternative clean
  electricity targets before making investment decisions.

## Limitations

The analysis focuses on historical electricity generation and
population trends. The scenarios do not account for future changes
in electricity consumption patterns, generation costs, energy
storage, policy changes or technological developments.

## Repository Contents

| Resource | Description |
|---|---|
| [Tableau Workbook](workbook/US_Clean_Energy_Analysis.twbx) | Packaged Tableau workbook |
| [Screenshots](screenshots/) | Dashboard and story visualizations |
| [Interactive Tableau Story](https://public.tableau.com/app/profile/yogesh.kumar5522/viz/Global_Clean_Energy_Analysis/U_S_CleanElectricityPlanningStory) | Publicly accessible interactive analysis |

## Academic Project

Developed collaboratively as part of BIS 582 at Central Michigan
University, focusing on data visualization, analytical reasoning
and evidence-based decision-making.
