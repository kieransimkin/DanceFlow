# Use FlowProviders with DanceFlow

FlowProviders owns remote provider discovery and bounded text inference independently of Potbot. Review the upstream configuration schema, fixed destinations, exact model identity, pricing metadata, bounded request limits, cancellation and credential references. Use mocked connections to qualify the interface before any authorised provider call.

Potbot owns jobs, budgets, and orchestration. FlowProviders supplies adapter contracts and receipts. Treat unavailable or unknown prices explicitly. Keep credentials in the supported secret store and require independent authority for paid or authenticated provider requests.

FlowProviders has a source repository and has no stable release or PyPI distribution in the 15 December 2026 audit. Pin a reviewed source revision for evaluation.

[Upstream documentation](https://github.com/kieransimkin/FlowProviders#readme)
