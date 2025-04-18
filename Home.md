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
### UC1: Create Workout Plans
The user shall be able to input their availability and goals to generate a weekly workout plan.

### UC2: Provide Workout Schedules
The system shall display a personalized workout schedule to the user.

### UC3: Track Workouts
The user shall log completed workouts and track progress over time.

### UC4: Track Macros and Nutrition
The system shall allow the user to input meals and track macros (protein, carbs, fat).

### UC5: Generate Grocery List
The system shall generate a grocery list based on the meal plan for the week.

## Requirements
### UC1: Create Workout Plans
- [UC1-FR1: The user shall enter availability]
- [UC1-FR2: The user shall choose workout goals]
- [UC1-FR3: The system shall generate a weekly workout plan]
- [UC1-NFR1: The system shall be easy to use and guide the user step-by-step]
- [UC1-NFR2: The system should respond within 2 seconds when generating a workout plan]

### UC2: Provide Workout Schedules
- [UC2-FR1: The system shall display a personalized workout schedule]
- [UC2-NFR1: The system should respond within 2 seconds when generating a workout plan]

### UC3: Track Workouts
- [UC3-FR1: The user shall log completed workouts]

### UC4: Track Macros and Nutrition
- [UC4-FR1: The user shall input meals]

### UC5: Generate Grocery List
- [UC5-FR1: The system shall generate a grocery list based on the meal plan

## Constraints
- The system should run on .NET 8 as a console application.
