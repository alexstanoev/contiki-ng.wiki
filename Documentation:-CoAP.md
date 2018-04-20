CoAP is an application-layer protocol defined in [RFC 7252]. It is implemented under `/os/net/app-layer/coap`.
The core team is currently working on a re-hauling of the CoAP implementation, to address [issue#16] and [issue#42].
More documentation to come after this is done.

# From former CoAP example, probably outdated:

DETAILS
-------

Erbium implements the Proposed Standard of CoAP. Central features are commented
in coap-example-server.c.  In general, coap supports:

- All draft-18 header options
- CON Retransmissions (note COAP_MAX_OPEN_TRANSACTIONS)
- Blockwise Transfers (note COAP_MAX_CHUNK_SIZE, see plugtest-server.c for
  Block1 uploads)
- Separate Responses (no rest_set_pre_handler() required anymore, note
  coap_separate_accept(), _reject(), and _resume())
- Resource Discovery
- Observing Resources (see EVENT_ and PERIODIC_RESOURCE, note
  COAP_MAX_OBSERVERS)

## Limitations

TODOs
-----

- Dedicated Observe buffers
- Optimize message struct variable access (directly access struct without copying)
- Observe client
- Multiple If-Match ETags
- (Message deduplication)


[RFC 7252]: https://tools.ietf.org/html/rfc7252
[issue#16]: https://github.com/contiki-ng/contiki-ng/issues/16
[issue#42]: https://github.com/contiki-ng/contiki-ng/issues/42