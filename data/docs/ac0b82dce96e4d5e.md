Beta

This feature is in [Beta](/aws/en/release-notes/release-types). To enable this feature preview in the workspace, opt into the **Databricks Sandbox** setting in the workspace Previews page. See [Manage Databricks previews](/aws/en/admin/workspace-settings/manage-previews).

Several agent platforms and frameworks can use Databricks Sandbox as the environment where an agent runs its tools. The partner runs the agent loop and model calls. The agent's shell commands, file edits, and code run in a sandbox in your workspace. This keeps model-written code isolated from your application and lets you govern it with workspace permissions, Unity Catalog, and serverless egress control.

## Available integrations

| Partner | What runs in the sandbox | Package or tool | Guide |
| --- | --- | --- | --- |
| OpenAI Agents API and Agents SDK | With the Agents API, the `codex exec-server` executor for a self-hosted session. With the Agents SDK, the shell and filesystem tools of a `SandboxAgent`. | `openai` and `databricks-sdk`, or `databricks-openai[sandbox]` | [Run OpenAI agents in a Databricks Sandbox](/aws/en/compute/serverless/sandbox-openai) |
| Cursor Cloud Agents | A Cursor self-hosted Cloud Agent worker, in My Machines or Team Pool mode. | Cursor CLI and `databricks-sdk` | [Run Cursor agents in a Databricks Sandbox](/aws/en/compute/serverless/sandbox-cursor) |
| LangChain Deep Agents | The shell and filesystem tools of a Deep Agents agent, or a shell tool for any LangChain agent. | `databricks-langchain[deepagents]` or `databricks-langchain[sandbox]` | [Run LangChain agents in a Databricks Sandbox](/aws/en/compute/serverless/sandbox-langchain) |

←✕

| Partner | What runs in the sandbox | Package or tool | Guide |
| --- | --- | --- | --- |
| OpenAI Agents API and Agents SDK | With the Agents API, the `codex exec-server` executor for a self-hosted session. With the Agents SDK, the shell and filesystem tools of a `SandboxAgent`. | `openai` and `databricks-sdk`, or `databricks-openai[sandbox]` | [Run OpenAI agents in a Databricks Sandbox](/aws/en/compute/serverless/sandbox-openai) |
| Cursor Cloud Agents | A Cursor self-hosted Cloud Agent worker, in My Machines or Team Pool mode. | Cursor CLI and `databricks-sdk` | [Run Cursor agents in a Databricks Sandbox](/aws/en/compute/serverless/sandbox-cursor) |
| LangChain Deep Agents | The shell and filesystem tools of a Deep Agents agent, or a shell tool for any LangChain agent. | `databricks-langchain[deepagents]` or `databricks-langchain[sandbox]` | [Run LangChain agents in a Databricks Sandbox](/aws/en/compute/serverless/sandbox-langchain) |

## How the integrations work

Every integration follows the same pattern:

1. Your application, or a package that it calls, creates a sandbox with the [Databricks SDK for Python](/aws/en/compute/serverless/sandbox-usage-guide) and waits for it to reach `SANDBOX_STATE_RUNNING`.
2. The agent's tool calls run in the sandbox. Depending on the partner, a worker process in the sandbox connects outbound to the partner's service, or the framework calls the sandbox directly through the Databricks SDK.
3. Your application deletes the sandbox, or stops it if it has persistent storage, when the work is done.

The sandbox doesn't need to accept inbound connections. Your application can run anywhere that can reach your workspace, such as a laptop, a Databricks job, a notebook, or an app built with Databricks Apps.

## Requirements

* Your workspace must meet the [Sandbox prerequisites](/aws/en/compute/serverless/sandbox#prerequisites), including the **Databricks Sandbox** preview.
* You must authenticate the Databricks SDK for Python. See [Databricks SDK for Python](/aws/en/dev-tools/sdk-python).
* You need an account with the partner. Each guide lists the partner-specific requirements.

## Behavior that applies to every integration

* **Identity**: Code in the sandbox calls Databricks APIs and reads `/Workspace` and `/Volumes` as the sandbox's identity, which is the identity that created the sandbox. See [Databricks credentials](/aws/en/compute/serverless/sandbox#databricks-credentials).
* **Networking**: When serverless egress control is enabled for the workspace in a supported region, its network policy applies to outbound connections from the sandbox, including the connection to the partner's service. Allow the partner's domains in the policy. See [Networking](/aws/en/compute/serverless/sandbox#networking).
* **Storage**: To stop and restart a sandbox between turns, enable persistence when you create it. Without persistence, files in the sandbox are lost when it terminates. See [Configure storage](/aws/en/compute/serverless/sandbox-usage-guide#storage).
* **Limits**: A sandbox runs for at most 24 hours after each start, and quotas apply. See [Limitations](/aws/en/compute/serverless/sandbox#limitations).

## Additional resources

* [Databricks Sandbox](/aws/en/compute/serverless/sandbox)
* [Databricks Sandbox quickstart](/aws/en/compute/serverless/sandbox-quickstart)
* [Manage sandboxes with the Databricks SDK for Python](/aws/en/compute/serverless/sandbox-usage-guide)