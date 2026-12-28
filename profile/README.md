<div align="center">
  <img src="https://raw.githubusercontent.com/boxfleet/fleet/main/public/logo.svg" width="104" alt="">
  <h1>Boxfleet</h1>
  <p><strong>Open source tools to run AI agents in a sandbox on Kubernetes, and to see what they do.</strong></p>
</div>

Each agent runs in a [Strands Box](https://github.com/strands-agents/box), under a policy that says what it may do.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/boxfleet/.github/main/profile/how-it-fits-dark.svg">
  <img src="https://raw.githubusercontent.com/boxfleet/.github/main/profile/how-it-fits-light.svg" alt="The operator gives Strands Box a policy. Strands Box permits or denies each request of the agent and sends its decisions to Fleet. The sensor sees the connections of the pod in the kernel and sends what happened to Fleet.">
</picture>

| Project | What it does |
| --- | --- |
| [Strands Box Operator](https://github.com/boxfleet/strands-box-operator) | Runs each agent in a Strands Box on Kubernetes and changes its policy while it runs. |
| [Strands Fleet](https://github.com/boxfleet/fleet) | Shows live what each agent calls and what its policy denies. |
| [Box Sensor](https://github.com/boxfleet/sensor) | Sees each TCP connection of a box in the kernel, also one that goes around Box. |

To test your sandbox settings before you use them, see [boxtester](https://github.com/boxtester-dev/boxtester).

## Start here

- Install the operator with its [quick start](https://github.com/boxfleet/strands-box-operator#quick-start), or run [Fleet with simulated boxes](https://github.com/boxfleet/fleet#quick-start) on your machine.
- Want to help? Pick a [good first issue](https://github.com/search?q=org%3Aboxfleet+is%3Aopen+label%3A%22good+first+issue%22&type=issues).
- Report a vulnerability in private, on the Security tab of the repository.

These projects are not part of Strands Box and have no link to its maintainers.
