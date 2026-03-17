The Mozilla ISP database, also referred to as "ISPDB" is a collection of
[autoconfig files](The-autoconfig-file) hosted on the thunderbird.net domain
(https://autoconfig.thunderbird.net/v1.1/).

This collection of files is located in the `ispdb/` folder from this repository.

## What goes into ISPDB

ISPDB's main role is to provide autoconfig files for large mail service
providers we haven't managed to get to host their own file. Whenever possible,
we prefer that providers host their own autoconfig files as they are, in this
case, a more trustworthy source than ISPDB. This also contributes to easing the
maintenance of the autoconfig file (by not involving an additional third-party),
and ensuring the configuration described stays accurate. Service providers know
their own configuration much better than we, the ISPDB maintainers do, and we
usually can only do a limited amount of testing to verify an ISPDB configuration
is, and remains correct.

As such, ISPDB should be considered mainly as a safety net to fall back on if a
suitable configuration cannot be found on the provider's own infrastructure.

Documentation on writing and hosting an autoconfig file can be found on [this
page](The-autoconfig-file), and we're always happy to help providers with this.
Feel free to ask for help in the [autoconfig mailing
list](https://thunderbird.topicbox.com/groups/autoconfig) whenever necessary.

Users of service providers who won't set up their own autoconfig file, even with
our help, can feel free to open an issue or pull request on this repository.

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

## Using a local mirror for testing and development

When testing how changes to an autoconfig file affects a client, it might be
helpful to set up a local mirror of ISPDB. Fortunately, since ISPDB isn't much
more than a collection of static files, this is rather easy. This section
describes a very simple solution for spinning up a local mirror using a simple
Python HTTP static file server, but can be adapted fairly easily to different
requirements.

The first step, if this hasn't already been done, is to clone this repository
and move to its root:

```bash
git clone https://github.com/thunderbird/autoconfig.git
cd autoconfig
```

Then, create the folder which will be the root for the file server, let's call
it `local_mirror`:

```bash
mkdir local_mirror
```

Now we need to apply the same operation that is automatically applied to ISPDB's
source files when it gets deployed. This operation needs to be run again after
each modification of the ISPDB source files.

```bash
python tools/convert.py -a -d local_mirror ispdb/*
```

Finally, we can start the HTTP static file server:

```bash
cd local_mirror
python ../tools/run_local_server.py
```

The local ISPDB should be available at `http://127.0.0.1:8000`.

In order to test it, we'll need to point a client to it. This may differ from
client to client, some might not allow using an alternative ISPDB URL without
code changes. Thunderbird allows setting the ISPDB URL by opening the config
editor (available through the general settings), and setting the
`mailnews.auto_config_url` preference to the local ISPDB's URL
(`http://127.0.0.1:8000` in this example).

> [!NOTE]
> Python's built-in HTTP static file server (`python -m http.server`) can also
> be used instead of the `run_local_server.py` script, however the latter also
> sets the `Content-Type` header to `application/xml` in responses, which might
> work better with some clients.

## Deploying ISPDB

ISPDB is deployed in two places:

- The staging server (https://autoconfig-stage.thunderbird.net), which is
  updated every time a new commit is pushed to the `master` branch
- The production server (https://autoconfig.thunderbird.net), which is
  updated every time a new commit is pushed to the `prod` branch

### The `convert.py` script

Whenever ISPDB is deployed on either the staging or production server,
[automation in the thunderbird-website
repository](https://github.com/thunderbird/thunderbird-website/blob/master/docker/scripts/update-autoconfig.sh)
generates the final XML files that will be served to users in a `v1.1` folder
(e.g. `https://autoconfig.thunderbird.net/v1.1/example.com`), as well as a file
named `generated_files.json` on the root path. This file is a JSON list
containing the names of all the files generated in `v1.1`.

The generation of all these files is partly done through [the script in
`tools/convert.py`](https://github.com/thunderbird/autoconfig/blob/master/tools/convert.py).
This script is ran automatically for all the files in the `ispdb/` folder, with
the `-a` command-line argument so that a copy of a given file is created for
each `<domain>` element it contains. The `.xml` extensions of the files are also
dropped in the process.

For example, this means that [the file for
`att.net`](https://github.com/thunderbird/autoconfig/blob/master/ispdb/att.net.xml)
is copied at `ameritech.net`, `bellsouth.net`, and so on.

This is to make it easier to reuse the same configuration for multiple domains
owned by the same service provider, while still allowing clients to query the
configuration for any given domain included in the database.

> [!NOTE]
> `generated_files.json` is not checked into this repository, as it is generated
> automatically upon running `convert.py`.

### Deployment process

The process of deploying new changes to ISPDB should be as follows:

1. Merge the changes to `master`
2. Manually validate that the staging server is in the correct state
3. Open a PR from `master` to `prod`

> [!NOTE]
> The PR in step 3 will need to pass an [extra CI
> workflow](https://github.com/thunderbird/autoconfig/actions/workflows/staging-check.yml)
> that doesn't apply to other PRs, which checks that the version of ISPDB
> deployed on staging matches the local output of `convert.py`.
>
> Once this workflow succeeds, it will also post a new comment on the PR
> highlighting changes to the production `generated_files.json` file merging it
> will incur.

When changes are pushed to either `master` or `prod`, [a
workflow](https://github.com/thunderbird/autoconfig/actions/workflows/trigger-website-deploy.yml)
is triggered to, in turn, trigger [another workflow on the thunderbird-website
repository](https://github.com/thunderbird/thunderbird-website/actions/workflows/deploy.yml)
that automatically redeploys the relevant environment (which includes running
the aforementioned file generation).

If the staging and/or production servers do not look like what you expect after
pushing to `master` and/or `prod`, you can check the [thunderbird-website
actions](https://github.com/thunderbird/thunderbird-website/actions) and see if
a "Deploy [...] - triggered by autoconfig..." workflow run has been triggered
(with the commit hash for the changes you pushed).
