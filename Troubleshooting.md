# Troubleshooting

## Issue: Feeds are not read regularly

Feeds are read [once every hour by a cron job](https://github.com/itk-event-database/event-database-api/blob/develop/.platform.app.yaml#L71). 

However, if the feeds are not read regularly, we may have a hanging process on the server (from [another cron job](https://github.com/itk-event-database/event-database-api/blob/develop/.platform.app.yaml#L67)).

To fix this we have to kill all [resque](https://github.com/resquebundle/resque) workers on the server (see http://api.detskeriaarhus.dk/resque/ for a list of active workers).

Hopefully, this can be done using `resque` console commands:

```
bin/console resque
```

Otherwise, we have have to kill all `resque` processes (and any child processes) on the server:

```
ssh 7c5mshwfj6vdi-master-7rqtwti@ssh.eu.platform.sh
ps -ef | grep resque
kill …
```
