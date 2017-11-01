# Roadmap
The Contiki-NG Roadmap contains features and improvements that are currently in the pipeline and are worked on for the next or next few releases.
Things are discussed in more details at https://github.com/contiki-ng/contiki-ng/issues
Please contact us if you have comments or suggestions.

## Spring 2018 Release
* DTLS - integration of TinyDTLS into Contiki-NG with focus on enabling secure CoAP and LWM2M ([#16](../issues/16)).
* LWM2M - significant improvement over the current implementation with more of the LWM2M 1.0 features
  implemented and less memory consumption ([#16](../issues/16))
* CoAP - CoAP improvements including enabling secure CoAP and improved support for more observers
* Sparrow - The Yanzi Application layer - a complete application layer implementation including an implementation   of over-the-air (OTA) reprogramming and many other tools
* Docker image for environment setup and Travis tests
* Generic interface for routing protocols (rpl-lite and rpl-classic for now, and possibly more in the future)
* Enhanced border router (portability, configuration, network maintenance features etc)
* Enhanced serial radio (today Slip-radio) with support for running different MAC layers in the radio, etc.