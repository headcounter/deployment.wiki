First off, I want to apologize for the recent interruptions in the XMPP service
and a few connectivity problems we had quite recently.

As mentioned in the previous announcement a few days ago, we're going to move to a new
deployment with a [different XMPP server software][MongooseIM].

Right now the network is running on a single server, which is is still running
on Debian Squeeze LTS and the whole configuration is a big mess.

So on [August the 28th in 2013][^7], I started work on a new deployment
of the Headcounter network using [NixOps][], but doing this in my free time
usually meant I didn't have as much time to work on it as I would have liked.

# Current Problems

In the meantime, a whole bunch of problems arose which make it urgent to switch to the new deployment:

 * IPv6 problems, we're still using a SixXS tunnel and no native IPv6. Having only one IPv6 address, this leads to wrong certificates being used for `aszlig.net`, `noicq.org` and `no-icq.org`.
 * Cryptographic ciphers are too weak and there is no support for elliptic curve cryptography. There are already XMPP servers which enforce elliptic curves, one example being [jabber.ccc.de][^1], which hosts quite a lot of accounts out there.
 * Pubsub service is currently down, because of a critical [bug][^2] (which [reappeared][^3] in 2.10.0) that affects user's privacy as it may reveal other user's JIDs in error messages.
 * Registrations are currently deactivated because of a spam incident targetting Google on [February 2013][^4]. All of the spam accounts since then have been deleted.
 * MSN transport is still running even though the service has been [discontinued][^5]. As far as I could tell it's still working but doesn't allow for new users.
 * ICQ transport is very old and uses an older OSCAR protocol version that doesn't have transport encryption.
 * SSL certificates for `aszlig.net`, `noicq.org` and `no-icq.org` are still using 1024bit CA root certificates and need to be updated in par with the already updated `headcounter.org` certificate.
 * There is no support for [XEP-0280][] or [XEP-0198][], thus using mobile clients can lead to a very frustrating chat experience.
 * Updating the current [ejabberd][] server is very cumbersome, because it contains Headcounter-specific patches that do not apply to the latest upstream version.

# What we're migrating to

We'll be switching to [MongooseIM][], which is an XMPP server implementation forked from [ejabberd][] but is more integrated into the Erlang/OTP design principles (which means better customization and less trouble with updates) and has a comprehensive automated test suite.

Apart from that, it also addresses almost all of the mentioned problems, except that it's [lacking Pubsub support][^6], but our current situation is that we don't have Pubsub running anyway.

Also, we're going to migrate the transports to [Spectrum 2][], which should give us better support for ICQ and even more transports to service, for example, Facebook, Skype, Twitter, and more.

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