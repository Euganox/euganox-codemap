# codemap

Turns the code in a repository into business-level markdown: what each function does, in plain language,
with who calls it and what it calls. The output is a folder of `.md` files in your repo that a
knowledge base, an agent or a person can search. It runs as a GitHub Action (a Docker image with the CLI
inside) or directly from the command line.

```
source ──> tree-sitter parse ──> call graph ──> relevance score ──> business vocabulary (1 LLM call)
       ──> function descriptions (top-down, one call tree per LLM call) ──> overview docs ──> markdown
```

The parsing, call graph, scoring, prompts and summarisation logic are [awslabs/codekb](https://github.com/awslabs/codekb)
code, copied unmodified into `codekb_upstream/` (Apache-2.0; see "Upstream code" below). What is ours: the LLM client (any
OpenAI-compatible gateway instead of Bedrock), local storage instead of S3, the cache, the markdown
output, the config file and the Action.

**What it does not do.** Call relationships are found by name resolution inside one source. Calls that
cross a process boundary (an HTTP request to another service, a job put on a queue) are not linked, and
neither are calls through dynamic dispatch. The generated pages say so. Treat "Called by" as a strong hint,
and an empty one as "none found", not "none exist".

## Use it as a GitHub Action

**A repository with one service needs no configuration.** Add a workflow and the whole repository is
analysed as one source, named after the repository, with output in `codemap/<name>/`.

```yaml
name: Codemap
on: workflow_dispatch
permissions: { contents: write, pull-requests: write }
jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Euganox/euganox-codemap@v1.0.0
        id: codemap
        with:
          dry-run: true              # parse and estimate first; no LLM calls, nothing written
          budget-usd: 5
        env:
          CODEMAP_LLM_BASE_URL: ${{ secrets.CODEMAP_LLM_BASE_URL }}
          CODEMAP_LLM_API_KEY: ${{ secrets.CODEMAP_LLM_API_KEY }}
          CODEMAP_MODEL: ${{ vars.CODEMAP_MODEL }}
          CODEMAP_PRICE_INPUT_PER_M: ${{ vars.CODEMAP_PRICE_INPUT_PER_M }}
          CODEMAP_PRICE_OUTPUT_PER_M: ${{ vars.CODEMAP_PRICE_OUTPUT_PER_M }}
      - uses: peter-evans/create-pull-request@v8
        if: ${{ !inputs.dry-run }}
        with:
          add-paths: codemap
          branch: codemap/update
          title: "docs: update codemap"
```

The action only writes files. Opening a pull request, committing directly or uploading an artifact is the
next step of your workflow. Use `schedule`, `push` or `workflow_dispatch` triggers: secrets are not
available to pull requests from forks.

### When you need a `.codemap.yml`

Only in two cases. Both are optional; the file can be as small as one line.

**1. A repository that holds several independent services (a monorepo).** Each service must be its own
source. Without a config the whole repository is one source, and the tool links calls by name across it, so
two services that both define a function called `send` get cross-linked. That produces wrong "Calls" and
"Called by" lines and wrong descriptions. The tool does not try to detect this; if your repository has
several services, say so:

```yaml
sources:
  - name: api              # one folder of output per source; becomes the id prefix; letters, digits . _ -
    path: services/api
    exclude: ["migrations/"]
  - name: web
    path: web
```

**2. Extra excludes or a different output folder** for a single-service repository:

```yaml
output: docs/codemap       # default: codemap
exclude: ["**/fixtures/**", "legacy/"]
```

`sources` can be left out; the repository root is then the one source. Patterns are gitignore-style, and
`!` negation and `[abc]` classes are not supported (they are rejected with an error, not ignored).

By default the tool already skips upstream's built-ins (`.git/`, `node_modules/`, `build/`, `dist/`,
virtual environments, `tests/`) plus minified, generated and vendored code (`*.min.js`, `*.d.ts`, `*_pb2.py`,
`*.pb.go`, `vendor/`, `third_party/`, `generated/`). Change the list with `CODEMAP_EXCLUDE_DEFAULT`; add to it
with `CODEMAP_EXCLUDE_EXTRA`.

### Inputs and outputs

| Input | Default | |
|---|---|---|
| `config` | `.codemap.yml` | Config file path. If it does not exist, the whole repository is one source |
| `source` | all | Comma separated source names |
| `dry-run` | `false` | Parse and estimate only |
| `budget-usd` | none | Stop describing after this much, for the whole run (needs the price variables) |
| `budget-tokens` | none | Same, in tokens |
| `skip-overview` | `false` | Never write the four overview documents |
| `overview-threshold` | `0.10` | Rewrite overviews when this share of functions changed |
| `only` | all | Describe only functions under this path (a cheap trial) |
| `fresh` | `false` | Ignore the cache |

Outputs: `partial` (`true` if a budget stopped the run), `tokens`, `usd`, `sources`. Every run also writes a
table of tokens and cost per source to the job summary.

### Full example: every input and setting

```yaml
name: Codemap
on:
  workflow_dispatch:
    inputs:
      dry-run: { type: boolean, default: true }
permissions: { contents: write, pull-requests: write }
jobs:
  update:
    runs-on: ubuntu-latest
    timeout-minutes: 120
    steps:
      - uses: actions/checkout@v4
      - uses: Euganox/euganox-codemap@v1.0.0
        id: codemap
        with:
          config: .codemap.yml            # default; ignored if the file does not exist
          source: ""                      # "api,web" to run only some sources; empty = all
          dry-run: ${{ inputs.dry-run }}  # parse and estimate only: no LLM calls, nothing written
          skip-overview: false            # true = never write the four overview documents
          overview-threshold: "0.10"      # rewrite overviews when this share of functions changed
          budget-usd: "5"                 # stop describing after this much, whole run (needs prices)
          budget-tokens: ""               # same, in tokens
          only: ""                        # describe only functions under this path
          fresh: false                    # true = ignore the cache and describe everything again
        env:
          CODEMAP_LLM_BASE_URL: ${{ secrets.CODEMAP_LLM_BASE_URL }}
          CODEMAP_LLM_API_KEY: ${{ secrets.CODEMAP_LLM_API_KEY }}
          CODEMAP_MODEL: ${{ vars.CODEMAP_MODEL }}                          # required
          CODEMAP_OVERVIEW_MODEL: ${{ vars.CODEMAP_OVERVIEW_MODEL }}        # optional, per stage
          CODEMAP_PRICE_INPUT_PER_M: ${{ vars.CODEMAP_PRICE_INPUT_PER_M }}
          CODEMAP_PRICE_OUTPUT_PER_M: ${{ vars.CODEMAP_PRICE_OUTPUT_PER_M }}
          CODEMAP_OVERVIEW_PRICE_INPUT_PER_M: ${{ vars.CODEMAP_OVERVIEW_PRICE_INPUT_PER_M }}
          CODEMAP_OVERVIEW_PRICE_OUTPUT_PER_M: ${{ vars.CODEMAP_OVERVIEW_PRICE_OUTPUT_PER_M }}
          CODEMAP_CONCURRENCY: "24"       # LLM calls in flight, across all sources
          CODEMAP_SOURCE_PARALLELISM: "4" # sources analysed at once (monorepos)
      - name: Show what it cost
        run: echo "tokens=${{ steps.codemap.outputs.tokens }} usd=${{ steps.codemap.outputs.usd }} partial=${{ steps.codemap.outputs.partial }} sources=${{ steps.codemap.outputs.sources }}"
      - uses: peter-evans/create-pull-request@v8
        if: ${{ !inputs.dry-run }}
        with:
          add-paths: codemap
          branch: codemap/update
          title: "docs: update codemap"
```

Pin an exact release (`@v1.0.0`). There is no `@latest` or `@v1`: the part after `@` must be a real tag. The first
release is `v0.0.1` unless you push `v1.0.0` by hand once.

### Settings (environment variables)

Nothing is hard-coded. See `.env.example` for the full list.

| Variable | |
|---|---|
| `CODEMAP_LLM_BASE_URL`, `CODEMAP_LLM_API_KEY` | Any OpenAI-compatible endpoint (LiteLLM, OpenRouter, ...). Required for a real run |
| `CODEMAP_MODEL` | Model for everything. Required. Per stage: `CODEMAP_SUMMARIZATION_MODEL`, `CODEMAP_BUSINESS_CONTEXT_MODEL`, `CODEMAP_OVERVIEW_MODEL` |
| `CODEMAP_PRICE_INPUT_PER_M`, `CODEMAP_PRICE_OUTPUT_PER_M` | Dollars per million tokens; needed for dollar figures and `budget-usd`. `CODEMAP_OVERVIEW_PRICE_*` for the overview model |
| `CODEMAP_CONCURRENCY`, `CODEMAP_INPUT_TOKEN_BUDGET`, `CODEMAP_MAX_TOKENS` | Throughput and sizes |
| `CODEMAP_EXCLUDE_EXTRA` | Extra exclude patterns for every source |

### What gets written

```
codemap/<source>/
  _business_overview.md  _application_architecture.md  _technology_stack.md  _deployment_architecture.md
  _index.md
  <path/of/source/file>.md         one page per file, one section per function
  endpoints.json                   endpoints the source serves and calls (see below)
  manifest.json                    commit, models, counts, file list
  .cache/                          description cache. Commit it: it is what makes the next run cheap
```

The output is deterministic. An unchanged repo produces byte-identical files and makes no LLM calls. A
commit that changes no analysed code changes nothing, so no pull request. Changing one function
re-describes it and the functions that call it, and nothing else. Page bodies do not contain the commit,
so a pull request touches only the pages whose content changed; the commit lives in `manifest.json`.
Files the tool wrote earlier and no longer produces are deleted; files it did not write are never touched.

Overviews are the expensive, noisy part. They are rewritten only when at least `overview-threshold` of the
functions changed since they were last written, so small changes accumulate rather than rewrite four
documents each time.

**Cost.** Roughly 2,000 tokens per described function on a first run, and nothing for unchanged code
afterwards. The `--dry-run` figure uses those measured averages (about 1,750 input and 250 output tokens per
function); a densely connected codebase costs more, so set a budget. Measured here: a 2,000-function Python service plus overviews cost about $1.50 with a
cheap model.

### Endpoints

`endpoints.json` lists what each source **serves** and what it **calls** over HTTP, plus the queues and topics it
**publishes** to and **consumes** from. Each function page gets a `**Serves:**`, `**Makes requests:**`,
`**Publishes:**` or `**Consumes:**` line. It is read straight from the code: no LLM, no cost, the same bytes
for the same code. Matching one repository's calls to another's endpoints is left to whoever reads the files.

```json
{"schema": 2,
 "serves": [{"method": "POST", "path": "/api/v1/orders/{order_id}", "handler": "place", "file": "orders.py", "line": 8}],
 "calls":  [{"method": "GET", "path": "/validate_limit", "from": "place", "base": "settings.pay_url", "certain": true}],
 "publishes": [{"system": "bullmq", "name": "media-io", "job": "transcribe", "function": "start_transcribe", "file": "enqueue.py", "line": 6, "certain": true}],
 "consumes":  [{"system": "kafka", "name": "orders.created", "function": "on_order", "file": "listeners.py", "line": 3, "certain": true}]}
```

Paths use one spelling for every framework (`:id`, `<int:id>`, `${id}` all become `{id}`). `base` is the part
before the path when it is a runtime value (a setting, an environment variable), kept as evidence. A call whose
URL cannot be read is **kept** with `"certain": false` and the raw expression, never dropped or guessed.

| Language | Serving | Calling |
|---|---|---|
| Python | FastAPI, Flask (router prefixes followed across files) | `requests`, `httpx`, `aiohttp`, including helper functions that take the path as a parameter |
| TypeScript / JavaScript | Express, Fastify, NestJS | `fetch`, `axios` and similar clients |
| Java | Spring MVC | `RestTemplate`, `WebClient`, `@FeignClient` |
| Go | `net/http` (incl. Go 1.22 patterns), Gin, Chi, Echo-style routers | `net/http` client |

### Queues and topics

| System | Python | TypeScript / JavaScript | Java | Go |
|---|---|---|---|---|
| Kafka | kafka-python, aiokafka, confluent | kafkajs | `@KafkaListener`, `KafkaTemplate` | sarama, kafka-go, franz-go |
| SQS / SNS | boto3 | AWS SDK v2 and v3, sqs-consumer | `@SqsListener`, SDK v2 requests | AWS SDK v2 |
| RabbitMQ / AMQP | pika, aio-pika | amqplib | `@RabbitListener`, `RabbitTemplate` | amqp091 |
| BullMQ / Bull | `Queue`, `Worker`, helper functions that take the queue | same, NestJS `@Processor` | | |
| Celery | `@task`, `send_task`, `.delay()` | | | |
| Redis, NATS, Google Pub/Sub, JMS, NestJS microservices | yes | yes | JMS | yes |

`name` is the queue or topic. For SQS and SNS a URL or ARN is cut down to the queue name, so both sides compare
equal. A name that comes from a setting or an argument is kept with `"certain": false` and the raw expression,
never guessed. A library is only read when the file imports it, so a database `session.send()` is not a queue.
A messaging system not in the table is not detected. Checked on real code so far: BullMQ (Python) and SQS/SNS
(Java, Python); the other rows are covered by small synthetic tests only.

Known gaps: routes generated from an OpenAPI file (Spring controllers that implement a generated interface),
routes registered from configuration or in a loop, and message queues. Test files are skipped.

## Command line

```bash
uv sync
cp .env.example .env                              # set the gateway and models

uv run codemap update --dry-run                   # config-driven, like the Action
uv run codemap update --source api --budget-usd 2
uv run codemap run ../some/repo --name demo       # one-off, no config file
uv run pytest                                     # offline, no LLM calls
```

Exit code `2` means a budget or the circuit breaker stopped the run early, or more than 1% of functions got
no description (`CODEMAP_MAX_UNDESCRIBED_FRACTION`); the output is partial and a re-run continues from the
cache. A handful of undescribed functions is reported in the job summary and retried next run, and does not
fail the run.

## Docker

```bash
docker build -t codemap .
docker run --rm -v "$PWD:/github/workspace" -w /github/workspace \
  -e CODEMAP_LLM_BASE_URL -e CODEMAP_LLM_API_KEY -e CODEMAP_MODEL \
  codemap action .codemap.yml --dry-run
```

## Layout

| Path | |
|---|---|
| `action.yml`, `Dockerfile`, `entrypoint.sh` | The Action |
| `codemap/` | Our code |
| `codekb_upstream/` | Selected files from awslabs/codekb `backend/src/`, copied byte for byte. Keep them unmodified: our changes go in `codemap/` |
| `scripts/` | `boundary_census.py`, `export_kb.py` |
| `.github/workflows/image.yml` | Test, smoke-test the image, then publish it to Docker Hub and cut a semantic-version release |

How our code meets upstream's without editing it:

- `shims.py` registers stand-ins for the upstream modules that need AWS (`persistence.knowledge_base_manager`,
  `service.codekb_service`) and for `strands`, before upstream is imported.
- `summarize.py` subclasses upstream's `TopDownSummarizer` and `RepoBusinessContextExtractor` and
  overrides only `_call_bedrock`. Prompts, packing, batching, retries and JSON recovery are upstream's.
- `local_service.py` implements the six `CodeKBService` methods the summarizer calls.
- `env.py` maps `CODEMAP_*` to upstream's `CODEKB_*` variables; setting `CODEKB_*` directly still works.
- `overview.py` uses upstream's four overview prompts; `exploration.py` builds the report they read, in
  place of upstream's tool-using agent.
- `llm.py` replaces the Bedrock Guardrail with a regex scrub of obvious credentials. It is not exhaustive:
  do not run this on a repository with secrets committed.

## Versions and releases

Every push to `main` that passes the tests and the image smoke test publishes a release, with no manual step.
The version comes from commit messages since the last tag ([Conventional Commits](https://www.conventionalcommits.org)):

| Commit | Bump | Example |
|---|---|---|
| `fix: ...` (or anything else) | patch | `v1.2.3` to `v1.2.4` |
| `feat: ...` | minor | `v1.2.3` to `v1.3.0` |
| `feat!: ...` or a `BREAKING CHANGE:` footer | major | `v1.2.3` to `v2.0.0` |

The release is a GitHub release and tag `vX.Y.Z` with a generated changelog, and the image is pushed to Docker
Hub as `andreieuganox/codemap:X.Y.Z` and `:latest`. Pull requests build and smoke-test the image but publish
nothing. The workflow needs the repository secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`.

## Upstream code

`codekb_upstream/` is a copy of selected files from [awslabs/codekb](https://github.com/awslabs/codekb)
`backend/src/` (commit `a3cebdfcd7b8378a1595299ec49017e676711f83`, taken 2026-11-28), committed here and
used as it is. The tool imports it directly; our own code is in `codemap/`.

Keep those files unmodified, so the copy can still be compared with upstream. To see what upstream changed,
clone awslabs/codekb and run `diff -ru <clone>/backend/src codekb_upstream` (files we did not copy will show as
only in upstream).

If you update the copy, these are the places most likely to break, because we depend on upstream internals: the `CodeKBService`
methods used by `topdown_summarizer.py` (`local_service.py`); the `_call_bedrock` signatures
(`summarize.py`); `analyze_space(...)` and `FlowAnalyzer._call_graph` / `_reverse_call_graph`
(`cache.py`, `exploration.py`, `render.py`); `_DOC_GENERATION_PROMPTS` and `OVERVIEW_DOCUMENTS`
(`overview.py`); and any new upstream import of an AWS package, which needs a stand-in in `shims.py`.
Upstream's description prompt contains a random per-process marker; `summarize.py` replaces it before
hashing so cache keys survive restarts.

## Licence

Apache-2.0, the same as awslabs/codekb. See `LICENSE`. `codekb_upstream/` keeps its own
`LICENSE` and `NOTICE` (Copyright Amazon.com, Inc. or its affiliates), and the image contains them.
