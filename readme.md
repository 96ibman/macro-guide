# Macro Guide

A responsive, client-side web application designed to calculate personalized daily macronutrient targets based on user-provided body metrics. This tool helps users transition from simply knowing their weight to understanding exactly what they need to eat to hit their fitness goals.

## Preview

<p align="center">
  <img src="preview.png" alt="Macro Guide Preview" width="600">
</p>

## Live Demo
**https://macro-guide.netlify.app**

## Features
* **Body Composition Analysis:** Estimates BMI, Body Fat %, and Lean Body Mass (LBM).
* **Metabolic Tracking:** Calculates BMR (Mifflin-St Jeor) and Maintenance Calories based on activity levels.
* **Goal-Oriented:** Supports "Cutting" and "Bulking" with adjustable caloric offsets.
* **Macro Breakdown:** Provides daily targets for Protein (based on LBM), Fats, and Carbohydrates.
* **Export as Image:** Uses `html2canvas` to allow users to save their results as a clean `.png` file for tracking progress.
* **Fully Responsive:** Designed to work perfectly on desktops, tablets, and mobile phones.

## The Science
The calculations within this tool are based on established nutritional formulas:
- **BMR:** Calculated using the **Mifflin-St Jeor** equation.
- **Body Fat:** Estimated using the **Deurenberg formula** (based on BMI, Age, and Gender).
- **Protein:** Optimized at **1.8g per kg of Lean Body Mass** to support muscle preservation.
- **Fats:** Set at a standard **25%** of total caloric intake for hormonal health.

For a step-by-step manual breakdown of these formulas, see [guide.md](guide.md).

## Built With
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![html2canvas](https://img.shields.io/badge/html2canvas-Image%20Export-4B5563?style=for-the-badge)

## How to Use
1.  Enter your **Age, Weight, and Height**.
2.  Select your **Activity Factor**.
3.  Choose your **Goal** (Cutting or Bulking) and set your preferred caloric adjustment (see [guide.md](guide.md) for more details).
4.  Click **Calculate My Metrics** to see your results.
5.  Use **Save Results as Image** to keep a snapshot of your current guide.

## Full Calculation Guide
If you want a full guide to calculate everything on your own (step by step), including formulas and alternative body-fat methods, check [guide.md](guide.md).

## License
This project is open source and available under the [MIT License](LICENSE).