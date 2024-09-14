Introspection for Boost::Beast, a series of macro that push / pop in a vector a string_view, so overhead is negligible, during the tree traversal, of a structure described via https://www.boost.org/doc/libs/1_86_0/libs/describe/doc/html/describe.html


I use this a lot for config file to produce and error like that, clearly telling you which field it was trying to read
```CPP
//Describe the struct

BOOST_DESCRIBE_STRUCT(SMTP, (), (server, user, password))
BOOST_DESCRIBE_STRUCT(Config, (), (smtp))
```

If I now pass a json like this
```JSON
    "SMTP" : {
        "server" : "smtp://seisho.us:587",
        "user" : "admin@seisho.us",
        "password" : "yiayZ4wp5Y3fvuZ"
    },
```

The error will be like (json is case sensitive)

```
smtp is non optional and missing in path /
```
