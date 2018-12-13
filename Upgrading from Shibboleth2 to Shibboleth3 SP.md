## RTFM

Assuming the package update was run on the server(s), first consult [the Shibboleth documentation](https://wiki.shibboleth.net/confluence/display/SP3/UpgradingFromV2).

## Update the `shibboleth2.xml` config

**Note** that Shibboleth3 is backwards compatible with Shibboleth2 so things should continue to work normally but with deprecation warnings. 

**Note** also that `shibboleth2.xml` remains the name of the config file for Shibboleth3 as well.

Once the upgrade is done and the shibboleth service is restarted with:

```
/usr/bin/sudo /sbin/service shibd restart
```

You should start seeing a number of deprecation messages coming through to the `/var/log/messages` log. Ones we encountered looked like:

```
shibboleth: WARN Shibboleth.RequestMapper : DEPRECATED: legacy 2.0 configuration, support will be removed from a future version of the software
shibboleth: WARN Shibboleth.Config : DEPRECATED: legacy 2.0 configuration, support will be removed from a future version of the software
```

In `/etc/shibboleth/shibboleth.xml` make sure you change the **2** occurrences of 

`urn:mace:shibboleth:2.0:native:sp:config` 

to 

`urn:mace:shibboleth:3.0:native:sp:config`

This quiets the deprecation warnings, assuming your configs don't have any explicit implementations of deprecated configs.

## Gotchyas

We currently host Login on two load balanced servers and we attempted to upgrade one at a time while keeping them both as targets of the Shibboleth IdP. That is, the IdP saw `login.library.nyu.edu` as an instance of one Shibboleth SP but because one was on Shib2 and one on Shib3, errors abounded.

