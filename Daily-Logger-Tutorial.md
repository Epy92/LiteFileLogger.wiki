The daily logger will write all the messages in a single daily file. Provides a singleton instance of the SingleFileLogger.

LiteFileLogger can be setup with the following steps:

1. Install NuGet package by running the command: Install-Package LiteFileLogger -Version 1.0.0
2. Write Log messages:

`namespace LiteFileLogger
{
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
}`

The Logger can write messages with different LogMessageType:
* Info
* Warning
* Error
* Exception
* Critical
