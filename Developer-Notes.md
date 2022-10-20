
 - [How to create a new release](https://gist.github.com/slominskir/5fcd5cf84182bf1542c07cbca953904a)
 - [Internal jlab.org Intranet MYAPI DOCS](http://devweb.acc.jlab.org/controls_web/certified/myapi/)

Connect to mysql with
```
mysql -u myapi -p -A archive
```

Dump some data from table_1 with
```
mysqldump  -t -u myapi -p archive table_1 --single-transaction --compact --where="time = 321923626485356199";
```