To enable AES encryption, set following fields in 'LogsConfig' builder:

```
LogsConfig config = LogsConfig()
    ..encryptionEnabled = false
    ..encryptionKey = "";
```