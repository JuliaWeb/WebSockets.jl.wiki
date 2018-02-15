This page will try to summarize where we stand as far as compliance with the [IETF WebSockets Protocol](https://tools.ietf.org/html/rfc6455).

| Section | Quote | Status |
| --- | --- | --- |
| [1.3](https://tools.ietf.org/html/rfc6455#section-1.3) | The `Connection` and `Upgrade` header fields complete the HTTP Upgrade.  The `Sec-WebSocket-Accept` header field indicates whether the server is willing to accept the connection.  If present, this header field **must** include a hash of the client's nonce sent in `Sec-WebSocket-Key` along with a predefined GUID.  Any other value **must** not be interpreted as an acceptance of the connection by the server. | ❓ |
| [3.](https://tools.ietf.org/html/rfc6455#section-3) | Fragment identifiers are meaningless in the context of WebSocket URIs and **MUST NOT** be used on these URIs.  As with any URI scheme, the character "#", when not indicating the start of a fragment, **MUST** be escaped as %23. | ❓ |