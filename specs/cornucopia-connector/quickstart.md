# CONN-CORNUCOPIA-CONNECTOR — Quickstart

## Scenario

A person wants eggs and meat from farms near home and pays with a food assistance card.

## Commands

```sh
uv sync --all-extras
uv run pytest tests
uv run scion-connector check
```

The tests use recorded answers. With the settings of [plan.md](plan.md#settings) the status tool names each configured system.
