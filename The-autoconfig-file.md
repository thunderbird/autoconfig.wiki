An autoconfig file is an XML file that describes the configuration email clients
should try to automatically apply for accounts that belong to a given email
service provider. The reference for the format and structure of autoconfig files
can be found on [this page](Autoconfig-file-reference).

Autoconfig files are served either by the provider directly, or by [the Mozilla
ISP database](The-ISP-database). Clients should always prefer autoconfig files
served directly by service providers over those served by the ISP database, as
the service provider is, in this case, a more trustworthy source than a
third-party tool such as the ISP database. In addition to this, a file
maintained by the service provider themselves is almost always guaranteed to be
more accurrate than one served by a third-party tool.

## Hosting an autoconfig file

Email clients such as Thunderbird will look for autoconfig files at a couple of
URLs derived from the domain part of the user's email address (e.g.
`example.com` in `alice@example.com`):

- `https://autoconfig.[DOMAIN]/mail/config-v1.1.xml` - we'll call it "the
  subdomain URL"
- `https://[DOMAIN]/.well-known/autoconfig/mail/config-v1.1.xml` - we'll call it
  "the well-known URL"

In order to integrate with autoconfig-compatible clients, all that's needed is
to serve an autoconfig file from either of these URLs.

For each of these URLs, a `emailaddress` query parameter may be passed with the
user's email address, to allow providers to tailor the configuration to the
specific user when necessary.

> [!NOTE]
> Some clients might also support the plaintext HTTP version of these URLs (such
> as Thunderbird with its default configuration), though using them is not
> recommended as it might cause users' email addresses to leak over an unsecured
> connection.

Additionally, some clients (including Thunderbird) might perform a similar
lookup using the domain featured in the `MX` DNS record for the domain part of
the email address, stripped down to its "base" domain (i.e. `example.com` in
`foo.bar.example.com`, see the next section for a more detailed example).
However, in this case, only the subdomain URL is currently used, not the
well-known URL.

> [!NOTE]
> Some clients might also support the plaintext HTTP version of these URLs (such
> as Thunderbird with its default configuration), though using them is not
> recommended as it might cause users' email addresses to leak over an unsecured
> connection.
>
> In the specific case of Thunderbird with its default configuration, this does
> not apply to any additional request following an `MX` DNS lookup.

## Discovery through self-hosted autoconfig files

The URLs mentioned in the previous section are ranked in priority order, which
means that if both URLs yield a configuration, only the one served by the
subdomain URL will be used.

To summarize, this is the priority order in which clients would consider
autoconfig files, assuming the email address `alice@example.com` and the `MX`
DNS record for `example.com` points to `mx.emailprovider.tld`:

1. `https://autoconfig.example.com/mail/config-v1.1.xml`: the subdomain URL with the
   domain part of the email address
2. `https://example.com/.well-known/autoconfig/mail/config-v1.1.xml`: the
   well-known URL with the domain part of the email address
3. `https://autoconfig.emailprovider.tld/mail/config-v1.1.xml`: the subdomain
   URL with the "base" domain from `example.com`'s `MX` DNS record

Note that autoconfig files served by the Mozilla ISP database always have a
lower priority than autoconfig files hosted by the providers themselves. In the
example above, a database hit for `example.com` would fit between items 2 and 3
of the priority order, and a database hit for `emailprovider.tld` would fit
after item 3.
