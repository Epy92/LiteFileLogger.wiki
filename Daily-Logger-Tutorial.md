The daily logger will write all the messages in a single daily file. Provides a singleton instance of the SingleFileLogger.

Each day a file will be created. This file will be created inside the solution directory, in the Log directory. The file will be named based on the format **"Log_yyyyMMdd" (e.g. Log_20201124, meaning 24th of November 2020)**

LiteFileLogger can be set up with the following steps:

```csharp

public class WriteLogMessages
    {
        private IFileLogger FileLogger = SingleFileLogger.Instance;

        public void LogMessages() {
            try
            {
                FileLogger.Log(LogMessageType.Info, "This is an info message!");
                System.Console.ReadKey();
            }
            catch (Exception ex)
            {
                FileLogger.Log(LogMessageType.Exception, ex.Message);
            }
        }
    }
```

The Logger can write messages with different LogMessageType:
* Info
* Warning
* Error
* Exception
* Critical
