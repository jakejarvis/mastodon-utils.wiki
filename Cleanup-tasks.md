```
0 3 * * 0  bash -c "(/home/mastodon/scripts/scripts/weekly_cleanup.sh >> /home/mastodon/logs/cron.log 2>&1) && curl -X GET 'https://betteruptime.com/api/v1/heartbeat/XXXXXX'"
```

- runs at 3 AM on Sundays: https://crontab.guru/#0_3_*_*_0
- sends heartbeat to Better Uptime if successful
