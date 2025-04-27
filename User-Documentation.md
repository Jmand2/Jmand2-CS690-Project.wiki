
---

**Title**: `User Documentation`

```markdown
# User Documentation

## 1. Launching the Application

After running the application (`dotnet run`), you will see:

```
Welcome to Jake's Fitness App!
Tip: Set your preferences first to generate plans correctly.

Menu:
1. Set Preferences
2. Log a Meal
3. Generate Weekly Meal Plan
4. Generate Grocery List
5. Exit
Enter your choice:
```

Type the number corresponding to your choice.

---

## 2. Setting Your Preferences

Choose **Option 1** from the menu to set your daily nutrition goals.

You will be prompted to enter:

- Target daily calories (e.g., `2000`)
- Target daily protein in grams (e.g., `150`)
- Target daily carbs in grams (e.g., `200`)
- Target daily fat in grams (e.g., `70`)

Example interaction:

```
Enter target daily calories: 2000
Enter target daily protein (g): 150
Enter target daily carbs (g): 200
Enter target daily fat (g): 70
Preferences set successfully!
```

Preferences must be set before generating a meal plan.

---

## 3. Logging a Meal

Choose **Option 2** to log a meal.

The app will display:

```
Available Meals:
1. Protein Shake (Calories: 200, Protein: 25g, Carbs: 10g, Fat: 5g)
2. Chicken Salad (Calories: 400, Protein: 30g, Carbs: 20g, Fat: 15g)
3. Oatmeal (Calories: 300, Protein: 10g, Carbs: 50g, Fat: 5g)
4. Grilled Salmon (Calories: 500, Protein: 35g, Carbs: 10g, Fat: 30g)
Enter the number of the meal to log:
```

Type the number corresponding to the meal.

Example:

```
2
Meal logged successfully!
```

You can log multiple meals if desired.

---

## 4. Generating a Weekly Meal Plan

Choose **Option 3** to generate a 7-day meal plan.

Example output:

```
Day 1:
- Oatmeal
- Chicken Salad
- Protein Shake

Day 2:
- Grilled Salmon
- Oatmeal
- Protein Shake

...
```

Each day includes three meals based on your calorie targets.

Make sure you set your preferences before using this option.

---

## 5. Generating a Grocery List

Choose **Option 4** after generating a meal plan.

The app will display:

```
Grocery List:
- Oats: 4 unit(s)
- Milk: 6 unit(s)
- Chicken Breast: 3 unit(s)
- Lettuce: 3 unit(s)
- Tomato: 3 unit(s)
- Salmon: 2 unit(s)
- Broccoli: 2 unit(s)
- Olive Oil: 2 unit(s)
```

The grocery list sums and deduplicates all ingredients from your meal plan.

---

## 6. Exiting the Application

Choose **Option 5** to exit the application.

```
Goodbye!
```

Application will close cleanly.

---

## Tips for Best Results

- Always **set your preferences first** before trying to generate meal plans or grocery lists.
- Enter **whole numbers only** for all nutrition targets.
- If invalid input is entered, the app will prompt you to correct it.
- You can log as many meals as you like before creating a plan.
