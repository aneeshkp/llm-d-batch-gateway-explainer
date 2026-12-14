# llm-d Batch Gateway explainer

A one-page explainer for [llm-d Batch Gateway](https://github.com/llm-d/llm-d-batch-gateway) with async dispatch on PostgreSQL, and its Open Data Hub operator ([opendatahub-io/llm-d-batch-gateway-operator](https://github.com/opendatahub-io/llm-d-batch-gateway-operator)).

It includes:
- an animation of one batch job under load: queue, backpressure, flow-control shedding and eviction, a processor crash and resume, and the SLO deadline
- a dispatch gate simulation with live config
- a full annotated queue configuration reference for the PostgreSQL transport
- quick start and deployment paths (upstream Helm chart, downstream operator)

The page is a single `index.html` served by GitHub Pages. Simulations are illustrative; behaviour follows the projects' docs.
