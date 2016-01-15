## _0.2.0 beta_ ##

Please use with caution and report any issues.

  * Advanced TLS/SSL options (see the [TLS/SSL](TLS) wiki)
     * Support for 6 different modes of configuring TLS/SSL
     * Support for various trust and key store types - JKS (default & .jks), JCEKS (.jceks), PKCS12 (.p12, .pfx) and BKS (.bks)
     * Support for trust/key store and key passwords
  * Experimental support for WebSockets (based on Eclipse Paho 1.0.3-SNAPSHOT)
  * Dependency updates (Moquette)

Available for download [here](http://tinyurl.com/mqtt-spy-download/mqtt-spy-daemon-0.2.0-beta-b1-jar-with-dependencies.jar).

## 0.1.0 ([released](https://github.com/kamilfb/mqtt-spy/releases/tag/mqtt-spy-daemon_v0.1.0) on 29/09/2015) ##

  * Added embeddable deployment / plug-in mode (run mqtt-spy-daemon as part of your application or test framework)
  * Added automated testing capabilities
     * Written and run as scripts; similar to publication scripts
     * Support for any types of assertions and checks available in Java and JavaScript
     * Divided into steps, including before (setup) and after (clean-up) sections
     * Auto export of results
  * Added support for content formatters (e.g. could be used together with scripts or test cases)
  * Added TLS/SSL support
  * Auto-generating client ID if empty
  * Upgraded to Eclipse Paho Java Client v1.0.2 (Paho 1.1)

## 0.0.4 (released on 19/12/2014) ##

  * Running mode - continuous or stop when all scripts finished
  * Reformatting/modifying content with subscription scripts
  * Logging messages before or after (default) executing subscription scripts
  * Using Eclipse Paho Java Client v1.0.1
  * Fixed encoding settings ([Issue 18](https://code.google.com/p/mqtt-spy/issues/detail?id=18))

## 0.0.3 (released on 23/11/2014) ##

  * Added message log replay with customisable replay speed (via background JS scripts)
  * Message log - optional logging for QoS, retained flag, connection name and subscription
  * Background scripts - added 'repeat' flag
  * Console output now also logged to mqtt-spy-daemon.log

## 0.0.2 (released on 16/11/2014) ##

  * High availability features
    * Support for multiple server URIs (as provided by Eclipse Paho Java client)
    * Automatic reconnection and resubscription
  * Improved logging
  * Improved script execution

## 0.0.1 (released on 12/11/2014) ##

  * Initial release