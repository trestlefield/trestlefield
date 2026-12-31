![Trestle Field Systems · Engineering & Technology](trestle-field-systems-engineering.svg)

**Trestle Field Systems** is an engineering and technology company specializing in cloud infrastructure, DevSecOps, cybersecurity, site reliability engineering and intelligent IT automation.

Built on more than 12 years of enterprise technology and engineering experience, its leadership background also includes service as a Noncommissioned Officer in Charge (NCOIC) of an Army National Guard Cyber Protection Team. Engineering engagements emphasize clear scope, accountable decisions, careful validation and maintainable solutions.

**Engineering focus:** Cloud and Kubernetes infrastructure · Infrastructure as code · DevSecOps and secure delivery · Reliability engineering and incident readiness · IT automation.

The company develops **KubeBlackbox** for Kubernetes incident investigation and **Tadge**, an AI help desk for small businesses and nonprofits (in private testing).

[Company website](https://trestlefieldsystems.com/) · [Engineering services](https://trestlefieldsystems.com/services.html) · [Engineering notes](https://trestlefieldsystems.com/engineering.html) · [LinkedIn](https://www.linkedin.com/company/trestlefield-systems/)

## Products

| Product | Who it’s for | Status |
| --- | --- | --- |
| [KubeBlackbox](https://trestlefieldsystems.com/products.html#project) | Platform teams investigating Kubernetes failures | [Try the interactive demo](https://trestlefieldsystems.com/kubeblackbox-demo/) |
| [Tadge](https://trestlefieldsystems.com/tadge/) | Small businesses and nonprofits without a dedicated help desk | In private testing |

## KubeBlackbox

KubeBlackbox preserves a timeline of deployment changes and failures so engineers can investigate after the affected pods are gone.

**A rollout cuts the memory limit by 75% and ships a new image. Twenty-four seconds later, Kubernetes reports an out-of-memory kill.** What can the incident timeline establish if the deployment history disappears?

[![Explore a synthetic checkout incident and review its timeline](https://trestlefieldsystems.com/replay.png)](https://trestlefieldsystems.com/kubeblackbox-demo/)

[Run the investigation](https://trestlefieldsystems.com/kubeblackbox-demo/) · [Read the case study](https://trestlefieldsystems.com/engineering.html#incident)

The replay lets visitors explore three synthetic incidents and remove evidence sources to compare prerecorded outcomes. No account or cluster is required.

## Tadge · In private testing

Tadge helps staff troubleshoot printers, Wi-Fi, email and Microsoft 365 in plain language. It uses the team’s guides and remembers what someone has already tried in the conversation. If a printer works for everyone else, for example, Tadge can help the person check whether they joined the guest network instead of staff Wi-Fi.

The optional Windows companion checks the PC and asks for approval before making changes, such as setting the default printer. Staff can share a summary if they need more help.

Public signup isn’t open yet. [Explore an example conversation](https://trestlefieldsystems.com/tadge/).

## KubeBlackbox engineering studies

| Question | Evidence |
| --- | --- |
| Can the recorder change a deployment? | [Kubernetes permissions test](https://trestlefieldsystems.com/engineering.html#access) |
| How do infrastructure requirements change between environments? | [Cloud design tradeoffs](https://trestlefieldsystems.com/engineering.html#infrastructure) |
| What happens when an image signature is checked with the wrong key? | [Release verification](https://trestlefieldsystems.com/engineering.html#delivery) |
| How can operators tell whether collection has resumed? | [Recovery criteria](https://trestlefieldsystems.com/engineering.html#recovery) |

The access checks ran in a disposable Kubernetes cluster. Infrastructure tests used a simulated AWS provider.
