# HIVE vault 202612091145-8ae60bb

This small app runs on your own SILOS account, next to a database that is yours too. Every
few seconds it asks HIVE for what changed in the projects you own (the chat, the items,
the plans, the builds) and keeps a copy. It only ever adds to that copy: nothing HIVE says
can make it delete anything. Open its address while signed in to Alternet as yourself to
browse and download your files; nobody else can open it. Everything it does is in
vault.js; the part written for HIVE is at the end of that file, after the libraries it carries.

It also holds your two keys, so that HIVE does not: your SILOS token and your AI key, which
SILOS gives it as secrets. When HIVE needs SILOS or the AI for you, it hands the call to
your vault, and the vault makes it with the key added. What it will do with them:

- the SILOS token goes only to SILOS's own address, and only for the handful of actions
  HIVE uses to make, deploy and remove your projects' sites;
- the AI key goes only to the AI provider, for the one kind of call HIVE makes;
- it only makes calls that HIVE signed with the key this vault and HIVE share;
- it never changes its own code or settings for anyone, HIVE included, which is the only
  way a key could be taken out of it;
- a key is never written to a log, never stored in the database and never sent to HIVE.

To take the keys away, remove the two secrets from this app in your SILOS panel.

HIVE makes your vault for you from this repository: there is nothing to install or run by
hand. The three files here are a built release, replaced as one commit each time HIVE
publishes a newer vault.
