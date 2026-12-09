<p align="center">
  <img src="https://rtnq.dev/assets/rtnq-symbol.svg" alt="RTNQ symbol" width="104">
</p>
<h1 align="center">RTNQ</h1>
<p align="center"><strong>Code the way you think.</strong></p>
<p align="center">Time-Native Application Framework for Python</p>
<p align="center">
  <a href="https://rtnq.dev">Website</a> ·
  <a href="https://rtnq.dev/docs/">Documentation</a> ·
  <a href="https://github.com/rtnq-dev/rtnq">Source code</a> ·
  <a href="https://pypi.org/project/rtnq/0.1.0a1/">PyPI</a> ·
  <a href="https://github.com/rtnq-dev/rtnq/discussions">Community</a>
</p>

## Rethink application development

RTNQ is an open-source framework that brings managed state, versioned business actions and a unified Timeline into ordinary Python applications.

Instead of rebuilding temporal infrastructure for every application, developers can work with supported business logic through four explicit modes:

| Mode | Purpose |
| --- | --- |
| **LIVE** | Execute an action and record its managed changes. |
| **REPLAY** | Verify recorded execution against its original parent state. |
| **SIMULATE** | Explore alternative outcomes in an isolated scenario. |
| **CORRECT** | Preview and reconcile supported historical changes in a new revision while preserving original history. |

## Explore the first public Alpha

[RTNQ 0.1.0a1](https://github.com/rtnq-dev/rtnq/releases/tag/v0.1.0a1) is available under the Apache License 2.0.

Use Python 3.12 or later in an isolated virtual environment.

```sh
python -m pip install rtnq==0.1.0a1
rtnq new my_application
cd my_application
rtnq check
rtnq run
rtnq studio
```

RTNQ Studio provides local tools for inspecting timeline history, managed models, actions and diagnostics. Additional temporal operations require explicit configuration.

**Alpha notice:** RTNQ is experimental software for trusted local development and non-sensitive data. APIs may change. It is not a production-ready platform or a sandbox for arbitrary Python code.

## Build with us

- [Try your first temporal application](https://github.com/rtnq-dev/rtnq/blob/v0.1.0a1/examples/first_temporal_application.py)
- [Read the getting started guide](https://github.com/rtnq-dev/rtnq/blob/main/docs/guides/getting-started.md)
- [Join the RTNQ community](https://github.com/rtnq-dev/rtnq/discussions)
- [Report reproducible issues](https://github.com/rtnq-dev/rtnq/issues)
- [Explore the roadmap](https://github.com/rtnq-dev/rtnq/blob/main/ROADMAP.md)
- [Contribute](https://github.com/rtnq-dev/rtnq/blob/main/CONTRIBUTING.md)

For security reports, follow our [security policy](https://github.com/rtnq-dev/rtnq/blob/main/SECURITY.md). For general inquiries: contact@rtnq.dev.

---

RTNQ / Rethink · [rtnq.dev](https://rtnq.dev)
