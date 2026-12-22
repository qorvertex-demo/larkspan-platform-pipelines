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
    uses: qorvertex-demo/larkspan-platform-pipelines/.github/workflows/service-build.yml@v4
    with:
      service: order-service
      image: registry.larkspan.example/larkspan-order-service
      language: java
    secrets: inherit
```

## Versions

| tag | what it does |
|---|---|
| `v2` (2023) | tests, then builds and pushes `registry.larkspan.example/<service>:<sha>` |
| `v3` (2024) | the same, then deploys: it sets the new tag in the service's Argo CD Application in `platform-deploy`, and Argo CD rolls it out |
| `v4` (2025) | the caller names its image (`image:`) instead of the template deriving it from the service name |

Pin a major tag (`@v4`). A breaking change to the inputs gets a new major.

## Not run

These workflows are linted with `actionlint` and have never run: Actions is
turned off on every Larkspan repository.

## License

MIT
