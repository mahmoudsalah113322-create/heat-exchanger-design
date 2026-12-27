# Heat Exchanger Design

A free web tool that designs shell-and-tube heat exchangers. Enter the data you have, and it calculates the size, selects the type, and checks the result against TEMA Class R and API 660.

**[Open the tool](https://mahmoudsalah113322-create.github.io/heat-exchanger-design/)**

![Screenshot of the tool](screenshot.png)

## What it does

- Solves the heat balance and fills in one missing flow or temperature
- Selects the TEMA type, shell, tubes, passes, baffles and nozzles, and explains why
- Draws the exchanger and the real tube layout
- Checks each result against its limit and shows the clause number where one applies
- Gives engineering recommendations and "what if" comparisons
- Shows every formula step by step, with help on each field
- Exports a data sheet as CSV
- Works in English and Arabic, in SI and US units

## How to use it

1. Open the link above, or download `index.html` and open it in any browser. It also works offline.
2. Choose the two fluids and enter flows, temperatures and pressures.
3. Leave unknown fields empty. The page calculates them or uses a typical value.
4. Read the design, the checks and the recommendations.

Your inputs stay in your own browser. Nothing is sent to a server.

## Methods

| Part | Method |
|---|---|
| Shell side | Bell-Delaware, compared with Kern |
| Tube side | Gnielinski (turbulent), Sieder-Tate (laminar) |
| Tubesheet | TEMA Class R, bending and shear |
| Shell and flanges | ASME VIII-1, preliminary |

## Limits

- Single-phase liquids and gases only. No condensing or boiling.
- The TEMA rules come from an early edition. Check them against the current one.
- Fluid properties, fouling and allowable stresses are typical values. Replace them with project data.
- Vibration is a first screening only.

**A qualified engineer must review any design before purchase or fabrication.**

TEMA, API and ASME are the owners of their standards. This project is independent and does not include the standards themselves.
