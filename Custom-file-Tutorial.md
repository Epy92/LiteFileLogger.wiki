The custom file logger will write all the messages in a file path provided on the initialization. If this path does not exist then it will be created automatically.

Custom file logger can be set up with the following steps:

```csharp

    public class WriteLogMessages
    {
        private IMultiLogger FileLogger = null;

        public WriteLogMessages()
        {
            FileLogger = new FileLogger(@"C:\Users\MyUser\Desktop\LogFileForX");
        }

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

This logger also provides a method to write multiple messages at a time (and more extensions will come):
```csharp
    public class WriteLogMessages
    {
        private IMultiLogger FileLogger = null;

        public WriteLogMessages()
        {
            FileLogger = new FileLogger(@"C:\Users\MyUser\Desktop\LogFileForX");
        }

        public void LogMultipleMessages() {
            try
            {
                string[] multipleMessages = new string[] { "Message 1", "Message 2", "Message 3" };
                FileLogger.LogMultiple(LogMessageType.Info, multipleMessages);
                Console.ReadKey();
            }
            catch (Exception ex)
            {
                FileLogger.Log(LogMessageType.Exception, ex.Message);
            }
        }
    }

```
