# agent.yaml reference

The file maps 1:1 onto an agent version. `name` is the lookup key: `apply` finds the agent by this exact name.

```yaml
# yaml-language-server: $schema=https://docs.2kw.ai/schemas/agent.v1.json
name: invoice-checker            # required, unique in the organization
description: Checks supplier invoices
model: azure/gpt-4.1             # required (or models); provider/model or a bare model id
# models: [azure/gpt-4.1, openai/gpt-4o]   # instead of model: ordered list, first = default, 1-10 unique
instructions: |
  You verify supplier invoices against purchase orders.
tools: []                        # see below
hitlPolicy: {}                   # optional, see below
skills: []                       # optional skill bindings
```

## Versions and labels

- A change to `model` or `models` (order counts), `instructions`, `tools`, `hitlPolicy`, `options` or `skills` publishes a new version and moves the `latest` label. Runs use `latest` unless a label is named (`agent@prod`). A run that paused is decided with the same label and `#model`: `2kw agents decide agent@prod --response …` (`agent@prod#<model>` if the run used `--model <model>`).
- A change to `description` alone updates the agent without a new version.
- `apply --label prod` also points `prod` at the resulting version.
- The file is the full desired state: a tool removed from the file is removed from the agent.

## Tools

The `file_search`, `web_search`, `web_fetch` and `backbone.*` types have no `name`; `function` tools require one.

| Type | Shape | What it does |
|---|---|---|
| `file_search` | `config: { knowledgeBaseIds: [id, …] }` (an empty list leaves the tool unused) | Searches knowledge bases (`2kw knowledge list --json` for ids) |
| `backbone.extraction` | `config: { schemaIds: [id, …], model?: id }` (an empty list leaves the tool unused) | Extracts fields with a schema (`2kw schemas list --json`) |
| `backbone.document_convert` | no config | Reads attached files as text |
| `backbone.todo` | no config | Keeps a task list while working |
| `backbone.skill` | `skills: ["name", "name@label", "name@3"]` (1–20); a plugin skill is `plugin:skill` | Loads skills on demand (`2kw skills list --json`) |
| `web_search` | no config, or `config: { allowedDomains: [host, …] }` (up to 10 hostnames; a subdomain matches too) | Search the public web through Backbone's EU search. `config.allowedDomains` optionally restricts results. |
| `web_fetch` | no config, or `config: { allowedDomains: [host, …] }` (up to 10 hostnames; a subdomain matches too) | Reads a web page or PDF as text, only at an address that already appeared in the conversation or in an earlier search or page. At most one per agent. |
| `function` | `name`, `endpoint` (http/https), `description?`, `parameters?` (JSON Schema), `secret?`, `annotations?` | Calls a webhook; `secret` signs the call |

Any other `type` (or none) with a `name` is a client tool: the run pauses (exit 4) until the caller runs it and answers the pause with `2kw agents decide … --output <callId>=@<file>` (or `--fail` when it cannot run it), within one hour.

Never author `backbone.tool_search`, `backbone.tool_call`, `backbone.skill_read`, `backbone.skills_apply`, `backbone.deliver` or `backbone.view_image`: they are added at run time, and the API refuses them with `400 NON_AUTHORABLE_TOOL`.

`annotations: { readOnlyHint: bool, destructiveHint: bool, openWorldHint?: bool }` — the first two keys are required when present; they classify the call for the approval policy. `openWorldHint: false` says the tool does not reach outside the system it belongs to (no e-mail, payment network or other company). Set it only where that is true.

## hitlPolicy (approvals)

```yaml
hitlPolicy:
  version: 1                     # optional; must be 1
  default: approve               # allow | approve | block | deny (only tightens)
  classes:
    read: allow                  # allow | approve | block | deny
    write: approve               # allow | approve | block | deny  (allow: see below)
    destructive: block           # approve | block | deny          (never allow)
  tools:                         # keys: exact tool names or * globs (case-sensitive); values lowercase
    "lookup_*": read             # glob → read | write | destructive (class) or approve | deny (action)
    "delete_*": deny
    "erp_post_invoice": allow    # exact name only → allow | ask: the tool's own level (see below)
  connectors:                    # per server_label → read | write | destructive: approve | block
    erp: { write: block }
  conversation_modes:            # optional; both keys required
    offered: [plan, ask, auto]   # must hold plan, and ask when it holds auto; default [plan, ask]
    default: ask                 # one of offered
  judge:                         # optional; notes for the automatic approver, read only where auto is offered
    environment: ["Staging resets nightly"]
    allow: ["Posting drafts"]
    soft_deny: ["Refunds"]
```

Where the deployment offers Always allow, `write: allow`, an exact tool rule `allow` or `ask`, and `connectors` loosen the policy; elsewhere they are refused on save. The most specific level wins: a tool's own level over its connector's, a connector's over `classes`. It never beats a matching `deny` or `block`, Plan mode, a matching `approve` rule, a tool that always needs a person, or the built-in `Bash`. `apply` writes the policy as a new version, which records who saved it.

`approve` pauses the run for a human (exit 3). `block` and `deny` refuse the call; the model is told.

There is no `auto` level. To let the automatic approver take calls off the person, offer the `auto` conversation mode: in it, an `approve` call goes to the approver when it is a read, or when the tool is declared harmless (`destructiveHint: false` and `openWorldHint: false`). Every other `approve` call waits for a person.

## skills (bindings)

```yaml
skills:
  - name: po-matching            # org skill name
    ref: prod                    # label or version number; default latest
```

At most 20, names unique. A name is a lowercase slug, `^[a-z0-9]+(-[a-z0-9]+)*$` (e.g. `po-matching`), or for a skill a plugin installed `plugin:skill` (e.g. `acme:review`), at most 201 characters. Use the name exactly as `2kw skills list --json` shows it.

## Secrets

Write `secret: ${AGENT_UPDATE_PO_SECRET}`. `apply` resolves every `${NAME}` placeholder (uppercase letters, digits and `_`) in any string from the environment and fails listing every missing variable. `export` writes placeholders unless `--include-secrets`.

A literal `${UPPER_NAME}` in any string (instructions, descriptions, tool fields) must be written `$${UPPER_NAME}`, or `apply` treats it as a placeholder. This holds for text you write as well as exported text: `export` writes every stored `${` as `$${`; keep that escape when editing. Escape a placeholder that `apply` reported missing only when the user confirms the text is literal, and never in a `secret` field. Two function tools whose names map to the same `AGENT_<NAME>_SECRET` cannot be exported with redaction — rename one.

A resolved value is masked as `***` in `apply` output when it is used in a `secret` field, or when its placeholder name contains SECRET, TOKEN, PASSWORD, PASSWD, PASS, API_KEY/APIKEY, KEY, PRIVATE, CREDENTIAL or AUTH. Name any placeholder that carries a credential outside a `secret` field accordingly (e.g. `${ERP_API_TOKEN}` inside an endpoint URL).
