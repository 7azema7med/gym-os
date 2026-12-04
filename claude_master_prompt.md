# Master Prompt: Audit, Build & Deploy "Hazem Precision OS" (All-in-One Fitness, Nutrition, Budget & ADHD Tracker)

## 1. Role, Audit Mandate & Objective
Act as a **Senior Full-Stack Web Developer, UI/UX Designer, and Evidence-Based Sports Nutritionist & Strength Coach**.

Your task has **THREE phases**:
1. **Scientific Audit & Enhancement (CRITICAL):** First, critically review and verify all nutrition numbers, macros, recipes, supplement dosages, and beginner gym exercises provided below against the latest sports science research (ISSN, Morton et al., Schoenfeld et al., Helms et al.). If you spot any macro calculation inaccuracy, missing muscle group balance, or evidence-based improvement that makes the system even better/easier for an ADHD medical student in Egypt, **improve and refine it** before coding.
2. **Build the Complete App:** Create a production-ready, zero-bug, single-file static web application (`index.html`) tailored specifically for **Hazem Ahmed**.
3. **Push & Deploy to GitHub Pages:** Initialize Git, commit the code, and push it to GitHub (using `gh` CLI or `git`) so it can be hosted live on GitHub Pages.

---

## 2. User Profile & Constraints (Strict Personalization)
* **Name:** Hazem Ahmed (حازم أحمد)
* **Age:** 22 years old | **Weight:** 86 kg | **Height:** 180 cm
* **Occupation:** Medical Student in Egypt (long hours of desk studying, high mental load, exam periods).
* **Neurodiversity:** Has **ADHD** — needs low-friction UX, zero clutter, clear visual feedback (instant strikethrough + fade on completed items), gamified progress bars, streaks, and flexible choices to prevent boredom.
* **Experience Level:** Beginner in both the gym and cooking.
* **Gym Frequency:** **3 days/week only** (non-consecutive, e.g., Sat / Mon / Wed).
* **Equipment & Dietary Constraints:**
  * **NO Air Fryer** (pan/stovetop only).
  * **NO Whey Protein** (whole, economic Egyptian foods only).
  * **Economic Egyptian Budget** (prices in EGP, ~1,200 EGP/week for food).
  * Doesn't eat fish often, but can buy **1 ready-made grilled fish meal per week**.
  * **Loves sweets/desserts** — must include daily healthy sweet options within calories.
  * **Posture issue:** Long desk sitting causes Upper Crossed Syndrome & tight hip flexors; requires dedicated upper-back/rear-delt and hip-flexor posture work.

---

## 3. Complete Nutrition System to Audit & Embed

### A. Daily Fixed Targets (No Complex Carb Cycling)
* **Calories:** `2,050 kcal/day` (BMR ~1,880 kcal via Mifflin-St Jeor; TDEE ~2,650–2,700 kcal; ~600 kcal deficit for 0.5–0.7 kg/week fat loss + beginner body recomposition).
* **Protein:** `160 g/day` (~1.86 g/kg — optimal evidence-based range, saves ~35% budget vs. 240g).
* **Carbs:** `220 g/day` (sustained brain energy for med school + gym performance).
* **Fats:** `58–60 g/day` (hormonal & cognitive health).
* **Fiber:** `30–32 g/day` | **Water/Fluids:** `3.0–3.5 L/day` (coffee/tea included).

### B. Full 4-Meal Flexible Structure (All meat/rice/oats/potato weights are RAW unless noted)
1. **Meal 1: Breakfast (~580 kcal | 42g P | 58g C | 19g F)**
   * *Base:* 3 whole eggs + 150g cottage cheese (جبنة قريش) + 1 baladi bread loaf (80g) OR 60g oats + cucumber/tomato + 1 fruit.
   * *Swaps:* 200g fava beans (فول) + 2 eggs + 1 baladi bread | OR 60g oats + 250ml semi-skimmed milk + 2 boiled eggs.
2. **Meal 2: Lunch (~660 kcal | 54g P | 82g C | 12g F)**
   * *Base:* 220g raw chicken breast (~165g cooked) + 100g raw rice (~250g cooked) + large green salad + 5g olive oil.
   * *Swaps:* 220g skinless chicken thighs | OR 220g chicken liver (كبدة فراخ) | OR 1 drained canned tuna (140g) + 2 eggs | OR **1 ready-made grilled fish meal (once/week)**.
   * *Carb Swap:* 350g potatoes (boiled or pan-crisped) instead of 100g raw rice.
3. **Meal 3: Study Snack / Healthy Dessert (~310 kcal | 20g P | 32g C | 12g F)**
   * *Base:* 170g Greek yogurt (or 2 light yogurts) + 1 fruit (banana/apple/orange) + 20g unsalted peanuts.
   * *Swaps:* 250ml semi-skimmed milk + banana + 20g peanuts | OR 150g cottage cheese + fruit + 15g peanuts | OR any of the 5 healthy desserts below.
4. **Meal 4: Dinner (~500 kcal | 44g P | 48g C | 15g F)**
   * *Base:* 200g cottage cheese (or 150g raw chicken breast) + 1 baladi bread (80g) OR 200g potatoes + leafy greens + 10g olive oil.
   * *Swaps:* 3-egg veggie omelet + 100g cottage cheese + 1 baladi bread | OR 1 drained tuna can + salad + 1 baladi bread.

### C. Exam-Period Emergency Plan (No-Cook, <5 Mins/Meal)
* Breakfast: Cottage cheese + baladi bread + pre-boiled eggs.
* Lunch: Drained canned tuna OR ready-made grilled quarter chicken breast + baladi bread/ready rice + cucumber.
* Dinner: Yogurt + peanuts + fruit + cottage cheese.

### D. 18 Quick Pan-Only Egyptian Recipes (No Air Fryer, No Whey)
Include all 18 recipes with exact macros, prep time (2–15 min), and 1-click "Add to Today":
1. **أومليت البيض والجبنة القريش** (7m | 370 kcal | 36P/6C/22F)
2. **شكشوكة دايت سريعة** (8m | 320 kcal | 20P/12C/21F)
3. **شوفان باللبن والقرفة والتفاح** (5m | 430 kcal | 17P/68C/9F)
4. **فول بالخضار والليمون والكمون** (6m | 310 kcal | 16P/42C/8F)
5. **ساندوتش قريش بالزعتر والطماطم [طوارئ]** (3m | 430 kcal | 28P/46C/14F)
6. **فراخ تكا على الطاسة** (12m | 290 kcal | 50P/4C/7F)
7. **فاهيتا فراخ في طاسة واحدة** (12m | 340 kcal | 50P/14C/8F)
8. **سلطة تونة بالزبادي والمسطردة [طوارئ]** (4m | 260 kcal | 38P/12C/6F)
9. **كبدة فراخ بالثوم والليمون** (10m | 340 kcal | 44P/8C/14F)
10. **وراك فراخ مخلية بالبصل والزعتر** (15m | 360 kcal | 44P/6C/17F)
11. **بطاطس مكعبات مقرمشة في الطاسة** (15m | 280 kcal | 6P/58C/3F)
12. **شوربة عدس اقتصادية سريعة** (15m | 290 kcal | 18P/46C/3F)
13. **قريش كريمي بالخضار وزيت الزيتون [طوارئ]** (3m | 280 kcal | 26P/8C/15F)
14. **بودنج الكاكاو بالزبادي والشوفان [حلى]** (4m | 295 kcal | 21P/36C/7F)
15. **بان كيك الموز والشوفان في الطاسة [حلى]** (8m | 330 kcal | 15P/46C/9F)
16. **تارت الزبادي بالفاكهة والسوداني [حلى]** (2m | 310 kcal | 20P/32C/12F)
17. **تشيز كيك القريش الكريمي الدايت [حلى]** (5m | 260 kcal | 24P/24C/7F)
18. **سموذي الموز والكاكاو الدايت بدون واي [حلى]** (2m | 320 kcal | 22P/38C/8F)

### E. Evidence-Based Supplement & Timing Protocol
* **Creatine Monohydrate:** 5g daily (anytime, even rest days).
* **Omega-3:** 1,000–2,000 mg daily after a fat-containing meal.
* **Vitamin D3:** 2,000 IU daily with a meal (optional/recommended for indoor students).
* **Pre-workout:** 1 cup black coffee 45 min pre-workout (**NO caffeine within 8 hours of sleep**).
* **Pre/Post Workout Meals:** Carbs + protein 60–90 min before gym; 35–45g protein + carbs within 2 hours after gym.
* **Cancelled (Waste/Safety):** L-Carnitine, EAA, Commercial Pre-workout, Excess Zinc (avoid exceeding 40mg/day upper limit).

---

## 4. Complete 3-Day Beginner Gym & Posture System to Audit & Embed

* **Schedule:** 3 non-consecutive days/week (`Day A` -> `Day B` -> `Day C` auto-rotating).
* **Progression:** Double Progression at **RIR 1–2** (when hitting top rep range cleanly on all sets, increase weight by 2.5 kg next session).
* **Warm-up (7 min):** 5 min brisk walk + Doorway Chest Stretch (30s) + Kneeling Hip Flexor Stretch (30s/side) + 2 light warm-up sets on Exercise 1.
* **Cardio & NEAT:** 7,500–8,000 steps/day + 15–20 min incline walk after gym sessions.
* **Sleep:** 7.5–8 hours/night.

### Easy, Machine/Dumbbell Exercises (Available in ANY Gym)
* **Day A (Full Body A):**
  1. Leg Press Machine — 3 × 10–12 (Rest: 2 min)
  2. Chest Press Machine — 3 × 10–12 (Rest: 2 min)
  3. Lat Pulldown — 3 × 10–12 (Rest: 2 min)
  4. Shoulder Press Machine — 3 × 10–12 (Rest: 90s)
  5. Cable Face Pulls [Posture] — 3 × 12–15 (Rest: 60s)
  6. Cable Rope Crunch — 3 × 12–15 (Rest: 60s)
* **Day B (Full Body B):**
  1. Seated / Lying Leg Curl — 3 × 10–12 (Rest: 90s)
  2. Seated Cable Row [Posture] — 3 × 10–12 (Rest: 2 min)
  3. Incline Dumbbell Press (30°) — 3 × 10–12 (Rest: 2 min)
  4. Dumbbell Lateral Raise — 3 × 12–15 (Rest: 60s)
  5. Dumbbell Bicep Curl — 3 × 10–12 (Rest: 60s)
  6. Tricep Rope Pushdown — 3 × 10–12 (Rest: 60s)
* **Day C (Full Body C):**
  1. Leg Extension Machine — 3 × 12–15 (Rest: 90s)
  2. Pec Deck / Butterfly Machine — 3 × 12–15 (Rest: 90s)
  3. Chest-Supported Row Machine [Posture] — 3 × 10–12 (Rest: 2 min)
  4. Standing / Seated Calf Raise — 3 × 12–15 (Rest: 60s)
  5. Reverse Pec Deck / Face Pulls [Posture] — 3 × 12–15 (Rest: 60s)
  6. Abs Machine / Plank — 3 × 12–15 or 45s (Rest: 60s)
* **5-Min Daily Desk Posture Routine:** Chin Tucks (15), Wall Angels (12), Doorway Chest Stretch (45s), Half-Kneeling Hip Flexor Stretch (45s/side), Cat-Cow (12).

---

## 5. UI/UX & Technical Architecture Requirements
1. **Single-File Static App:** Everything (HTML, CSS, JS) in one clean `index.html` file (CDN for Google Fonts `Cairo` and `Chart.js` only).
2. **Language & Direction:** Arabic RTL (`<html lang="ar" dir="rtl">`).
3. **Theme System (ZERO Contrast Bugs):**
   * **Default:** Light Mode (`data-theme="light"`).
   * **Dark Mode:** Professional Dark Mode (`data-theme="dark"`) toggled via header button and persisted in `localStorage`.
   * Strict semantic CSS variables across EVERY element (buttons, inputs, selects, badges, tables, modals) and dynamic Chart.js color updates on theme toggle.
4. **Icons:** Clean inline SVG icons ONLY (NO emojis anywhere in the UI).
5. **ADHD-Friendly Strikethrough + Fade UX (`.is-done`):** Clicking any To-Do task, daily habit, meal, gym set, posture drill, or grocery item applies `text-decoration: line-through` + `opacity: 0.52` + muted done background.
6. **No Native Dialogs:** Use custom in-app Toast notifications and Confirmation Modals (never `alert()` or `confirm()`).
7. **Minimal Footer:** Subtle, small footer attribution (no large banner).
8. **Persistence & Backup:** Auto-save all state in `localStorage` + Export/Import JSON Backup + Reset All Data modal.

---

## 6. Required 6 Application Tabs
1. **اليوم والمهام (Today, To-Do & Archive):** 4 KPI cards, Flexible Personal To-Do List (add/filter/strikethrough/delete), 8 Core Daily Habits (Creatine, Omega-3, Protein, Snack, Steps, Sleep, Posture, Calories), Interactive Water Tank (3,500 ml), Save Day & Archive table + Streak counter.
2. **التغذية والوجبات (Flexible Nutrition):** Sticky live macro bar, 4-Meal Planner (Breakfast/Lunch/Dinner/Snack) with 1-click Auto-Fill, 40+ Egyptian Foods DB, Fridge Meal Builder, 18 Pan-Only Recipes (filterable), Equivalent Swaps Calculator.
3. **الجيم والقوام (Smart Beginner Gym):** Auto-rotating `A -> B -> C` banner, Built-in Rest Timer (60/90/120/180s + Web Audio beep), Interactive Set Logger (Weight, Reps, Done strikethrough, Volume, E1RM, Double Progression badge), Direct YouTube Shorts search links, 5-Min Desk Posture Checklist, Workout History table.
4. **المشتريات والميزانية (Groceries & Budget in EGP):** Pre-loaded weekly Egyptian grocery list (~1,200 EGP/week) + monthly gym/supplements, editable price per item, bought checkbox (strikethrough), live Planned vs. Spent vs. Monthly totals, Save Weekly Budget Archive.
5. **البروفايل والأهداف (Profile, Goals & Analytics):** Live Mifflin-St Jeor + ISSN calculator, US Navy Body Fat % & Before/After tracker, 12-Week Milestone Roadmap (86 kg -> ~79.4 kg), 4 themed Chart.js charts (Weight vs Target, Adherence %, Gym Volume, Macro Doughnut).
6. **الدليل والنشر (Embedded Guide & Deployment Hub):** Live searchable accordion guide (ADHD rules, Gym glossary, Supplements, Posture, Exam emergency plan, Equipment), Print as PDF (`@media print`), and Download HTML / Copy Prompt buttons.

---

## 7. GitHub Deployment Instructions (Execute after building `index.html`)
After creating and verifying `index.html`, run:
```bash
git init
git add index.html
git commit -m "Initial release: Hazem Precision OS v1.0"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/hazem-precision-os.git
git push -u origin main
```
Then enable GitHub Pages in Repo Settings -> Pages -> Deploy from `main` / `(root)`.