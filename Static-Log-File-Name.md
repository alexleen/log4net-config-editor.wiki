# From log4net
[RollingFileAppender.StaticLogFileName Property](https://logging.apache.org/log4net/release/sdk/html/P_log4net_Appender_RollingFileAppender_StaticLogFileName.htm)

> Gets or sets a value indicating whether to always log to the same file.

> true if always should be logged to the same file, otherwise false.

> By default file.log is always the current file. Optionally file.log.yyyy-mm-dd for current formatted datePattern can by the currently logging file (or file.log.curSizeRollBackup or even file.log.yyyy-mm-dd.curSizeRollBackup). 

> This will make time-based rollovers with a large number of backups much faster as the appender it won't have to rename all the backups!

# Additional Information

When this property is set to true (default), the file that log4net is currently writing to will always be the value specified by [File](https://logging.apache.org/log4net/release/sdk/html/P_log4net_Appender_FileAppender_File.htm). When a roll is required the file is renamed. A _new_ file with a name of [File](https://logging.apache.org/log4net/release/sdk/html/P_log4net_Appender_FileAppender_File.htm) is created and logging resumes.

For example:

| File                         | Date Modified ▼ |                               |
|------------------------------|-----------------|-------------------------------|
| log-file.txt                 | 1/2/0003 1:03   | File currently receiving logs |
| log-file0003-01-02_01-02.txt | 1/2/0003 1:02   | 2nd Roll                      |
| log-file0003-01-02_01-01.txt | 1/2/0003 1:01   | 1st Roll                      |

Relevant settings:

```
...
<file value="log-file.txt" />
<rollingStyle value="Date" />
<staticLogFileName value="True" />
<datePattern value="yyyy-MM-dd_HH-mm" />
<preserveLogFileNameExtension value="True" />
...
```

When this property is set to false, the file that log4net is currently writing to will be named based on the rolling style. When a roll is required, the file is closed and logging simply continues with a new file (name also determined by the rolling style).

For example:

| File                         | Date Modified ▼ |                               |
|------------------------------|-----------------|-------------------------------|
| log-file0003-01-02_01-03.txt | 1/2/0003 1:03   | File currently receiving logs |
| log-file0003-01-02_01-02.txt | 1/2/0003 1:02   | 2nd Roll                      |
| log-file0003-01-02_01-01.txt | 1/2/0003 1:01   | 1st Roll                      |

Relevant settings:

```
...
<file value="log-file.txt" />
<rollingStyle value="Date" />
<staticLogFileName value="False" />
<datePattern value="yyyy-MM-dd_HH-mm" />
<preserveLogFileNameExtension value="True" />
...
```

## Performance

When a rolling style of Composite is chosen, performance can be improved by disabling this feature (set to false - previous size-rolled backups will not have to be renamed).

Disabling this feature also slightly improves performance when rolling on Date since there's no need for _any_ renaming.