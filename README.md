# Canvacoil CLI

The command-line client for [Canvacoil](https://github.com/canvacoil/canvacoil/blob/main/README.md), the canvas-based agentic
programming IDE.

The CLI talks to the [`runner`](https://github.com/canvacoil/runner) back-end: it sends orders and shows their
progress and results in the terminal. It contains no execution logic of its own — the
runner does the work, the CLI is one way to drive it.

## Place in the system

```
cli ──▶ runner ──▶ workspace / agent execution
```

The CLI is a client of the runner's interface, not a part of it. Anything it can do, the
canvas can do too.

## Responsibilities

- **Authenticate** against a runner instance and keep the session.
- **Submit orders** from the terminal, including arguments and target workspace.
- **Stream progress** so long-running orders are visible while they run.
- **Inspect results**, including past orders and their output.

## Status

Early development. The CLI cannot be installed or run yet, and the command-line surface
described above is not final.

## Development

Setup instructions will be added along with the first implementation. The CLI is expected
to stay thin: if a behaviour needs to know how orders are executed, it belongs in the
runner.

## License

To be defined.
