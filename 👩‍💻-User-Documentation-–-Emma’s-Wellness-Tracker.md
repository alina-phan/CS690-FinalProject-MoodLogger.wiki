Welcome to **Emma’s Wellness Tracker**, a console-based application designed to help users track their daily mood, sleep patterns, activities, food intake, and the weather’s influence on emotional well-being. This guide walks you through the application's features and how to use them effectively.

## 🖥️ System Requirements
You have two options:
1. Download Prebuilt Binaries (Recommended)
- No .NET SDK installation required.
- Simply download and run from [GitHub Releases](https://github.com/alina-phan/CS690-FinalProject-MoodLogger/releases).

2. Build from Source
- Install [.NET 9 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/9.0).
- Terminal or Console environment (PowerShell, Bash, etc.)
- Git (to clone the repository)


## Running The Application 🚀
Option 1: Download Prebuilt
- [Follow the Deployment Guide](https://github.com/alina-phan/CS690-FinalProject-MoodLogger/wiki/%F0%9F%9A%80-Deployment-Guide-%E2%80%93-Emma's-Wellness-Tracker) to download and run MoodLogger.exe (Windows) or MoodLogger (Mac).
Option 2: Build from Source
```
git clone https://github.com/alina-phan/CS690-FinalProject-MoodLogger.git
cd CS690-FinalProject-MoodLogger/MoodLoggerProject
dotnet build
dotnet run --project MoodLogger.csproj
```


# Navigation Guide 🧭
After launching, you'll be greeted with a clean menu.
- Arrow keys: Move between options
- Enter: Select


# Main Features 🗂️ 

When you launch the app, you'll be guided through a menu to select different actions.

**1. Mood Logging**

* Select the Mood Logging option.

* You'll be asked to rate your current mood (e.g., from 1 to 5).

* Your response will be saved with the current date and time.

Sample Prompt:
```
How are you feeling today? (1 = bad, 5 = great):
```

**2. Sleep Logging**

* Input how many hours you slept the night before.

* The app will store the entry for pattern analysis.

Sample Prompt:
```
How many hours did you sleep last night?
```
**3. Activity Logging**

Log key activities such as:
* Exercise

* Screen time

* Skipping a workout


The system may allow multiple entries in a session.

Sample Prompt:
```
Enter today's main activity (type 'done' to finish):
```

**4. Food Logging**

* Record your meals/snacks to understand how food influences your mood.
* You can log items like "salad", "junk food", or "coffee".

Sample Prompt:
```
What did you eat today? (type 'done' to finish):
```
**5. Weather Logging**
Log current weather conditions to correlate with mood.
* Select current weather conditions (e.g., sunny, cloudy, rainy).

* This helps link external conditions to emotional changes.

Sample Prompt:
```
What is the weather like today?
1. Sunny
2. Cloudy
3. Rainy
4. Snowy
```


# View Wellness Trends 📊 

This feature summarizes the data you've entered. You'll see trends like:

* Mood changes over the week

* Sleep averages

* Common weather patterns affecting mood

Data is pulled from logs and displayed in a readable format.



# Data Storage 💾 
* All entries are saved to text files located in the `logs.json` file.

* You can manually view or back up these logs.

* Data is persistent between sessions.



# Tips for Best Use 💡

* Use the app daily for consistent tracking.

* Try to enter data at the same time each day (e.g., evening).

* If you skip a day, no problem! Just pick it up again the next time.


# Troubleshooting 🛠 
*  App won’t run? Make sure you have the correct **.NET SDK** installed:
```
dotnet --version
```
* Accidental Input? No problem. Just restart the app and re-log that day.
