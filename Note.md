Short answer: **Yes, it can be—if by “certification algo version” you mean the TLS certificate’s signature algorithm (e.g., RSA vs ECDSA) or the negotiated cipher suites.** Spring Boot runs on the JDK’s JSSE and JCA providers, so changes between **Java 17 → Java 21** in supported algorithms, defaults, and key sizes can **affect how your app accepts or presents certificates and which ciphers it negotiates**. [\[docs.oracle.com\]](https://docs.oracle.com/en/java/javase/21/security/java-secure-socket-extension-jsse-reference-guide.html), [\[docs.oracle.com\]](https://docs.oracle.com/en/java/javase/21/security/java-cryptography-architecture-jca-reference-guide.html)

***

## How this ties together

### 1) JDK versions & algorithms (JSSE/JCA)

*   Java’s TLS stack (JSSE) controls protocol support (TLS 1.2/1.3), ciphers, and certificate verification. **JDK 21** continues supporting TLS 1.3 and updates defaults and available algorithms through its security providers (SunJSSE, SunEC, etc.). **Algorithm support and names are documented** in the JDK 21 “Standard Algorithm Names” and providers docs. If your certificate or client requires a specific signature (RSA/ECDSA) or digest (SHA‑256/384), this is where compatibility is determined. [\[docs.oracle.com\]](https://docs.oracle.com/en/java/javase/21/security/java-secure-socket-extension-jsse-reference-guide.html), [\[docs.oracle.com\]](https://docs.oracle.com/en/java/javase/21/docs/specs/security/standard-names.html), [\[docs.oracle.com\]](https://docs.oracle.com/en/java/javase/21/security/oracle-providers.html)

*   From **Java 17 → 21**, Oracle showcases **stronger default key sizes and broader cryptographic options** (e.g., RSA 3072, ECDSA P‑384, SHA‑384); these improvements don’t force you to change your cert, but they may change **what’s preferred or allowed** during handshakes and in tools like `keytool`. [\[jfokus.se\]](https://www.jfokus.se/jfokus24-preso/From-Java-17-to-21--A-Showcase-of-JDK-Security-Enhancements.pdf)

*   Oracle’s cryptographic roadmap and configuration notes explain **legacy/disabled algorithms** (e.g., RC4, 3DES) and how they’re managed via `java.security` properties—this can affect handshakes if your environment still relies on older suites. [\[java.com\]](https://www.java.com/en/configure_crypto.html)

### 2) Spring Boot configuration surface

*   Spring Boot delegates to the underlying JDK/Tomcat for TLS. You can **pin protocols and ciphers** with properties like `server.ssl.enabled-protocols` and `server.ssl.ciphers`, and configure keystores/truststores (JKS/PKCS12). Boot 3 also introduces **SSL bundles** for cleaner configuration. If you move JDKs, the set of **valid cipher names and supported algorithms** may differ, impacting startup or negotiation. [\[docs.spring.io\]](https://docs.spring.io/spring-boot/reference/features/ssl.html)

*   Practical guides show how to **generate RSA/ECDSA certs**, enable HTTPS/mTLS, and **choose cipher suites**. If your “certification algo version” means moving from **RSA→ECDSA** or changing digest to **SHA‑384**, you’ll do that at cert creation time (OpenSSL/keytool) and ensure Boot is pointing to the right keystore; the JDK then handles negotiation. [\[baeldung.com\]](https://www.baeldung.com/spring-tls-setup), [\[geeksforgeeks.org\]](https://www.geeksforgeeks.org/advance-java/how-to-enable-https-in-spring-boot-application/)

*   If you need server‑side **cipher order preference** (e.g., preferring `TLS_ECDHE_*` with forward secrecy), you can set the Tomcat connector to use server order and restrict `server.ssl.ciphers` accordingly. Be mindful of not accidentally **disabling TLS 1.3** by over‑specifying 1.2‑only ciphers. [\[stackoverflow.com\]](https://stackoverflow.com/questions/43940608/how-to-set-https-ssl-cipher-suite-preference-in-spring-boot-embedded-tomcat)

***

## Where your issue could be

If your import/job name **`MDS021_WT_DEPOSIT_IMPORT`** fails and you suspect certificates:

*   **mTLS to upstream/downstream systems**: Deposit import jobs often call bank/file transfer endpoints. If those endpoints required a **specific certificate algorithm (ECDSA only, SHA‑384)** or stricter TLS suites after an upgrade, the handshake may fail, causing job errors even though the job name looks unrelated to TLS. **JDK changes** or **Boot config** could be the root cause. [\[docs.oracle.com\]](https://docs.oracle.com/en/java/javase/21/security/java-secure-socket-extension-jsse-reference-guide.html)

*   **Keystore/truststore mismatch**: After moving JDKs (17→21), paths, formats (switching to **PKCS12**), or CA chains may change. Boot 3’s **SSL bundles** help standardize this; verify your keystore/truststore entries and the **certificate’s signature algorithm** (RSA vs ECDSA) and **digest**. [\[docs.spring.io\]](https://docs.spring.io/spring-boot/reference/features/ssl.html)

***

## Quick checks & fixes

1.  **Confirm cert & algorithms**
    ```bash
    # Show cert signature algorithm and key details
    keytool -list -v -keystore keystore.p12 -storetype PKCS12 -storepass <pwd>
    ```
    Look for **`Signature algorithm name`** (e.g., `SHA256withRSA` or `SHA384withECDSA`) and key size. If a partner endpoint now enforces ECDSA/SHA‑384, you may need a **new cert**. JDK 21 supports these algorithms. [\[docs.oracle.com\]](https://docs.oracle.com/en/java/javase/21/docs/specs/security/standard-names.html), [\[jfokus.se\]](https://www.jfokus.se/jfokus24-preso/From-Java-17-to-21--A-Showcase-of-JDK-Security-Enhancements.pdf)

2.  **Pin protocols/ciphers in Boot**
    ```properties
    server.ssl.enabled=true
    server.ssl.protocol=TLS
    server.ssl.enabled-protocols=TLSv1.3,TLSv1.2
    server.ssl.ciphers=TLS_AES_128_GCM_SHA256,TLS_AES_256_GCM_SHA384, \
      TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
    ```
    Use modern TLS 1.3 ciphers first; include 1.2 ECDHE fallbacks if needed. Avoid listing only 1.2 ciphers or you might **block TLS 1.3** inadvertently. [\[stackoverflow.com\]](https://stackoverflow.com/questions/43940608/how-to-set-https-ssl-cipher-suite-preference-in-spring-boot-embedded-tomcat)

3.  **Migrate to SSL bundles (Boot 3)**
    ```yaml
    spring:
      ssl:
        bundle:
          jks:
            web:
              keystore:
                location: classpath:app.p12
                type: PKCS12
                password: ${SSL_KEYSTORE_PWD}
              key:
                alias: app
    ```
    Then wire the bundle to your server/client per Boot docs. This reduces config drift across environments. [\[docs.spring.io\]](https://docs.spring.io/spring-boot/reference/features/ssl.html)

4.  **Check JDK security properties**
    *   Inspect `java.security` for `jdk.tls.disabledAlgorithms` and `jdk.tls.legacyAlgorithms`. If your endpoint still uses legacy suites, negotiation may fail after the upgrade. Prefer fixing the endpoint/certs; only adjust these properties temporarily. [\[java.com\]](https://www.java.com/en/configure_crypto.html)

***

## Bottom line

*   **Yes**, certificate algorithm/cipher differences can **impact Spring Boot** behavior, and **JDK upgrades (17→21)** can subtly change defaults and capabilities.
*   The label `MDS021_WT_DEPOSIT_IMPORT` is likely **an application job name**, but **TLS/cert issues underneath** can cause it to fail if the job connects to systems with **stricter algorithm requirements**.

***

If you share:

*   the **error stack/handshake logs** (`-Djavax.net.debug=ssl,handshake`),
*   your **`application.yml` SSL config**, and
*   the **cert’s signature algorithm**,

I can pinpoint whether it’s an **RSA/ECDSA/digest/cipher mismatch** and give you the exact **Boot + JDK 21** settings to resolve it. [\[docs.oracle.com\]](https://docs.oracle.com/en/java/javase/21/security/java-secure-socket-extension-jsse-reference-guide.html), [\[docs.spring.io\]](https://docs.spring.io/spring-boot/reference/features/ssl.html)
