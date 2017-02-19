# What is certificate verification
When connecting to news servers (for downloading) or web servers (for fetching of rss feeds and nzb-files) the authenticity of servers must be validated using server security certificates. If the check fails that means the connection cannot be trusted and must be closed with an error message explaining the security issue.

Before v19 NZBGet did not check server certificates and security was reduced. Starting from v19 NZBGet checks server certificates when option **CertCheck** is activated. Official NZBGet installation packages offered on NZBGet download page (for Windows, Mac OS X, Linux and FreeBSD) all have certificate verification enabled by default. If you update from older NZBGet version the verification will be automatically activated after you go to settings page and save settings (the new option **CertCheck** will be written into your config file).

Sometimes servers are improperly configured and the certificate verification fails even if there is no hacker attack in place. In that case you should inform the server owner about the issue. If you still need to connect to  servers with invalid certificates you can disable the certificate verification via option **CertCheck** but you should know that your connection is insecure and you might be connecting to attacker's server without your awareness.

# CA root certificate store
Each certificate is digitally signed by a certificate authority. There is a global list of trusted authorities. In order to perform certificate verification the program needs access to the certificates of trusted authorities -  **CA root certificate store**. In NZBGet it's location is set via option **CertStore**.

Official NZBGet installation packages include the certificate store file and do not require additional configuration.

When compiling NZBGet from sources you need to set option **CertStore** appropriately.

Many Linux distributions have certificate store in file "/etc/ssl/certs/ca-certificates.crt".

Mozilla maintains an up-to-date list of root certificates but in their own format not suitable for direct use with OpenSSL or GnuTLS libraries (which NZBGet relies on). Luckily [curl](https://curl.haxx.se) project has a convertor and offers already prepared files in suitable format, which can be download from https://curl.haxx.se/docs/caextract.html (click on "cacert.pem" link). Download that file onto your machine running NZBGet and set the option, for example:

    CertStore=/user/me/nzbget/cacert.pem

# Dealing with certificate verification failures
When certificate verification is enabled an invalid server certificate produces an error message in NZBGet such as:

> TLS certificate verification failed for secure.eu.thundernews.com: certificate hostname mismatch (*.sslusenet.com)

or

> TLS certificate verification failed for news.eternal-september.org: self signed certificate in certificate chain

The connection to server will be closed and download will not work. This is to protect you from hacker attacks.

## Quick "fix" (merely a workaround)
Unfortunately many Usenet providers have improper configuration on their servers and the errors like shown above are not that uncommon. 

A quick "fix" is to disable certificate verification ("CertCheck=no"). This restores the old NZBGet behaviour (v18 and older).

## Hostname mismatch
Many Highwinds resellers don't have their own certificates and the verification often fails with message like:

> TLS certificate verification failed for secure.eu.thundernews.com: certificate hostname mismatch (*.sslusenet.com)

The message reveals that you are actually connecting to sslusenet.com server. Let's discover how it pings:

    $ ping secure.eu.thundernews.com
    PING de.sslusenet.com (81.171.118.147) 56(84) bytes of data.

You see, the ping knows that "secure.eu.thundernews.com" (hostname obtained from the reseller's documentation) is just an alias to "de.sslusenet.com".

Instead of disabling certificate check completely we can configure NZBGet to connect to "de.sslusenet.com" directly instead of using hostname provided in reseller's documentation. The certificate histname check will succeed and we can keep high level of security.

You can try the following hosts: news.sslusenet.com, us.sslusenet.com, de.sslusenet.com, nl.sslusenet.com, iad.sslusenet.com, usenetnow-eu.sslusenet.com, usenetnow-fr.sslusenet.com, wwwspace-eu.sslusenet.com, wwwspace-us.sslusenet.com, fastusenet-us.sslusenet.com, frugalusenet-eu.sslusenet.com, frugalusenet-us.sslusenet.com, blocknews-eu.sslusenet.com, blocknews-fr.sslusenet.com, blocknews-us.sslusenet.com. Not all of them may work with your login though.

## Self signed certificate
*TODO*

## Self signed certificate in certificate chain
*TODO*