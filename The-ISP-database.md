The Thunderbird ISP database, also referred to as "ISPDB" is a collection of
[autoconfig files](The-autoconfig-file) hosted on the thunderbird.net domain
(https://autoconfig.thunderbird.net/v1.1/).

This collection of files is located in the `ispdb/` folder from this repository.

## Querying ISPDB

Clients can query the configuration for any given domain, by sending a `GET`
request to `https://autoconfig.thunderbird.net/v1.1/[DOMAIN]`. The domain is
usually the one featured in the email address (e.g. `example.com` in
`alice@example.com`), or the "base" domain (i.e. `example.com` in
`mx.example.com`) from an `MX` DNS lookup.

If a configuration exists for this domain, the response to this request will be
the content of the relevant configuration file. See the [autoconfig file
reference](Autoconfig-file-reference) for more information on the format and
structure used in these files. If no configuration is found, the response is a
standard `404 Not Found` status.

## What goes into ISPDB

ISPDB's main role is to provide autoconfig files for large mail service
providers we haven't managed to get to host their own file. Whenever possible,
we prefer that providers host their own autoconfig files, to ease their
maintenance process (by not involving an additional third-party such as ISPDB),
and ensure the configuration described stays accurate. Service providers know
their own configuration much better than we, the ISPDB maintainers do, and we
usually can only do a limited amount of testing to verify an ISPDB configuration
is correct.

We're always happy to help providers with writing and setting up their
autoconfig file - feel free to ask for help in the [autoconfig mailing
list](https://thunderbird.topicbox.com/groups/autoconfig) whenever necessary.

Users of service providers who won't set up their own autoconfig file, even with
our help, can feel free to open an issue or pull request on this repository.

## Deploying ISPDB

ISPDB is deployed in two places:

- The staging server (https://autoconfig-stage.thunderbird.net/v1.1/), which is
  updated every time a new commit is pushed to the `master` branch
- The production server (https://autoconfig.thunderbird.net/v1.1/), which is
  updated every time a new commit is pushed to the `prod` branch

When deploying ISPDB, [the script in
`tools/convert.py`](https://github.com/thunderbird/autoconfig/blob/master/tools/convert.py)
is ran for all the files in the `ispdb/` folder, with the `-a` command-line
argument so that a copy of a given file is created for each `<domain>` element
it contains. The `.xml` extensions of the files are also dropped in the process.

For example, this means that [the file for
`att.net`](https://github.com/thunderbird/autoconfig/blob/master/ispdb/att.net.xml)
is copied at `ameritech.net`, `bellsouth.net`, and so on.

This is to make it easier to reuse the same configuration for multiple domains
owned by the same service provider, while still allowing clients to query the
configuration for any given domain included in the database.
