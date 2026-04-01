# Macro Guide: Preparation and Calculation

### 1. Prepare Initial Data
Gather the following personal metrics:
* **Age**
* **Gender**
* **Weight (kg)**
* **Height (cm)**
* **Waist (cm)** (Optional; required for the U.S. Navy Body Fat formula)
* **Neck (cm)**  (Optional; required for the U.S. Navy Body Fat formula)

---

### 2. Body Mass Index (BMI)
To calculate BMI, follow these steps:
1. **Convert Height to meters:** (Height in cm / 100).
2. **Square the Height in meters:** (Height in m) * (Height in m).
3. **Plug into formula:** $$\frac{\text{weight(kg)}}{\text{height(m)}^2}$$

**Note:** A healthy BMI range is typically **18.5 - 25**.

---

### 3. Body Fat Percentage (BF%)

To calculate your estimated body fat, you can use several different methods depending on the data you have available. Choose the one that best fits your tools.

#### **A. BMI-Based Method (Deurenberg Formula)**
This is a quick estimation based on the statistical relationship between your BMI, age, and gender. It is the method currently used in the automated guide.
* **Formula (Men):** $$(1.20 \times \text{BMI}) + (0.23 \times \text{Age}) - 16.2$$
* **Formula (Women):** $$(1.20 \times \text{BMI}) + (0.23 \times \text{Age}) - 5.4$$

---

#### **B. U.S. Navy Method (Circumference)**
This method is generally considered more accurate for individuals with higher muscle mass because it uses physical dimensions rather than just weight. You will need a soft measuring tape (cm).



* **For Men:** $$495 / (1.0324 - 0.19077 \times \log_{10}(\text{waist} - \text{neck}) + 0.15456 \times \log_{10}(\text{height})) - 450$$
* **For Women:** (Requires hip measurement)
    $$495 / (1.29579 - 0.35004 \times \log_{10}(\text{waist} + \text{hip} - \text{neck}) + 0.22100 \times \log_{10}(\text{height})) - 450$$

---

#### **C. Skinfold Method (Jackson-Pollock)**
This requires a skinfold caliper to measure the thickness of subcutaneous fat at specific sites on the body.



* **3-Site Test (Men):** Chest, Abdomen, and Thigh.
* **3-Site Test (Women):** Triceps, Suprailiac (hip bone), and Thigh.
* **Note:** The sum of these measurements is used to find "Body Density," which is then converted to BF% using the **Siri** or **Brozek** formulas.

---

#### **D. Advanced Clinical Methods**
For the highest level of precision, you may seek professional testing:
* **DEXA Scan:** A dual-energy X-ray scan that differentiates bone, lean mass, and fat.
* **Hydrostatic Weighing:** Measuring body density through water displacement.
* **Bioelectrical Impedance (BIA):** Handheld or scale-based devices that measure the body's resistance to a small electrical current. Note that results can fluctuate based on hydration levels.

---

### 4. Fat-Free Mass / Lean Body Mass (LBM)
Calculate LBM based on your weight and body fat percentage:
$$\text{Weight(kg)} \times (1 - \frac{\text{BF(\%)}}{100})$$

---

### 5. Basal Metabolic Rate (BMR)
Calculate your BMR using available online tools or standard equations. Common examples include:
* **Mifflin-St Jeor**
* **Harris-Benedict**
* **Revised Harris-Benedict**
* **Katch-McArdle** (requires fat percentage)
* **Schofield**

**Tip:** Choose one consistent method or calculate an average across several.

---

### 6. Needed Calories (Maintenance)
To determine your maintenance calories, multiply your BMR by the activity factor that best describes your lifestyle:

| Category | Description | Factor |
| :--- | :--- | :--- |
| **Sedentary** | Little to no exercise, desk job | 1.2 |
| **Lightly Active** | Light exercise or sports 1–3 days a week | 1.375 |
| **Moderately Active** | Moderate exercise or sports 3–5 days a week | 1.55 |
| **Very Active** | Hard exercise or sports 6–7 days a week | 1.725 |
| **Extra Active** | Very hard exercise, physical job, or training twice a day | 1.9 |

**Caution:** Most people overestimate their activity level. It is often safer to start one "tier" lower than you think (e.g., if you believe you are "Moderately Active," start at "Lightly Active") to avoid over-calculating calories.

---

### 7. Adjusting for Your Goal
Consuming your "needed calories" will maintain your current weight. 
* **Bulking:** If you have a thin frame and want to gain muscle, add to your needed calories.
* **Cutting:** If you want to lose weight, subtract from your needed calories.

**Recommendations:**
* A common starting point is **+/- 300 kcal per day**.
* Depending on your specific goals, you may adjust by **500, 700, or even 1000 kcal per day**.
* Alternatively, start with a **300 kcal/day** deficit or surplus and adjust by **15-20 kcal/day** each week.

**How this relates to kg per week (rule of thumb):**
Use **~7700 kcal ≈ 1 kg** of body weight change.

* **300 kcal/day** → 2100 kcal/week → about **0.27 kg/week** (loss or gain)
* **500 kcal/day** → 3500 kcal/week → about **0.45 kg/week**
* **700 kcal/day** → 4900 kcal/week → about **0.64 kg/week**
* **1000 kcal/day** → 7000 kcal/week → about **0.91 kg/week**

**Practical target ranges:**
* **Cutting:** Aim for about **0.25-0.75 kg/week** loss for sustainability.
* **Bulking:** Aim for about **0.1-0.4 kg/week** gain to limit fat gain.

Track your average weekly weight and adjust calories gradually based on actual progress.

---

### 8. Needed Protein (Grams)
Calculate your daily protein target:
$$1.8 \times \text{LBM}$$
*The generally recommended range is **1.6g - 2.2g** per kg of LBM.*

---

### 9. Needed Fat (kcal)
Allocate 25% of your total calorie intake to healthy fats:
$$0.25 \times \text{Needed Calories}$$

---

### 10. Needed Carbs (kcal)
The remaining calories are allocated to carbohydrates:
$$\text{Adjusted Cals} - \text{Total kcal from protein and fat}$$

---

### 11. Conversion Reference: Grams to kcal
Use these values to convert between weight and energy:

| 1 Gram | Kcal |
| :--- | :--- |
| **Fat** | 9 |
| **Carbs** | 4 |
| **Protein** | 4 |

*\*Note: In the "Needed Carbs" section, remember to convert your Protein grams back to kcal (grams × 4) before subtracting from the total adjusted calories.*

---

**That's it!**
You now have your daily intake targets in grams for protein, fat, and carbs.