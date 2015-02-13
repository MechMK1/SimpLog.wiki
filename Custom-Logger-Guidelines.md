## Guidelines for Custom Loggers
### Guideline 1 - Use `Write()` to log
By having one central method in your code to handle writing the log, your code is less prone to error.

### Guideline 2 - Listen to `ShouldLog()` and `MinimumLogLevel`
It is expected behaviour that any logger should only take action if the given log level is equal or higher than the `MinimumLogLevel` property. The `ShouldLog()` method is a shortcut to checking if any action should be taken. An example:
```C#
protected internal override void Write(string message, LogLevel level){
    if (this.ShouldLog(level))
    {
        this._write(message, level);
    }
}
```

### Guideline 3 - Helpers should call `Write()`
Even though they can be overridden, the helper methods `Debug()`, `Info()`, `Warn()`, `Error()` and `Fatal()` should call `Write()` with their respective LogLevel.