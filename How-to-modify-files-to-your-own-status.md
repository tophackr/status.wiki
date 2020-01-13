In config ([_config.yml](https://github.com/tophackr/status/blob/master/_config.yml)) you need to change this line to your own.

`title` site title, takes the value of text

---

`description` site description, takes the value of text

---

`baseurl` (optional) the subpath of your site

---

`url` (optional) the base hostname & protocol for your site, takes the value of a reference

---

`repository` link to your gitlab repository, takes the value of a reference

---

`email` takes the list value:  
`to` email where the report will be sent, takes the value email  
`subject` subject of report, takes the value of text  
`body` sample text of your report, takes the value of text  
`footer_name` text to display at the bottom, takes the value of text

##### Example
[Report on Email](mailto:admin@example.com?subject=Report&body=You+report)
```yaml
email:
  to: admin@example.com
  subject: Report
  body: You report
  footer_name: Report on Email
```

---

`twitter` takes the list value:  
`username` twitter username, takes the value of text  
`body` sample text of your report, takes the value of text  
`footer_name` text to display at the bottom, takes the value of text
`widget` enable or disable displaying the widget on the main page, takes on the value of boolean

##### Example
[Report on Twitter](https://twitter.com/intent/tweet?text=You+report&via=examplestatus)
```yaml
twitter:
  username: examplestatus
  body: You report
  footer_name: Report on Twitter
  widget: true
```
---

`rows` (optional, default: 8) block size, takes on the value of integer

---

`yandex_metrika` Your id on metrika.yandex.com

---

`google_analytics` Your id on analytics.google.com

---

`timezone` your time zone

[More](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)

##### Example
```yaml
title: example status
description: example description to site
baseurl: '/status'
url: 'https://example.com'
repository: 'https://example.github.com/example-name/example-project'
email:
  to: admin@example.com
  subject: Report
  body: You report
  footer_name: Report on Email
twitter:
  username: examplestatus
  body: You report
  footer_name: Report on Twitter
  widget: true
rows: 10
yandex_metrika: 00000000
google_analytics: UA-000000000-0

timezone: Europe/Moscow
```