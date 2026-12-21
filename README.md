# Fuel Cost Calculator

A lightweight, responsive fuel cost calculator built with plain HTML, CSS and JavaScript. It works in a browser without a framework, build step, external library or API.

## Features

- One simple, generic calculator for any fuel type.
- Calculates fuel required, total trip cost and cost per kilometre.
- Updates results as you edit the inputs.
- Mobile-friendly layout and Indian Rupee formatting.
- Reset to sample values.

## Use locally

1. Download or clone this repository.
2. Open `index.html` in any modern browser.
3. Enter the trip distance, vehicle efficiency and fuel price.

Use consistent units: if vehicle efficiency is entered as kilometres per litre, enter the price per litre. For another fuel unit, enter kilometres per unit and the price per that same unit.

## Publish with GitHub Pages

1. Open the repository's **Settings**.
2. Select **Pages** in the sidebar.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then save.
5. After GitHub Pages finishes publishing, open the URL shown in the Pages settings. It will typically be `https://shubhamsinghal06.github.io/fuel-cost-calculator/`.

## Calculation

```
Fuel required = Trip distance ÷ Vehicle efficiency
Trip cost     = Fuel required × Fuel price
Cost per km   = Trip cost ÷ Trip distance
```

The mileage and price must use matching fuel units (for example, km/L with ₹/L).

## Notes

Results are estimates based on the values entered. Traffic, driving style, vehicle condition, route and load can affect actual fuel consumption.
