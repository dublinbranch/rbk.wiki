https://github.com/dublinbranch/rbk/blob/master/minMysql/sqlcomposer.h

This is one needs a bit of rework, and to take inspiration from Boost::mysql I think but in short is just an helper to write nice sql like this

```
INSERT  INTO test SET 
       `col1` = 'val1'
,      `col2` = 2
,      `col3` = 3.2
, `something` = 3.2
 ;
````
Having well padded SQL will allow much simpler debugging that a long line

It will also prevent to insert a column twice, and also perform some check like throw error in case you want to perform a delete or update without a valid where condition