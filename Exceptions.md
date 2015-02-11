## Do Loggers throw Exceptions?
The short answer: They can, but not all do.  
The long answer: The `FileLogger` class does re-throw an `IOException` when it is unable to write to the file. I thought about the pro's and con's of throwing vs. failing silently and considered throwing was the better option.

1. I believe the developer wants to know when writing a log does not work. Not being able to write a log could have multiple reasons:
  * No write permissions for the log file
  * No connection to a database
  * Full Disk
  * Etc.

  So I figured the developers should be able to react, even if that just means displaying that no log could be written.

2. Failing silently can be a cause of many problems. In my opinion, logging frameworks should be designed to communicate with the developer, give them information and not hide it from them.

## How to surpress exceptions?
One could simply write an extension class for any given logger which fails silently. Here's an example for the `FileLogger`:
```C#
public class SilentFileLogger : FileLogger
{
    public SilentFileLogger(string path) : base(path, Encoding.UTF8){}
    public SilentFileLogger(string path, Encoding encoding) : base(path, encoding){}
		
    protected override void Write(string message, LogLevel level)
    {
        try
        {
            base.Write(message, level);
        }
        catch (IOException)
        {
            //Don't do anything
        }
    }
}
```
Note that the `SilentFileLogger` does only suppress `IOException`s. All others are thrown normally.

## Why is there no parameter to change Exception behaviour?
[Microsofts Guidelines for Exceptions](https://msdn.microsoft.com/en-us/library/ms229030(v=vs.110).aspx) state that:

> ✗ DO NOT have public members that can either throw or not based on some option.

While of course a logger is different than other pieces of software, there is some truth in that. Developers should rely that their catch-block is always executed when an operation fails, or that an operation never throws an exception if it does not succeed.  
I believe using `FileLogger` and `SilentFileLogger` respectively, this behaviour is much more predictable than having a `throwOnError` option, which can be modified in various places.

## How to disable logging in production code?

The easiest way would be to use preprocessor directives in another extension class:
```C#
public class DebugFileLogger : FileLogger
{
    public DebugFileLogger(string path) : base(path, Encoding.UTF8){}
    public DebugFileLogger(string path, Encoding encoding) : base(path, encoding){}

    #if DEBUG
    protected override void Write(string message, LogLevel level)
    {
        base.Write(message, level);
    }
    #else
    protected override void Write(string message, LogLevel level)
    {
        //Do nothing
    }
    #endif
}
```

Since a Debug-build will have DEBUG set, it'll simply write as usual. Otherwise, `DebugFileLogger.Write()` will override `FileLogger.Write()` with an empty body and therefore not log anything.