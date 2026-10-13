# cofiswarm-docs

Cofiswarm component: `docs`.

- Layout: [REPO-STANDARD-LAYOUT](https://github.com/keepdevops/cofiswarm-docs/blob/main/REPO-STANDARD-LAYOUT.md)
- Migration: [MIGRATION-SPRINTS](https://github.com/keepdevops/cofiswarm-docs/blob/main/MIGRATION-SPRINTS.md)
- Bus topology: [observer-zmq-topology](./observer-zmq-topology.md) — ZMQ carrier flow (ingress :5556 → egress :5557 → observer / WebSocket gateway :8820)

## Paths

Reads no config, state or log paths of its own. Tests use the XDG-shaped
sandbox under `test/standalone/` (`config/`, `share/`, `state/`).

## Test

```bash
./test/scripts/assert-layout.sh docs
```
