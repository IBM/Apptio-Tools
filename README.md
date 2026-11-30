# IBM Apptio Tools

A collection of scripts, tools, automations, and examples for working with IBM Apptio products and APIs.

## Overview

The IBM Apptio Tools repository contains community-contributed solutions for automating common tasks, integrating products, and working with Apptio APIs.

Solutions may include:

- Product-specific automation and utilities
- API scripts and examples
- Postman collections
- Cross-product integrations
- Data transformation or synchronization utilities
- Configuration and operational tools

The repository currently includes solutions for products such as Cloudability and Turbonomic, with additional Apptio products and integrations expected to be added over time.

## Repository Organization

Solutions are organized by product or by integration scope:

```text
/
├── cloudability/
│   ├── README.md
│   └── <solution>/
├── turbonomic/
│   ├── README.md
│   └── <solution>/
└── Integrations/
    └── <integration>/
```

Product-specific solutions belong under the appropriate product directory.

Solutions that connect two or more Apptio products belong under `Integrations/`, regardless of which product is the source or target.

Each solution should have its own `README.md` describing its purpose, prerequisites, configuration, usage, authentication, dependencies, testing, limitations, maturity, and lifecycle.

Product-level README files provide an overview of the solutions available within that product directory and may include information that applies to multiple solutions.

## Getting Started

Start by identifying the product or type of solution you need:

- [Cloudability](cloudability/)
- [Turbonomic](turbonomic/)
- [Integrations](Integrations/)

Then open the README for the specific solution you want to use.

Solution documentation should provide the information needed to understand the solution and determine whether it is appropriate for your environment.

## Using Solutions

Before using a solution:

1. Review its README and prerequisites
2. Review authentication and required permissions
3. Review dependencies and compatibility information
4. Review testing information and known limitations
5. Test in a non-production environment when appropriate
6. Review the changes the solution will make before applying them to production

Solutions may automate changes through product APIs. Use appropriate credentials and permissions and follow the execution safety guidance provided by the solution.

## Security

Do not commit or otherwise disclose:

- Passwords, API keys, access tokens, private keys, or other credentials
- Customer-identifiable, confidential, or sensitive information
- IBM internal, restricted, or confidential information that is not authorized for public release
- Non-public IBM intellectual property that is not authorized for public release
- Third-party copyrighted material unless it is appropriately licensed or permission has been obtained

Never disable security controls such as TLS verification simply to make a solution work.

For security vulnerabilities, follow the repository's security reporting process rather than reporting sensitive details through a public issue.

## Contributing

Contributions are welcome through GitHub pull requests.

Before contributing, review [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution process, documentation requirements, security and intellectual property requirements, testing expectations, licensing, DCO requirements, and maintainer review process.

The [MAINTAINERS.md](MAINTAINERS.md) file identifies the repository maintainers.

## Licensing

This repository is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for the full license text.

Contributors must follow the repository's Developer Certificate of Origin requirements and applicable source-file licensing requirements.

## Support and Disclaimer

Solutions in this repository are provided as-is and may not be officially supported or endorsed by IBM.

IBM GitHub hosting does not by itself imply that a solution is an official IBM offering, that IBM provides product support for the solution, or that the solution is covered by a formal service commitment.

Users are responsible for evaluating solutions for their own environments, including compatibility, security, permissions, and operational impact.

See the README for each solution for solution-specific support information, limitations, maturity, and lifecycle status.
