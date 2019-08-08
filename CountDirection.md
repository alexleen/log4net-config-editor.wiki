# From log4net
[RollingFileAppender.CountDirection Property](https://logging.apache.org/log4net/release/sdk/html/P_log4net_Appender_RollingFileAppender_CountDirection.htm)
> Gets or sets the rolling file count direction.

> The rolling file count direction.

> Indicates if the current file is the lowest numbered file or the highest numbered file.

> By default newer files have lower numbers (CountDirection < 0), i.e. log.1 is most recent, log.5 is the 5th backup, etc...

> CountDirection >= 0 does the opposite i.e. log.1 is the first backup made, log.5 is the 5th backup made, etc. For infinite backups use CountDirection >= 0 to reduce rollover costs.

> The default file count direction is -1.

# Additional Information

Because the log4net-config-editor is the best tool ever, you don't have to worry about specifying an int for this property. Just simply choose either "Lower" or "Higher".

## Lower

log4net will be writing logs to the lowest-numbered file. Since numbering always increases, log4net is forced to rename previous log files.

For example:

| File           | Date Modified ▼ |                                                               |
|----------------|-----------------|---------------------------------------------------------------|
| log-file.txt   | 1/2/0003 1:03   | File currently receiving logs                                 |
| log-file.1.txt | 1/2/0003 1:02   | 2nd Roll                                                      |
| log-file.2.txt | 1/2/0003 1:01   | 1st Roll (renamed from log-file.1.txt during the second roll) |

Relevant settings:

``` xml
...
<file value="log-file.txt" />
<rollingStyle value="Size" />
<preserveLogFileNameExtension value="True" />
...
```

## Higher

log4net will be writing logs to the highest-numbered file.

For example:

| File           | Date Modified ▼ |                               |
|----------------|-----------------|-------------------------------|
| log-file.txt   | 1/2/0003 1:03   | File currently receiving logs |
| log-file.2.txt | 1/2/0003 1:02   | 2nd Roll                      |
| log-file.1.txt | 1/2/0003 1:01   | 1st Roll                      |

Relevant settings:

``` xml
...
<file value="log-file.txt" />
<rollingStyle value="Size" />
<preserveLogFileNameExtension value="True" />
<countDirection value="0" />
...
```

## Performance

Higher will produce significantly better performance since no previous log files will need to be renamed.