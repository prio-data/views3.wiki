 
# Logs

Log files are located in the `logs/` folder in the repository folder. Use `tail
-f logs/*` to stream all logs, or stream from single log-files. Log files are
named after their respective services. Each service has an access log file,
which just shows requests, and an error log file, which shows general log
messages according to the set `LOG_LEVEL` as well as tracebacks when things go
wrong.

