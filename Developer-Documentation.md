# App Developer Documentation

This guide is for contributors and maintainers of the project.

---

## Project Structure

| File / Folder | Purpose |
|---------------|---------|
| `JakeFitnessApp/` | Main application code |
| `AppController.cs` | Handles all menu and input/output logic |
| `Meal.cs` | Contains Meal class and available meal list |
| `MealPlan.cs` | Stores the generated plan and grocery list logic |
| `UserPreferences.cs` | Stores calorie, protein, carb, fat targets |
| `Program.cs` | Application entry point (calls AppController) |
| `JakeFitnessApp.Tests/` | Unit test project using xUnit |

---

## How to Run Tests

From the root directory:

```bash
cd JakeFitnessApp.Tests
dotnet test
```

Tests cover `Meal`, `MealPlan`, and `UserPreferences` functionality.  
You can expand tests for additional features or validation logic.

---

## Adding a New Feature

To add a feature like “Water Tracking”:

1. Create a new class: `WaterTracker.cs`
2. Add necessary fields, methods, and logic
3. Add a new menu item in `AppController.cs`
4. Update the `DisplayMenu()` and `MainMenu()` methods
5. Write unit tests for the new logic in the test project

---

## Development Notes

- Use `.NET 8` for all builds and testing.
- Stick to clean naming, one class per file.
- Each feature is modular and tied into the main loop via `AppController.cs`.

---

## Release Notes and Versioning

- Tag new versions as `vX.Y.Z` (e.g., `v3.0.0`)
- Attach the zipped `JakeFitnessApp/` folder to GitHub releases
- Update the User and Developer documentation with new features

---

## Best Practices

- Validate all user input (integers only, no null/blank).
- Print confirmation messages after every major action.
- Keep the meal list easy to update — see `AvailableMeals` in `Meal.cs`.

---

Contributors are welcome! Keep the app light, modular, and console-driven.
