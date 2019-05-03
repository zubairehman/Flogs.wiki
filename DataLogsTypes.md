There are some predefined data log types that can be used along with custom types. 
```
1. DataLogType.DEFAULT
2. DataLogType.DEVICE
3. DataLogType.LOCATION
4. DataLogType.NOTIFICATION
5. DataLogType.NETWORK
6. DataLogType.DATABASE
7. DataLogType.ERRORS
```

### Usage
**Data Logs**

```dart
    FLog.logThis(
      className: "HomePage",
      methodName: "_buildRow1",
      text: "My log",
      type: LogLevel.SEVERE,
      dataLogType: DataLogType.DEVICE.toString());