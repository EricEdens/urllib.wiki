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

| Input | Output |
| ----- | ------ |
| `http:\\host\path\?q=\#\` | `http://host/path/?q=%5C#%5C` | 
| `http://test.org/res?signature=a+b=&init=a a` | `http://test.org/res?signature=a+b=&init=a%20a` | 
| `https://en.wikipedia.org/wiki/A*` | `https://en.wikipedia.org/wiki/A*` | 
| `https://en.wikipedia.org/wiki/C++` | `https://en.wikipedia.org/wiki/C++` | 
| `https://en.wikipedia.org/wiki/❄` | `https://en.wikipedia.org/wiki/%E2%9D%84` | 
| `http://host/%2e` | `http://host/%2e` | 
| `http://host/%zz` | `http://host/%25zz` | 
| `http://FA::0:dd` | `http://[fa::dd]` | 
| `http://user:pass@host.com:90` | `http://host.com:90` | 
| `http://❤` | `http://xn--qei` | 
| `http://user:pass@host.com:90` | `http://host.com:90` | 
| `http://HOST.com.` | `http://host.com` | 
| `http://HOST.com:` | `http://host.com` | 
| `http://HOST.com:/` | `http://host.com/` | 
| `http://192.168.1.1` | `http://192.168.1.1` | 
| `http://192.com` | `http://192.com` | 
| `http://192%2ecom` | `http://192.com` | 
| `http://FA::0:dd` | `http://[fa::dd]` | 
| `http://host/%2e` | `http://host/%2e` | 
| `http://host/%zz` | `http://host/%25zz` | 
| `http://host:80` | `http://host:80` | 

Some examples that will cause an error:

| Invalid input | Reason |
| --- | --- |
| `ldap://host.com` | The scheme must be http or https. |
| `http://host.com:-1` | The port, if specified, must be in the range 1-65535, inclusive.  |
| `http://host..com` | Ascii DNS names cannot have consecutive dots. |
| `http://256.256.256.256` | The maximum  IPv4 segment is `255`. |
| `http://[zz::99]` | `zz` is not a valid hex-encoded IPv6 segment. |
