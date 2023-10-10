## Directory structure

The overall directory structure conforms to the [Standard PHP package skeleton specification](https://github.com/php-pds/skeleton), first of all, and then reflects the application architecture ([below](#application-architecture)). cf. [Screaming Architecture](http://blog.cleancoder.com/uncle-bob/2011/09/30/Screaming-Architecture.html).

<!-- Obviously, this isn't YAML, but pretending it is provides the syntax-highlighting wanted. -->
```yaml
.
├── config # Application configuration, e.g., the services container.
├── docs # Documentation.
├── src # Production code, organized by application layer.
│   ├── API # The public API (aka, Domain) is covered by the BC promise and can be depended upon by external code.
│   └── Internal # Implementations (aka, Infrastructure) are not covered by the BC promise and cannot be depended upon by external code.
├── tests # Automated tests (PHPUnit).
├── tools # Custom static analysis and non-functional quality attribute testing.
│   ├── PHPBench
│   ├── PHPCS
│   └── PHPStan
├── var # Temporary files (created by testing tools) that do not get committed to the repository.
└── <root> # Standard config files, e.g., composer.json, phpcs.xml.dist.
```

## Software architecture

The project aspires to a good [domain-driven design](https://martinfowler.com/bliki/DomainDrivenDesign.html). It begins with separate API (domain) and internal (infrastructure) layers (where the internal layer may depend on the API, but not the other way around). Classes are organized into services, value objects, aggregates, and other domain concepts. c.f. [Domain-Driven Design: Tackling Complexity in the Heart of Software ](https://www.goodreads.com/book/show/179133.Domain_Driven_Design) by Eric Evans.

The design details are enforced, as much as possible, by automated tools.
See [Automated testing & analysis](https://github.com/php-tuf/composer-stager/wiki/Automated-testing-&-analysis).
