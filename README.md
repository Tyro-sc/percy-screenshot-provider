<div align="center">

[![Percy Screenshot provider Tests](https://github.com/Tyro-sc/percy-screenshot-provider/actions/workflows/ci.yml/badge.svg)](https://github.com/Tyro-sc/percy-screenshot-provider/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/Tyro-sc/percy-screenshot-provider/graph/badge.svg)](https://codecov.io/gh/Tyro-sc/percy-screenshot-provider)
[![Maven Central](https://img.shields.io/maven-central/v/sc.tyro/percy-screenshot-provider.svg)](https://central.sonatype.com/artifact/sc.tyro/percy-screenshot-provider)
[![Java 17+](https://img.shields.io/badge/Java-17%2B-blue.svg)](https://adoptium.net/)
[![Groovy 6](https://img.shields.io/badge/Groovy-6.0.2-4298B8.svg)](https://groovy-lang.org/)
[![Tyro 1.8.0](https://img.shields.io/badge/Tyro-1.8.0-2ea44f.svg)](https://github.com/Tyro-sc/tyro)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-green.svg)](./LICENSE)

# Tyro Percy Screenshot Provider

**[BrowserStack Percy](https://percy.io/) visual testing `ScreenshotProvider` for [Tyro](https://github.com/Tyro-sc/tyro).**

[Tyro Documentation](https://doc.tyro.sc) · [Tyro Repository](https://github.com/Tyro-sc/tyro) · [Starter Templates](https://github.com/Tyro-sc/tyro-starters)

</div>

---

## Overview

`percy-screenshot-provider` integrates [Percy](https://percy.io/) (`io.percy:percy-java-selenium`) with Tyro's `takeScreenshot` DSL by implementing `sc.tyro.core.provider.ScreenshotProvider` via `sc.tyro.provider.PercyProvider`.

- **Seamless Percy snapshots:** `takeScreenshot 'name'` delegates directly to `percy.snapshot(name)`.
- **Configurable snapshot options:** Optionally configure `widths`, `minHeight`, `enableJavaScript`, and `percyCSS` on `PercyProvider` to customize Percy rendering.
- **Drop-in replacement:** Replaces Tyro's default `SeleniumScreenshotProvider` without changing your test assertions or DSL calls.

---

## Installation

Requires **Java 17+**, **Groovy 6**, and **Tyro 1.8.0+** (`sc.tyro:tyro-web`).

Add `sc.tyro:percy-screenshot-provider` to your test dependencies (`io.percy:percy-java-selenium` is included transitively):

### Maven (`pom.xml`)

```xml
<dependency>
    <groupId>sc.tyro</groupId>
    <artifactId>percy-screenshot-provider</artifactId>
    <version>1.2.0</version>
    <scope>test</scope>
</dependency>
```

### Gradle (`build.gradle`)

```groovy
testImplementation 'sc.tyro:percy-screenshot-provider:1.2.0'
```

---

## Configuration & Usage

### 1. Configure with `WebBundle.init` (Recommended)

`WebBundle.init(webDriver)` registers `SeleniumScreenshotProvider` by default. Pass a configuration closure to override `screenshotProvider` with `PercyProvider`:

```groovy
import io.percy.selenium.Percy
import org.openqa.selenium.chrome.ChromeDriver
import sc.tyro.provider.PercyProvider
import sc.tyro.web.WebBundle

import static sc.tyro.core.Tyro.*

var webDriver = new ChromeDriver()
var percy = new Percy(webDriver)

try {
    WebBundle.init(webDriver) {
        screenshotProvider = new PercyProvider(percy)
    }

    visit 'https://tyro-sc.github.io/tyro-starters/'

    // Delegates to percy.snapshot('login-page')
    takeScreenshot 'login-page'
} finally {
    webDriver.quit()
}
```

### 2. Percy Snapshot Options

To pass custom snapshot options to Percy, configure `widths` (required to trigger the options overload) along with `minHeight`, `enableJavaScript`, and `percyCSS` on `PercyProvider`:

```groovy
import io.percy.selenium.Percy
import sc.tyro.provider.PercyProvider
import sc.tyro.web.WebBundle

var percyProvider = new PercyProvider(new Percy(webDriver)).tap {
    widths = [375, 768, 1280]
    minHeight = 1024
    enableJavaScript = true
    percyCSS = '.animated-banner { visibility: hidden; }'
}

WebBundle.init(webDriver) {
    screenshotProvider = percyProvider
}
```

| Property | Type | Description |
| :--- | :--- | :--- |
| `widths` | `List<Integer>` | Responsive viewport widths (in pixels) to capture. When non-empty, passes all options below to `percy.snapshot(...)`. |
| `minHeight` | `Integer` | Minimum snapshot height (in pixels). |
| `enableJavaScript` | `boolean` | Enables JavaScript execution in the Percy rendering environment. |
| `percyCSS` | `String` | Custom CSS applied only in Percy snapshots. |

### 3. Configure with `Tyro.configure` or `Tyro.config()`

If you configure Tyro manually without `WebBundle.init`, set `screenshotProvider` inside `Tyro.configure`:

```groovy
import io.percy.selenium.Percy
import sc.tyro.core.Tyro
import sc.tyro.provider.PercyProvider
import sc.tyro.web.SeleniumProvider
import sc.tyro.web.internal.WebIdentifiers

Tyro.configure {
    provider = new SeleniumProvider(webDriver)
    screenshotProvider = new PercyProvider(new Percy(webDriver))
    identifiers = new WebIdentifiers()
    scan 'sc.tyro.bundle'
}
```

You can also assign it directly on the active configuration via `Tyro.config()` (e.g., in a JUnit `@BeforeEach` hook):

```groovy
import io.percy.selenium.Percy
import sc.tyro.core.Tyro
import sc.tyro.provider.PercyProvider

Tyro.config().screenshotProvider = new PercyProvider(new Percy(webDriver))
```

Or temporarily override the screenshot provider for a single block using `Tyro.withConfig`:

```groovy
import io.percy.selenium.Percy
import sc.tyro.core.Tyro
import sc.tyro.provider.PercyProvider
import static sc.tyro.core.Tyro.takeScreenshot

Tyro.withConfig({ screenshotProvider = new PercyProvider(new Percy(webDriver)) }) {
    takeScreenshot 'checkout-summary'
}
```

> **Note:** To upload snapshots to Percy, run your test suite wrapped with the [Percy CLI](https://www.browserstack.com/docs/percy/integrate/java-selenium) and `PERCY_TOKEN` configured (for example: `npx percy exec -- ./mvnw test`).

---

## Building & Testing

This repository bundles the Maven Wrapper (`./mvnw` / `mvnw.cmd`) — no local Maven installation is required.

- **Prerequisites:** JDK 17+

```bash
# Build, run unit tests, JaCoCo report, and CodeNarc
./mvnw clean package

# Full verification including Apache 2.0 license header check
./mvnw clean verify
```

---

## Ecosystem

- **[Tyro](https://github.com/Tyro-sc/tyro)** — Core functional UI testing framework (`tyro-core` and `tyro-web`).
- **[Tyro Documentation](https://doc.tyro.sc)** — Full user guide, component reference, and extension guide.
- **[Tyro Starters](https://github.com/Tyro-sc/tyro-starters)** — Ready-to-use JUnit 6 and Cucumber 8 project templates.
- **[Eyes Screenshot Provider](https://github.com/Tyro-sc/eyes-screenshot-provider)** — Alternative visual testing screenshot provider powered by Applitools Eyes.

---

## About & License

Created and maintained by [David Avenante](https://github.com/altus34) and licensed under the [Apache License 2.0](./LICENSE).
