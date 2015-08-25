We're going to move to a new deployment with a [different XMPP server software][MongooseIM] and also switch to [NixOS](https://nixos.org/nixos/) instead of [Debian GNU/Linux](https://www.debian.org/), which is also being deployed using [NixOps][] instead of manually editing configuration files.

Right now the old network is running on a single server with 4 virtual hosts (`headcounter.org`, `aszlig.net`, `noicq.org` and `no-icq.org`). It is still running on [Debian Squeeze LTS](https://wiki.debian.org/LTS) and the configuration is a big mess and hard to maintain.

Switching to [NixOps][] has the advantage that the deployment is reproducible and allows for better participation and transparency. Everyone can contribute and review the code using [this very repository](/headcounter/deployment).

# Current Problems

With the current configuration, a whole bunch of problems eventually arose which make the switch to the new deployment an urgent matter:

 * IPv6 problems, we were using a [SixXS](https://www.sixxs.net/) tunnel (disabled on 2015-08-25) and no native IPv6. Having only one IPv6 address has lead to wrong certificates being used for `aszlig.net`, `noicq.org` and `no-icq.org`.
 * Cryptographic ciphers are too weak and there is no support for elliptic curve cryptography. There are already XMPP servers which enforce elliptic curves, one example being [jabber.ccc.de][^1], which hosts quite a lot of accounts out there.
 * Pubsub service is currently down because of a critical [bug][^2] (which [reappeared][^3] in 2.10.0) that affects user's privacy as it may reveal other user's JIDs in error messages.
 * Registrations are currently deactivated because of a spam incident targeting Google on [February 2013][^4]. All of the spam accounts since then have been deleted.
 * MSN transport is still running even though the service has been [discontinued][^5]. As far as I could tell it's still working but doesn't allow for new users.
 * ICQ transport is very old and uses an older OSCAR protocol version that doesn't have transport encryption.
 * SSL certificates for `aszlig.net`, `noicq.org` and `no-icq.org` are still using 1024bit CA root certificates and need to be updated in par with the already updated `headcounter.org` certificate.
 * There is no support for [XEP-0280][] or [XEP-0198][], thus using mobile clients can lead to a very frustrating chat experience.
 * Updating the current [ejabberd][] server is very cumbersome because it contains Headcounter-specific patches that do not apply to the latest upstream version of [ejabberd][].

# What we're migrating to

We'll be switching to [MongooseIM][], which is an XMPP server implementation forked from [ejabberd][] but is more integrated into the Erlang/OTP design principles (which means better customization and less trouble with updates) and has a comprehensive automated test suite.

Apart from that, it also addresses almost all of the mentioned problems, except that it's [lacking Pubsub support][^6], however, our current situation is that we don't have Pubsub running anyway.

Also, we're going to migrate the transports to [Spectrum 2][], which should give us better support for ICQ and even more transports to offer, for example, Facebook, Skype, Twitter, and more.

# Migration process

At first, we're going to migrate the XMPP server itself and we're (re-)adding more features on the go. We already switched DNS to be served via our new infrastructure (in [8d5b5cf][]) and now the only blocking issue is [#4](/headcounter/deployment/issues/4).

We'll use the [XMPP Migration milestone](/headcounter/deployment/milestones/XMPP Migration) to track further development after the XMPP server switch commenced. Feel free to participate in discussion and to report new issues or ideas.

So, for current users of the service this essentially means that directly after the XMPP server switch the following services will not be available (yet):

 * Web clients ([Groupchat](https://jabber.headcounter.org/chat/), [Javascript Client](https://jabber.headcounter.org/jwchat/) and [Java Client (Applet)](https://jabber.headcounter.org/java/))
 * Transports (ICQ, IRC and MSN)
 * Old XMPP clients with weak cryptographic ciphers (***so be sure to update your client as soon as possible!***)
 * MUC chatlogs

Of course, the goal is to bring them back as fast and wherever possible.

# Schedule

Switching the server will be done at [midnight (UTC) between August 31st and September 1st](http://www.timeanddate.com/countdown/launch?iso=20150901T00&p0=1440&msg=Headcounter+XMPP+server+switch&font=slab&csz=1). Please note that it's UTC, so [your timezone may differ](http://www.timeanddate.com/worldclock/fixedtime.html?msg=Headcounter+XMPP+server+switch&iso=20150901T00&p1=1440).

[^1]: http://web.jabber.ccc.de/?p=532
[^2]: https://support.process-one.net/browse/EJAB-1340
[^3]: /processone/ejabberd/pull/363
[^4]: http://mail.jabber.org/pipermail/operators/2013-February/001571.html
[^5]: https://en.wikipedia.org/wiki/Windows_Live_Messenger#Discontinuation
[^6]: /esl/MongooseIM/issues/317
[^7]: /headcounter/deployment/commit/c77973b35bc5f4fc896335db3b8c5ac0e7d90949

[XEP-0280]: http://xmpp.org/extensions/xep-0280.html
[XEP-0198]: http://xmpp.org/extensions/xep-0198.html

[NixOps]: http://nixos.org/nixops/
[ejabberd]: https://www.ejabberd.im/
[MongooseIM]: https://www.erlang-solutions.com/products/mongooseim-massively-scalable-ejabberd-platform
[Spectrum 2]: http://spectrum.im/

[8d5b5cf]: /headcounter/deployment/commit/8d5b5cf1779692b757efed70d0c801fc20f2f43b