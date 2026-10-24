# Timers

## Time events

In `System\Timers.lua`:

| Function | Called when |
|---|---|
| `onTimerProcessSecond()` | Every second. |
| `onTimerProcessMinute()` | When a new minute starts. |
| `onTimerProcessHour()` | When a new hour starts. |
| `onTimerProcessDayChange()` | When a new day starts (00:00). |

## Script timers

Unit: seconds. Creating a timer with an existing name replaces the old one. An error in one timer does not affect the others. Timers are cleared when LuaAPI is reloaded.

| Function | Description |
|---|---|
| `Timer.Create(seconds, name, function() ... end)` | Runs once after `seconds`. |
| `Timer.CreateRepeating(seconds, name, function() ... end)` | Repeats every `seconds`. |
| `Timer.RepeatNTimes(seconds, name, times, function(n) ... end)` | Repeats `times` times, `n` = 1..times. |
| `Timer.Remove(name)` | Removes the timer. |
| `Timer.Exists(name)` | `true` if the timer still exists. |
| `Timer.GetRemaining(name)` | Seconds left. |

```lua
-- 10 second countdown
Timer.RepeatNTimes(1, "Countdown", 10, function(n)
    Message.SendAll(0, "The event starts in " .. (11 - n) .. " seconds")
end)
```

---
Next: [Safety and languages](LuaAPI-Safety-and-Languages)
