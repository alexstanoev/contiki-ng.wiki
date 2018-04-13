**[Page under construction]**

This tutorial will show you how to set up a Contiki-NG node that runs a CoAP server (see [doc:coap]).

We will need a CoAP client on the Unix side.
This tutorial uses `coap-cli`.
It is readily available in the Docker image (see [doc:docker]).
For a native install, run:
```bash
sudo apt-get install -y npm \
  && sudo apt-get clean \
  && sudo npm install coap-cli -g \
  && sudo ln -s /usr/bin/nodejs /usr/bin/node
```



[doc:coap]: https://github.com/contiki-ng/contiki-ng/wiki/Documentation:-CoAP
[doc:docker]: https://github.com/contiki-ng/contiki-ng/wiki/Docker