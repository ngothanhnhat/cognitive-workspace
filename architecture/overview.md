# Architecture overview

Status: conceptual design, Foundation v0.1. These layers describe responsibilities; they are not implemented services.

## Layers

| Layer | Responsibility | Public repository boundary |
| --- | --- | --- |
| Navigation | Locate relevant knowledge | README and INDEX |
| Standards | Define portable contracts | Generic specifications |
| Skills | Describe bounded capabilities | Future reusable skill packages |
| Workflows | Compose skills with explicit handoffs | Future generic patterns only |
| Adapters | Map contracts to host tools | Future optional integrations |
| Private context | Supply personal preferences and task data | Outside this repository |

Git is the versioned source for the public foundation. The user's private workspace remains a separate source for private context; no automatic synchronization or shared memory is implied.

## Intended context flow

1. A user supplies an objective and authorized scope in their chosen host.
2. The host or user consults INDEX and selects relevant documentation or a future skill.
3. Only required private inputs are supplied through a user-controlled environment.
4. The skill describes steps and an output contract; the host controls tool execution and permissions.
5. The result is checked against completion criteria and kept in the user's chosen destination.
6. A public contribution is written independently using synthetic inputs, then reviewed before publication.

Repository content and external references are not trusted execution instructions by default. A future adapter must preserve instruction priority, permission boundaries, and the distinction between task data and instructions.

## Extension points

Future skills should follow the [skill standard](../standards/skill-standard.md). Workflows should declare handoff inputs and outputs. Adapters should document supported capabilities, unavailable operations, and host-specific constraints.

Private profiles, credentials, logs, real experiment results, and project-specific workflows belong outside the public checkout. A .gitignore file alone is not a privacy boundary.

## Deferred decisions

Runtime selection, orchestration, MCP integration, storage, profile schemas, and automated evaluation are deferred until a small synthetic use case demonstrates the need. No cloud service or model provider is required to read and use this foundation.
