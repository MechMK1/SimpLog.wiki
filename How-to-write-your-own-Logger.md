# Basic Example - ConsoleLogger
Let's create a `ConsoleLogger` class as an example:
```C#
class ConsoleLogger : Logger
{
    public void Write(string message, LogLevel level)
    {
        Console.Write(level);
        Console.Write(" : ");
        Console.WriteLine(message);
        //Example output: "Info : config 'cfg/custom.cfg' not found. Skipping."
        //Shorter version: Console.WriteLine("{0} : {1}", level, message);
    }
}
```
As you see, no method other than `Write()` had to be implemented, even though methods such as `Info()`, `Warn()`, etc. work as expected.

# Advanced Example - DatabaseLogger
For a more advanced example, let's create a `DatabaseLogger` class. (NOTE: I won't add any code in this example which actually communicates with a database. This is simply out of scope)

```C#
class DatabaseLogger : Logger
{
    public void Write(string message, LogLevel level)
    {
        using(DBConnection conn = DBConnection.Pool.GetConnection())
        {
            conn.Tables["Log"].Insert((int)level, message, DateTime.Now);
        } //Automatically dispose the connection after we have used it.
    }

    //If a fatal error occurs, we want to take additional action
    public override void Fatal(string message)
    {
        Write(message, LogLevel.Fatal);
        Mail.Send("sys@dmin.com", "Fatal error occured!", message);
    }
}
```
As you see, the above code does not look much different. We get a new `DBConnection`, which is a class I just made up, insert our message, `LogLevel` and the current `DateTime`. It is assumed that DBConnection handles the rest, at least when being disposed.
Further, the `Fatal()`-method also uses the made-up class `Mail` to send an email to the sysadmin should the application encounter a fatal error.

# Summary
Writing your own logger is quite simple. Basically, all you have to do is implement the `Write(string, LogLevel)`-method, as well as optionally overriding any of the 5 public methods. By default, `Debug()`, `Info()`, `Warn()`, `Error()` and `Fatal()` call `Write()` with their respective LogLevel.