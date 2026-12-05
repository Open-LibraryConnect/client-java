# client-java

**client-java** provides Java client libraries for the **Open-LibraryConnect** ecosystem. It comprises modules for dynamic X.509 certificate loading and rotation (`certloader`), MiniVault PKI integration (`minivaultclient`), and asynchronous WebSocket / REST / NTP communication (`wsbrokerclient`).

---

## Modules

| Module | Description |
|---|---|
| **`minivaultclient`** | Lightweight client library for querying tokens, certificates, and CA bundles from the MiniVault PKI service. |
| **`certloader`** | Dynamic TLS certificate loader supporting local files, environment variables, development stubs, and automated rotation via MiniVault (`minivaultclient`). Provides dynamic `KeyManager` and `TrustManager` implementations for zero-downtime mTLS. |
| **`wsbrokerclient`** | High-performance WebSocket, REST, and NTP client library for Open-LibraryConnect / WSBroker channels with automatic reconnection, typed event routing, and dynamic mTLS. |

---

## Requirements

* **Java**: OpenJDK / Oracle JDK 25 (or compatible Java 25 runtime)
* **Build Tool**: Apache Maven 3.9+ (or included Maven Wrapper `mvnw` / `mvnw.cmd`)

---

## Building and Installing

To compile all modules, run unit tests, and install artifacts into the local Maven repository (`~/.m2/repository`):

```bash
# On Linux / macOS
./mvnw clean install

# On Windows (PowerShell / Command Prompt)
.\mvnw.cmd clean install
```

---

## License

Copyright (c) Open-LibraryConnect. Licensed under the [Apache License 2.0](LICENSE).
