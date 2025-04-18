# CS690 Final Project: A Day in the Life of Jake

## Scenario Overview
### Morning
Jake starts his day with a protein shake before heading to the gym. While working out, he wonders if his current diet supports his goal of building muscle. "Am I getting enough protein daily?" he asks himself, unsure of the answer.

### Late Morning
After his workout, Jake visits the grocery store to pick up ingredients for meal prep. He realizes he forgot his list at home and can’t remember all the items he needs. "I keep buying things I don’t use and forgetting things I need," he mutters.

### Lunch
Over lunch, Jake watches a fitness vlog that highlights the importance of balancing macronutrients in meals. Inspired, he decides to create a weekly meal plan but feels overwhelmed by the idea of calculating calories and macros for every meal.

### Afternoon
Later, Jake sits down to research recipes that fit his fitness goals. He bookmarks a few but quickly loses track of which recipes meet his calorie and macro targets. "If I could organize these recipes and track my intake, this would be so much easier," he thinks.

### Evening
At the end of the day, Jake reflects on his fitness journey and realizes he’s been inconsistent with his nutrition. "If I had a tool to plan my meals, track my macros, and generate grocery lists, I’d stay on track," he resolves.

## Business Requirements
Create software that helps Jake stay on track with his fitness and nutrition goals by tracking meals, workouts, and generating grocery lists.

## Use Cases
### UC1: Log Meals
The user shall be able to log meals and track nutritional information such as calories and macros (protein, carbs, fat).

### UC2: Generate Meal Plan
The system shall generate a personalized weekly meal plan based on user preferences, goals, and nutritional requirements.

### UC3: Generate Grocery List
The system shall generate a grocery shopping list based on the weekly meal plan.

## Requirements
### UC1: Log Meals
- [UC1-FR1: The user shall enter meal preferences](../../issues/1)
- [UC1-FR2: The user shall log meals](../../issues/2)
- [UC1-FR3: The system shall calculate total calories and macros](../../issues/3)
- [UC1-NFR1: The system shall be easy to use and guide the user step-by-step](../../issues/4)

### UC2: Generate Meal Plan
- [UC2-FR1: The system shall generate a weekly meal plan](../../issues/5)
- [UC2-NFR1: The system should respond within 2 seconds when generating a meal plan](../../issues/6)

### UC3: Generate Grocery List
- [UC3-FR1: The system shall generate a grocery list based on meal plan](../../issues/7)

## Constraints
- The system should run on .NET 8 as a console application.
