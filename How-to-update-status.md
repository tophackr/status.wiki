You must also create a [scheduler](https://gitlab.com/tophackr/status/pipeline_schedules), to update the status of the site every day itself without incident.

##### Example
```yaml
Description: Update status (optional)
Interval Pattern:
  Custom:
  - 0 0 * * * # if you know how cron works, you can set your time indicators
Cron Timezone: Your time zone which is specified in _config
```