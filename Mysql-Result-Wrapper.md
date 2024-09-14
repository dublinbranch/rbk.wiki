A MySQL wrapper to return the result in an easy-to-use map<key, value>


https://github.com/dublinbranch/rbk/blob/master/minMysql/sqlrowv2.h


Which thanks to a few helper functions allows to perform operations with good error reporting, like:
```CPP
auto var = row.rq<Type>("key");
```

In case the key is not found I will have a nice trace like this
```
@ 2024-09-14 09:11:18 Error: key >>>value<<< not found in
#4 Source ../googleAdsListener/rbk/HTTP/router.cpp:76 in immediate
#3 Source ../googleAdsListener/router/olgaajax.cpp:550 in immediate
#2 Source ../googleAdsListener/router/olgaajax.cpp:495 in updateCampaign
#1 Source ../googleAdsListener/rbk/mapExtensor/mapV2.h:351 in rq
#0 Source ../googleAdsListener/rbk/mapExtensor/NotFoundMixin.h:24 in callNotFoundCallback
```

If the type is non convertible a similar trace with the relevant info.

