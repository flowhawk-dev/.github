<a href="https://flowhawk.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/flowhawk-dev/.github/main/profile/wordmark-dark.svg">
    <img src="https://raw.githubusercontent.com/flowhawk-dev/.github/main/profile/wordmark-light.svg" alt="Flowhawk" height="40">
  </picture>
</a>

### [Flowhawk](https://flowhawk.dev): observability and on-call

Flowhawk is observability organised around your business flows, like sign-up and checkout. When one breaks, it tells you which step failed, how many requests it hit and which change most likely caused it, with the traces, logs and issue behind it. It runs on OpenTelemetry and ClickHouse.

An alert from Flowhawk reads like this:

> Checkout is failing in the place-order step. The error rate rose from 0.27% to 17% right after web 1.5.0 was deployed at 21:05, and 121 requests failed. A rollback of web to 1.4.2 is waiting for approval.

If your team has no SRE, Flowhawk mostly sets itself up from your traffic. If it does, flows, alerts and dashboards live as config in git, and on-call and escalation sit next to the telemetry. An agent investigates new incidents, and anything that touches your systems runs only after someone approves it.

**Sending data**

Point any OpenTelemetry SDK or collector at Flowhawk, or keep your Sentry SDK and change its DSN. Our own SDKs add exact flow tags and sampling per flow.

| Language | Install |
| --- | --- |
| Node.js | `npm install @flowhawk/sdk-node` |
| Browser | `npm install @flowhawk/browser` |
| React Native | `npm install @flowhawk/react-native` |
| Python | `pip install flowhawk-sdk` |
| Go | `go get github.com/flowhawk-dev/flowhawk-go` |
| Java and Kotlin | `dev.flowhawk:flowhawk-sdk` on Maven Central |
| Rust | `cargo add flowhawk` |

The .NET, Ruby, PHP and mobile SDKs are on their way to their registries. [Setup per language](https://flowhawk.dev/docs/languages).

**Where it runs**

By default we host it on shared servers in Germany. You can also keep your telemetry in your own ClickHouse (ClickHouse Cloud or your own server), or have us run storage inside your AWS, Google Cloud or Azure account.

**Here on GitHub**

- [examples](https://github.com/flowhawk-dev/examples) has small apps in Node.js, Python, Go, Java, Rust, Ruby, .NET and the browser that send traces, logs and errors to Flowhawk.
- [deploy-check](https://github.com/flowhawk-dev/deploy-check) is a GitHub Action that waits for Flowhawk's verdict after a deploy and fails the job when a business flow got worse ([guide](https://flowhawk.dev/integrations/deploy-check-github-action)).
- [flowhawk-go](https://github.com/flowhawk-dev/flowhawk-go) is the Go SDK.
- [flowhawk-byoc](https://github.com/flowhawk-dev/flowhawk-byoc) holds the Terraform modules that run Flowhawk's storage in your own cloud account.

**Elsewhere**

[Flowhawk](https://flowhawk.dev) · [Try it free for 14 days](https://app.flowhawk.dev/signup?trial=1) · [Live demo](https://app.flowhawk.dev/demo) · [Docs](https://flowhawk.dev/docs/) · [Status](https://status.flowhawk.dev) · [hello@flowhawk.dev](mailto:hello@flowhawk.dev)
