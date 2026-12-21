# Fuel Cost Calculator

A lightweight, responsive fuel cost calculator built with plain HTML, CSS and JavaScript. It works in a browser without a framework, build step, external library or API.

## Features

- Calculate estimated fuel required, total trip cost and cost per kilometre.
- Supports petrol, diesel and CNG with the correct units (L or kg).
- Updates results as you edit the inputs.
- Mobile-friendly layout and Indian Rupee formatting.
- Reset to sample values.

## Use locally

1. Download or clone this repository.
2. Open `index.html` in any modern browser.
3. Enter your trip distance, vehicle mileage and local fuel price.

## Publish with GitHub Pages

1. Open the repository's **Settings**.
2. Select **Pages** in the sidebar.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then save.
5. After GitHub Pages finishes publishing, open the URL shown in the Pages settings. It will typically be `https://shubhamsinghal06.github.io/fuel-cost-calculator/`.

## Calculation

```
Fuel required = Trip distance ÷ Vehicle mileage
Trip cost     = Fuel required × Fuel price
Cost per km   = Trip cost ÷ Trip distance
```

For petrol and diesel, mileage is entered in km/L and price in ₹/L. For CNG, mileage is entered in km/kg and price in ₹/kg.

## Notes

Results are estimates based on the values entered. Traffic, driving style, vehicle condition, route and load can affect actual fuel consumption.
