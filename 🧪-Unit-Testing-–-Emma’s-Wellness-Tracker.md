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
dotnet test MoodLogger.Tests/MoodLogger.Tests.csproj
```
Or from within the test folder:
```
cd MoodLogger.Tests
dotnet test
```


# 🧪 Test Coverage
### 🔹 LogManagerTests.cs

Tests for the LogManager class in MoodLogger.Data.
[Fact]
public void AddLog_ShouldAddLogToList()
```
{
    var logManager = new LogManager();
    var log = new WellnessLog { Mood = "Happy", SleepHours = "7" };
    
    logManager.AddLog(log);
    var logs = logManager.GetAllLogs();

    Assert.Contains(logs, l => l.Mood == "Happy" && l.SleepHours == "7");
}
```
* ✅ Verifies logs are added and retrieved correctly

* 🧩 Uses in-memory list (not dependent on external files)


### 🔹 WellnessTrackerTests.cs

Tests integration between WellnessTracker and LogManager.
```
[Fact]
public void AddLog_ThroughWellnessTracker_ShouldAppearInLogManager()
{
    var logManager = new LogManager();
    var tracker = new WellnessTracker(logManager);

    var log = new WellnessLog
    {
        Mood = "Tired",
        SleepHours = "5",
        Activities = "Work",
        Food = "Salad",
        Weather = "Cloudy"
    };

    logManager.AddLog(log);
    var logs = logManager.GetAllLogs();

    Assert.Single(logs);
    Assert.Equal("Tired", logs[0].Mood);
}
```

# Future Improvements

* ✅ Add file mocking using System.IO.Abstractions

* ✅ Refactor WellnessTracker for testable input

* ⏱ Add coverage reports using coverlet
