# Security

llm-gateway decides which device may use which model, and holds a certificate authority that the
house's devices trust. Please report a flaw privately.

## Reporting a vulnerability

Use GitHub's private report:
[Report a vulnerability](https://github.com/TAIPANBOX/openwrt-llm-gateway/security/advisories/new).
Do not open a public issue or pull request for it.

Please include:

- what you did and what happened, with the commands, so it can be reproduced;
- the router's architecture (`cat /etc/apk/arch`) and OpenWrt version (`cat /etc/openwrt_release`);
- the package version (`apk list --installed | grep llm-gateway`) or the commit you built. Never send
  a real client key or `ca.key`.

Supported: the latest release in the signed feed and `main`. A fix lands on `main` and then in the
feed, and the advisory is published once the fix is there.

## In scope

- access: an answer without a valid client key, a model outside the client's list, a limit that does
  not hold;
- the browser: a page that can drive a model through a visitor's browser, an unlisted origin
  accepted, DNS rebinding;
- the network: listening on a wildcard, on `wan`, or on a zone that was not named; a device that
  reaches a machine in the `models` zone without the gateway; a request sent outside the private
  ranges;
- the CA: a certificate it can sign that devices accept for a name or address outside its
  constraints; its key readable by another account;
- secrets: a key, a prompt or an answer reaching the journal or a log;
- the feed: a package or index that installs without the feed's signature.

## Not a vulnerability here

A model server that also listens on the LAN by itself can be reached around the gateway; the `models`
zone is what closes that. What a model answers is the model's own.

A flaw in OpenWrt, Ollama, llama.cpp or Go itself belongs upstream.
