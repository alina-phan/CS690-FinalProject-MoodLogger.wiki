### Deployment Instructions 📦 

**Pre-requisites**:

* [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

* Git (to clone the repository)

**Steps**:
1. Clone the repository:
```
git clone https://github.com/alina-phan/CS690-Emma-Wellness-Tracker.git
cd CS690-Emma-Wellness-Tracker
```
2. Build the project
```
dotnet build
``` 
3. Run the application:
```
dotnet run
```

### Main Features 🗂️ 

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

* Log key activities such as:
* * Exercise
* * Screen time
* * Skipping a workout

* The system may allow multiple entries in a session.

Sample Prompt:
```
Enter today's main activity (type 'done' to finish):
```

