# 🖥️ UI Design – Emma's Wellness Tracker (Console App)
This application uses a simple text-based console interface, designed for clarity and ease of use. Below
---
## 🧭 Main Menu
```
🌿 Welcome to Emma's Wellness Tracker 🌿
1. Record a new log
2. View all past logs
3. Exit
```
---
## 📝 Record Daily Log – Input Prompts
When the user selects option 1, the following prompts appear:
```
How do you feel today? ➤ [user types mood]
How many hours did you sleep last night? ➤ [user types number]
Any notable activities today? ➤ [user types activities]
What did you eat today? ➤ [user types food]
What was the weather like? ➤ [user types weather]
```
System then confirms:
```
✅  Your wellness log has been recorded!
```
---
## 📊 View Past Logs – Output Example
When the user selects option 2:
```
📅 3/31/2025
😌 Mood: Tired
🛌 Sleep: 6 hours
🏃 Activities: Stayed up late watching movie
🍽️ Food: Fast food
⛅ Weather: Rainy
-------------------------------------
```
---
## 🧠 Design Notes
- Input validation will be basic (non-empty fields)
- Navigation returns to main menu after each task
- Logs persist across sessions via JSON file
✅ This UI is based entirely in C# .NET 8 using `Console.ReadLine()` and `Console.WriteLine()`