# About CoAP
CoAP is an application-layer protocol similar to HTTP but is transported over UDP instead of TCP. CoAP is 
defined in [RFC 7252]. It is implemented under `/os/net/app-layer/coap`. The Contiki-NG CoAP implementation
is based on the Erbium implementation by Mattias Kovatsch but have been refactored to make it easier to port.

As CoAP is designed to be used over UDP it can not by itself use very large messages unless using block 
transfer - this feature is specified in [RFC 7959]. Block transfer basically simulates TCP by fragmenting
large data sets into multiple pieces and as CoAP supports confirmable messages (where messages are responded
with an ACK) you can reliably transfer larger datasets than what can be fit in one single CoAP message. The
size of CoAP messages is specified in `COAP_MAX_CHUNK_SIZE`.

### Main parts of the CoAP implementation
* CoAP Endpoint - An API for handling different kinds of CoAP endpoints. The Endpoint API supports connecting to an endpoint (a server) and checking is the endpoint is connected and if it is secure or not. The default endpoint implementation is done on top of uIP6 and handles both insecure and secure connections (CoAP and CoAPs).
The default implementation is in the file `coap-uip.c`.
* CoAP Transport - An API for handing over CoAP data from the CoAP stack to the transport protocol (default UDP). The API call for getting the CoAP payload is `int coap_sendto(const coap_endpoint_t *ep, const uint8_t *data, uint16_t length)`.
The CoAP transport implementation hand over its incoming data to the CoAP stack via the API   `coap_receive(coap_endpoint_t *src_endpoint, uint8_t *data, uint16_t len);`. The default implementation is in `coap-uip.c`.

## Limitations
- Dedicated Observe buffers
- Optimize message struct variable access (directly access struct without copying)
- Observe client
- Multiple If-Match ETags
- (Message deduplication)

## Changes 4.0 -> 4.1
- COAP_MAX_CHUNK_SIZE is used instead of the old REST_MAX_CHUNK_SIZE as this is now a pure CoAP implementation 
and not a generic REST server/client framework.
- Refactorization of CoAP framework to remove the REST engine codebase and to make CoAP easier to port to other operating systems and enable running "standalone".
- Added support for TinyDTLS

[RFC 7252]: https://tools.ietf.org/html/rfc7252
[RFC 7959]: https://tools.ietf.org/html/rfc72959