This page documents the structure, setup, and purpose of unit testing in the MoodLogger project.

# ✅ Purpose of Testing

Unit tests ensure that the application's data management, logging flow, and user tracking logic work correctly and remain reliable during future development.

# 📁 Test Project Structure

The test suite is located in the MoodLogger.Tests/ folder and covers core logic from the main application.
```
MoodLogger.Tests/
├── LogManagerTests.cs
├── WellnessTrackerTests.cs
├── MoodLogger.Tests.csproj
└── UnitTest1.cs (can be removed or reused)
```
# 🔧 Setup Instructions
**1. Add Project Reference**
The test project references the main application code:
```
dotnet add MoodLogger.Tests/MoodLogger.Tests.csproj reference MoodLoggerProject/MoodLogger/MoodLogger.csproj
```
**2. Add Testing Framework**
If not already installed, add xUnit:
```
dotnet add MoodLogger.Tests package xunit
dotnet add MoodLogger.Tests package xunit.runner.visualstudio
```
**3. Run Tests**
From the root:
```
dotnet test MoodLoggerProject.sln
```
Or from within the test folder:
```
cd MoodLogger.Tests
dotnet test
```

# 🧪 Test Coverage Summary
### 🔹 LogManagerTests.cs

Tests for the LogManager class that handles reading and writing logs to file.


```
[Fact]
public void AddLog_ShouldAddLogToList()
{
    var log = new WellnessLog
    {
        Mood = "Happy",
        SleepHours = "8",
        Activities = "Walk",
        Food = "Salad",
        Weather = "Sunny"
    };

    var manager = new LogManager("test-logs.json");
    manager.AddLog(log);
    var logs = manager.GetAllLogs();

    Assert.Single(logs);
    Assert.Equal("Happy", logs[0].Mood);
}

```
* ✅ Uses a test-only file (test-logs.json)
* ✅ Automatically deletes test files after each test
* ✅ Prevents corruption of real user data


### 🔹 WellnessTrackerTests.cs

Tests integration between WellnessTracker and LogManager.
```
[Fact]
public void AddLog_ThroughWellnessTracker_ShouldAppearInLogManager()
{
    var logManager = new LogManager("test-logs.json");
    var tracker = new WellnessTracker(logManager);

    var log = new WellnessLog
    {
        Mood = "Tired",
        SleepHours = "5",
        Activities = "Work",
        Food = "Salad",
        Weather = "Cloudy"
    };

    tracker.AddLog(log);
    var logs = logManager.GetAllLogs();

    Assert.Single(logs);
    Assert.Equal("Tired", logs[0].Mood);
}
```

# ✅ Continuous Integration (CI)
GitHub Actions runs all tests automatically on every push to main.
CI Badge:
![.NET Tests](https://github.com/alina-phan/CS690-FinalProject-MoodLogger/actions/workflows/dotnet-test.yml/badge.svg?refresh=1)

.github/workflows/dotnet-test.yml
```
- name: Run tests
  run: dotnet test MoodLoggerProject.sln --no-build
```

# Future Improvements

⏱ Add test coverage reports (e.g., [coverlet](https://github.com/coverlet-coverage/coverlet))

✅ Fully isolate test data (no real file collisions)

💡 Expand tests for UserInput, ConsoleUI, and error cases

🔍 Introduce mocking framework for console I/O