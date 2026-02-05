_This document provides support ranges for Spring Framework branches and guidance on upgrading from earlier versions. If you see anything missing or inaccurate, please submit a pull-request against individual pages, or [create an issue](https://github.com/spring-projects/spring-framework/issues)._

# Supported Versions

- 7.0.x is the start of a new framework generation and the current production line (November 2025), to be followed up by the 7.1.x feature branch (November 2026).
- 6.2.x is the final feature branch of the 6th generation. Open source support ends in June 2026; commercial long-term support options are available.
- 5.3.x was the final feature branch of the 5th generation. Open source support ended in August 2024; commercial long-term support options remain available.

At this point, we recommend upgrading to the latest Spring Framework 7.0.x release from Maven Central when possible.
You'll find more [information on official support dates on spring.io](https://spring.io/projects/spring-framework#support).

# JDK Version Range

- Spring Framework 7.x: JDK 17-25+
- Spring Framework 6.2: JDK 17-25
- Spring Framework 5.3: JDK 8-21

We fully test and support Spring on Long-Term Support (LTS) releases of the JDK: currently JDK 17, JDK 21, as well as JDK 25. Additionally, there is support for intermediate releases such as JDK 22/23/24 on a best-effort basis, meaning that we accept bug reports and will try to address them as far as technically possible but won't provide any service level guarantees. We recommend JDK 25 or higher for production use with Spring Framework 7.x.

# Java/Jakarta EE Versions

- Spring Framework 7.x: Jakarta EE 11-12 (jakarta namespace)
- Spring Framework 6.2: Jakarta EE 9-10 (jakarta namespace)
- Spring Framework 5.3: Java EE 7-8 (javax namespace)

The last specification version supported by Spring Framework 5.3 is the javax-based Java EE 8 (Servlet 4.0, JTA 1.3, JPA 2.2, Bean Validation 2.0).
The last specification version supported by Spring Framework 6.2 is the common Jakarta EE 10 (Servlet 6.0, JTA 2.0, JPA 3.1, Bean Validation 3.0).
Spring Framework 7.x uses an EE 11 baseline (Servlet 6.1, JPA 3.2, BV 3.1) and provides early support for EE 12 (Servlet 6.2, JTA 2.1, JPA 4.0, BV 4.0).

# What's New

- [[6th generation|What's New in Spring Framework 6.x]]
- [[5th generation|What's New in Spring Framework 5.x]] and [[Spring Framework 5 FAQ]]
- [4th generation](https://docs.spring.io/spring-framework/docs/4.3.x/spring-framework-reference/htmlsingle/#spring-whats-new) (4.3.x reference)

# Upgrade Considerations

- [[Upgrading to Spring Framework 6.0 and 6.1|Upgrading to Spring Framework 6.x]]
- [[Upgrading to Spring Framework 5.0, 5.1, 5.2 and 5.3|Upgrading to Spring Framework 5.x]]
- [[Upgrading to Spring Framework 4.3|Upgrading to Spring-Framework 4.x]]