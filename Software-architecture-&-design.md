## Directory structure

The overall directory structure conforms to the [Standard PHP package skeleton specification](https://github.com/php-pds/skeleton), first of all, and then reflects the application architecture ([below](#application-architecture)). cf. [Screaming Architecture](http://blog.cleancoder.com/uncle-bob/2011/09/30/Screaming-Architecture.html).

<!-- Obviously, this isn't YAML, but pretending it is provides the syntax-highlighting wanted. -->
```yaml
.
├── config # Application configuration, e.g., the services container.
├── src # Production code, organized by application layer, cf. deptrac.yaml
│   ├── Domain
│   └── Infrastructure
├── tests # Automated tests and scanners, organized by tool.
│   ├── PHPStan
│   └── PHPUnit
├── var # Temporary files (created by testing tools) that do not get committed to the repository.
└── <root> # Standard project documentation and config files, e.g., README.md and composer.json.
```

## Application architecture

The project aspires to a good [domain-driven design](https://martinfowler.com/bliki/DomainDrivenDesign.html). It begins with separate domain and infrastructure layers (where the infrastructure may depend on the domain, but not the other way around). Classes are organized into services, value objects, aggregates, and other domain concepts. c.f. [Domain-Driven Design: Tackling Complexity in the Heart of Software ](https://www.goodreads.com/book/show/179133.Domain_Driven_Design) by Eric Evans.

The design details are enforced, as much as possible, by automated tools. 
See [Coding standards & style guide](https://github.com/php-tuf/composer-stager/wiki/Coding-standards-&-style-guide).
