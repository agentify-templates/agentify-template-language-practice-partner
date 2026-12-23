# agentify-template-language-practice-partner

**Language practice partner.** Learners share their streaks and the funniest corrections.

| | |
| --- | --- |
| Framework | LangGraph (descriptor `langgraph`) |
| Channels | Website chat |
| Runs on | Amazon Bedrock AgentCore, in your own AWS account |
| Suggested model | Claude Haiku 4.5 on Amazon Bedrock (`us.anthropic.claude-haiku-4-5-20251001-v1:0`) |

Create it from https://agentify.fyi/templates/language-practice-partner

## What you will be asked

When you create the project, Agentify asks for:

- Target language
- Learner level
- Native language

Agentify writes your answers into the agent's system prompt. The prompt is not
in this repository: `prompts/system.md` is a generic placeholder.

## Suggested model

Claude Haiku 4.5 on Amazon Bedrock on Amazon Bedrock (`us.anthropic.claude-haiku-4-5-20251001-v1:0`), through Agentify's reserved
`bedrock-default` binding. Pick another model in Agentify; the code does not change.

## Deploy with Agentify

1. Open https://agentify.fyi/templates/language-practice-partner and sign in.
2. Click **Use this template** and answer the questions above. Agentify makes your
   own copy of this repository and creates the project with the prompt filled in.
3. Deploy. Later pushes to `main` deploy again.

## No keys or secrets

This repository holds no keys, tokens, account ids or secrets, and no `.env`
file. Add credentials in Agentify; they stay in its secret store and reach the
agent as environment variables. The `no-secrets` workflow runs gitleaks on
every push and pull request and fails if anything looks like a key.

## How the agent works

A LangGraph agent scaffolded by Agentify. An agent node and a tool node sit in
a state graph, the graph runs up to 25 steps per turn, and a
checkpointer resumes the thread the next turn of the session arrives on.

### Layout

- `app/graph.py`: the entry point the container runs.
- `Dockerfile`: the container definition AgentCore runs (Python 3.12, LangGraph 1.2.11).
- `agentify.yaml`: the Agent_Manifest: prompts, Model_Binding, secret references.

### Prompts

Edited in Agentify and written to `agentify.yaml`:

- `system`: standing instructions, applied on every turn. Required.
- `graph.routing`: how the agent node should choose between answering and
  handing off to the tool node.
- `memory.recall`: how earlier turns of the session should be weighed. Added
  only on turns that have history, so a first turn is not told to remember
  something that does not exist yet.

There is no request template to write: the caller’s prompt is appended to
graph state as a message rather than interpolated into a template.

### Models

The image installs the Bedrock, Anthropic, and OpenAI integrations; the
Model_Binding in `agentify.yaml` picks which one runs, so switching providers
needs no code change.

### Session memory

On. State is the graph’s: each turn is checkpointed under a thread named by
the invocation’s session, so a follow-up resumes where the last turn stopped.
The in-process checkpointer would lose that thread when AgentCore replaced the
runtime, so turns are also recorded in the AgentCore memory store the generated
template provisions and replayed into a cold thread. Turns are retained for the
configured session lifetime. Deploy without memory and the execution role
carries no memory permission at all.

### Secrets

This repository holds no credential values. Each secret is a Secret_Store
reference by name in `agentify.yaml`; the runtime resolves it and exposes the
value as an environment variable. `TAVILY_API_KEY` is the one this scaffold
reads, and the graph is compiled with a tool node only when a secret is bound
to it.

### Building and deploying

Agentify builds the container image for this agent from its own container
definition, so this repository has no Dockerfile. A Dockerfile added here is
replaced at build time. Push to the tracked branch to deploy.
