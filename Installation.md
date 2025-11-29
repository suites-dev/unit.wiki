# Installation

---
**🗄️ ARCHIVE NOTICE**: This documentation is for the deprecated Automock library. Automock was transformed into [Suites](https://suites.dev) in 2025. This content is preserved for historical reference and to assist users migrating from Automock.

For current documentation, please visit [suites.dev](https://suites.dev).

---

## Quick Install

To fully integrate Automock into your testing and dependency injection frameworks, **you'll need to install two packages: the Automock package for your chosen testing framework and the corresponding DI framework adapter.**

For **Jest**:

```bash
npm i -D @automock/jest
```

For **Sinon**:

```bash
npm i -D @automock/sinon
```

**And for your DI framework, choose the appropriate Automock adapter:**

**NestJS:**

```bash
npm i -D @automock/adapters.nestjs
```

**InversifyJS:**

```bash
npm i -D @automock/adapters.inversify
```

| **DI Framework Adapter** | **Jest (`@automock/jest`)** | **Sinon (`@automock/sinon`)** |
|---|---|---|
| **NestJS Adapter (`@automock/adapters.nestjs`)** | ✓ | ✓ |
| **Inversify Adapter (`@automock/adapters.inversify`)** | ✓ (Beta) | ✓ (Beta) |


## Seamless Integration with Different DI Frameworks

Automock extends its capabilities to integrate with various dependency injection frameworks, such as NestJS and InversifyJS, among others. Detailed insights into Automock's adaptability across frameworks are provided on our dedicated [[Adapters-Overview]] page.