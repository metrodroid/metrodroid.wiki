Metrodroid respects the need for security of public transport ticketing systems, even if the systems in question have their own security flaws.

This software will only ever **read** data, and never attempt to write to cards.  Where a card does not have open access to data, Metrodroid will not ship with keys.  It is still possible to load keys in to the software, which will allow access to data stored on the card.

It is recognised that there is a lot of information on the wiki and the project's source code which could be used to exploit flaws in those systems.  However, we feel the utility of being able to read cards entirely offline is more important than these risks, as bad actors will continue to work to exploit the card systems anyway.

The authors of this software do not condone fraudulent activities.

[Ultimately, security though obscurity is harmful.](https://en.wikipedia.org/wiki/Security_through_obscurity)

*A secure smartcard ticketing system will:*

1. Allow limited open read access to data on the card, with useful data.  By providing the data openly and **offline**, the incentive for breaking the keys is removed.

2. Provide documentation describing the data format, in order to allow interoperability and applications such as this.  eg: [HSL](http://dev.hsl.fi/#travel-card)

3. Reconcile transactions to a central database and perform regular audits.  When a card fails these audits, it should be added to a list of banned cards pushed to all terminals.  This mitigates the risks of fraud from tampering with the card data or cloning cards.

4. Use modern card technologies which allow access controls to be implemented effectively.