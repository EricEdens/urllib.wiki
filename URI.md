# Create a [java.net.URI](https://docs.oracle.com/javase/9/docs/api/java/net/URI.html)

Creating a `java.net.URI` can be tough, especially if the input is coming from a third party, 
such as a browser address bar or an HTML page. The constructor throws nasty 
checked exceptions, and the class's parser is strict, opaque, and not documented well.
Urllib provides several mechanism to easily and safely create URIs.

## From scratch

Use the builder! As long as each field is valid in the builder, you
are guaranteed to get a perfectly-created URI.

```java

  URI jdkURI = Url.http("localhost")
                  .port(9000)
                  .path("/maps/")
                  .query("q", "Búðardalur")
                  .create()
                  .toURI());
```

## From an existing URL 

If you have an existing URL, the safest way to create a URI is with `Urls.createURI`. The input
is cleaned, validated, and minimally escaped.

Some examples that will cause an error:

| Invalid input | Reason |
| --- | --- |
| ldap://host.com | Scheme must be http or https |
| | |
| | |
| | |
| | |
| | |




http://host.com:-1
Invalid port
http://host..com
Invalid ASCII DNS name
http://256.256.256.256
Invalid IPv4
http://[zz::99]
Invalid IPv6