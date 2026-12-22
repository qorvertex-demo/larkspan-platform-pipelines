> **Part of the [QorVertex live demo](https://qorvertex.com).** A small sample application that shows one part of Larkspan Outfitters, a fictional retailer whose repositories span two generations of technology, coupled through shared databases, message queues and API contracts. It is intentionally minimal and not production code.

# platform-pipelines

> **Larkspan Outfitters is a fictional company.** This repository is sample code
> written for the QorVertex demo; the business, its people and its data are invented.

The build and deploy pipelines every Larkspan service uses. Owned by the
platform team. A service repository does not write its own pipeline; it calls
this one with a few inputs:

```yaml
jobs:
  service:
    uses: qorvertex-demo/larkspan-platform-pipelines/.github/workflows/service-build.yml@v3
    with:
      service: order-service
      language: java
    secrets: inherit
```

## Versions

| tag | what it does |
|---|---|
| `v2` (2023) | tests, then builds and pushes `registry.larkspan.example/<service>:<sha>` |
| `v3` (2024) | the same, then deploys: it sets the new tag in the service's Argo CD Application in `platform-deploy`, and Argo CD rolls it out |

Pin a major tag (`@v3`). A breaking change to the inputs gets a new major.

## Not run

These workflows are linted with `actionlint` and have never run: Actions is
turned off on every Larkspan repository.

## License

MIT
