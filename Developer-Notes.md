---
 - [MariaDB Notes](https://github.com/JeffersonLab/jmyapi/wiki/Developer-Notes#mariadb-notes)
 - [DataSource Notes](https://github.com/JeffersonLab/jmyapi/wiki/Developer-Notes#datasource-notes)
 - [See Also](https://github.com/JeffersonLab/jmyapi/wiki/Developer-Notes#see-also)
---

## MariaDB Notes
Connect to MariaDB with
```
mysql -u myapi -p -A archive
```

Dump all data from table_1 on Aug. 12 2019 with
```
mysqldump  -t -u myapi -p archive table_1 --single-transaction --compact --where="time between 420257825449574400 and 420281018272972800" > /tmp/dump.sql
```

## DataSource Notes
JLab deployments.properties can be built from various deployment configs found in the accelerator network on a network share at `/cs/certified/config/mya`.

You can use a Tomcat context.xml to define JNDI DataSources.   See myquery docker example [context.xml](https://github.com/JeffersonLab/myquery/blob/main/docker/myquery/conf/context.xml).

## See Also
 - [How to create a new release](https://gist.github.com/slominskir/5fcd5cf84182bf1542c07cbca953904a)
 - [Internal jlab.org Intranet MYAPI DOCS](http://devweb.acc.jlab.org/controls_web/certified/myapi/)