# terraform-cloudflare-lz-template

The starting point for a new [Cloudflare Landing Zone](https://github.com/CloudflareLandingZone/cflz-management)
module, and the guide every module follows. Create a module repository from it
with **Use this template** - see [Adding a module](#adding-a-module). This
repository is not published to the Terraform Registry.

Every Cloudflare resource the landing zone creates is declared in a module. A
module wraps one Cloudflare concern - a zone, a set of DNS records, a WAF entry
point, a tunnel - behind a small, validated set of inputs, and knows nothing
about the repository that calls it: no accounts, no logical keys, no layers, no
customers.

The layers in [cflz-management](https://github.com/CloudflareLandingZone/cflz-management/tree/main/deployment/layers)
are what call them. A layer holds the fleet-shaped view - every zone, bucket or
tunnel in an account, keyed by a logical name - turns those names into real
Cloudflare IDs, and calls a module once per item.

Each module lives in its own `terraform-cloudflare-lz-<module>` repository in the
[CloudflareLandingZone organisation](https://github.com/orgs/CloudflareLandingZone/repositories),
with its own version tags, and is published on the
[Terraform Registry](https://registry.terraform.io/namespaces/CloudflareLandingZone)
as `CloudflareLandingZone/lz-<module>/cloudflare`. A module change is made in its
own repository and reaches the layers only when a layer's `version` is bumped.

Each module documents itself in its variable descriptions and the header
comments of its `locals.tf` and `main.tf`, where the text cannot drift away from
the code. Its README says what it manages, how to call it and what it requires;
this file covers what every module has in common.

## Where a module sits

```text
deployment/accounts/<account>/*.tfvars    what to build, by logical key: zone_key = "primary"
        │                                 (cflz-management)
        ▼
deployment/layers/<layer>/                resolves keys to IDs, applies platform defaults,
        │                                 runs preflight.tf, calls the module with for_each
        │   module "x" { for_each = ..., zone_id = "<32 hex>" }
        ▼
terraform-cloudflare-lz-<module>          one resource group: validates, normalises,
        │                                 declares resources, outputs IDs
        ▼
cloudflare/cloudflare provider            configured by the layer, never by the module
```

## The modules

| Module | Called by layer | Manages |
|---|---|---|
| `account_governance` | `account_governance` | Account members, user groups and their memberships |
| `account_list` | `lists` | One account-level IP, ASN or hostname list, and optionally its rows |
| `account_waf` | `waf` | The account's custom WAF ruleset and its `http_request_firewall_custom` and `http_request_firewall_managed` entry points (Enterprise, account-level WAF entitlement) |
| `ai_gateway` | `ai_gateway` | One AI Gateway and its dynamic routes |
| `authenticated_origin_pulls` | `origin_pulls` | Authenticated Origin Pulls for one zone: settings, zone and per-hostname certificates |
| `bulk_redirect_list` | `bulk_redirects` | One redirect list, and optionally its rows |
| `bulk_redirect_ruleset` | `bulk_redirects` | The account's `http_request_redirect` entry-point ruleset |
| `certificates` | `certificates` | One zone's Universal SSL setting, Total TLS, advanced certificate packs, custom certificates and Origin CA certificates |
| `cache_rules` | `rules` | One zone's `http_request_cache_settings` entry-point ruleset |
| `config_rules` | `rules` | One zone's `http_config_settings` entry-point ruleset (Configuration Rules, such as a per-hostname SSL mode) |
| `d1_database` | `d1` | One D1 database |
| `device_posture` | `device_posture` | Device posture rules and service provider integrations |
| `device_profiles` | `devices` | Cloudflare One Client device settings, the default and custom device profiles, and their Local Domain Fallback lists |
| `dlp_profile` | `gateway` | One custom DLP profile and its detection entries |
| `dns_location` | `gateway` | One Gateway DNS location and its resolver endpoints |
| `dns_records` | `dns` | One zone's DNS records |
| `gateway` | `gateway` | Gateway policies, account settings and the inspection root CA |
| `load_balancer` | `load_balancing` | One monitor, one pool and one load balancer |
| `logpush_job` | `logpush` | One Logpush job |
| `notifications` | `notifications` | Notification policies and the webhook destinations they send to |
| `origin_rules` | `rules` | One zone's `http_request_origin` entry-point ruleset |
| `pages_project` | `pages` | One Pages project, its custom domains and their CNAMEs |
| `queue` | `workers` | One queue, and its consumer where the consuming Worker lives elsewhere |
| `queue_consumer` | `workers` | The consumer of one queue, when the same layer deploys the Worker |
| `r2_bucket` | `r2` | One R2 bucket with its CORS, lifecycle, lock, `r2.dev` and custom domain settings |
| `redirect_rules` | `rules` | One zone's `http_request_dynamic_redirect` entry-point ruleset (Single Redirects) |
| `transform_rules` | `rules` | One zone's `http_request_late_transform` entry-point ruleset |
| `tunnel` | `tunnels` | Tunnels, Cloudflare Mesh nodes, their remote configuration, CNAMEs, virtual networks and routes |
| `turnstile` | `turnstile` | Turnstile widgets |
| `waf` | `waf` | One zone's custom, rate limiting and managed WAF entry points |
| `wan` | `wan` | Magic WAN GRE and IPsec tunnels and static routes |
| `worker_script` | `workers` | One Worker, its routes, custom domains and cron triggers |
| `workers_kv_namespace` | `workers` | One KV namespace, and optionally the pairs Terraform owns |
| `zerotrust` | `zerotrust` | The Zero Trust organisation, identity providers, service tokens, Access groups, policies and applications |
| `zerotrust_list` | `gateway` | One Zero Trust list (hostnames, IPs, URLs, emails, ...) and its entries |
| `zone_base` | `zones` | One zone and its settings (and the legacy `dns_records` input) |
| `zone_rules` | `zones` | One zone's rate plan subscription and bot management |

Module `x_y` lives in `terraform-cloudflare-lz-x-y`. Every module targets the
`cloudflare/cloudflare` provider `~> 5.7`, except `ai_gateway`, which needs
`~> 5.20`. Every module requires Terraform `>= 1.12.0` - see
[Guardrails](#guardrails).

## Rules for use

### Calling a module

- **Pass real IDs, never logical keys.** A module takes `zone_id`, `account_id`,
  a queue's ID, a Worker's name - whatever Cloudflare calls the thing. Turning
  `zone_key = "primary"` into a zone ID is the calling layer's job, through
  `zone_lookup.tf` or a data source of its own.
- **One call per resource group.** A module manages one zone's records, one
  bucket, one gateway. To manage many, the layer calls it with `for_each` over a
  map keyed by a logical key. That key becomes part of every resource address,
  so renaming it destroys and recreates what it manages.
- **Configure the provider in the root.** Modules declare `required_providers`
  and nothing else. The calling root module - a layer, or an example - holds the
  `provider "cloudflare" {}` block and the credential that goes with it.
- **Pin an exact release.** A layer sources each module from the Terraform
  Registry at an exact `version`, or a private fork at a `?ref=` tag, so a
  module change reaches an account only when somebody bumps that pin. Not a
  range: Terraform's lock file records providers, not modules.
- **Read the variable descriptions.** They are the documentation: what an input
  does, what it accepts, and what Cloudflare does with it. They are written to
  be read from an editor's hover tooltip.

### Writing or changing a module

- **Keep it agnostic.** A module never takes a logical key, reads a layer's
  variable (`waf_trusted_ip_ranges` belongs to the `waf` layer, not the `waf`
  module), or holds a tenant value. Examples use RFC 5737 addresses, RFC 2606
  domains and placeholder IDs. If a module would not make sense to somebody who
  has never seen `deployment/`, something has leaked into it.
- **No provider blocks, no backends, no data sources.** A module that reads the
  API at plan time cannot be planned offline, and its CI skips the plan
  altogether. Anything that needs a lookup is resolved by the layer and passed
  in as a value.
- **Key collections with `for_each` on a stable key**, not `count` over a list,
  so reordering an input never replaces anything. Use `count` only to switch a
  single optional resource on or off. Name the primary resource `this`.
- **Normalise inputs to what the API returns** - fully qualified names,
  upper-cased record types, Unicode rather than punycode domains - so the plan
  after the first apply is empty.
- **Put every guardrail where it can fire** - see [Guardrails](#guardrails) -
  and prove it does before review: see "Test your guardrails" in
  [CONTRIBUTING.md](https://github.com/CloudflareLandingZone/cflz-management/blob/main/CONTRIBUTING.md#test-your-guardrails).
- **Credentials are inputs, never defaults.** A secret reaches a module from the
  layer, which receives it as a `sensitive` `TF_VAR_` variable. A module never
  reads the environment or a file for one, never ships a default for one, and
  marks any secret it has to output `sensitive`.
- **Document every variable and output.** Each needs a type and a description;
  TFLint enforces both (`.tflint.hcl`).
- **Treat the variable schema as an interface.** Layers pin a version and decide
  whether they can take a bump. A change that makes existing input invalid, or
  changes resource addresses so that something is replaced, is a major
  version - say so, and give the migration.

## How a module works

### Anatomy

Every module has the same files, as this repository does:

| File | Holds |
|---|---|
| `versions.tf` | `required_version` and `required_providers`. Nothing else. |
| `variables.tf` | The input schema: types, `optional()` defaults, descriptions, and every single-field `validation` block |
| `locals.tf` | Normalisation, and mapping the input schema onto provider-shaped values |
| `main.tf` | Resource declarations, plus a `lifecycle.precondition` for every cross-field rule |
| `outputs.tf` | IDs and attributes the calling layer, or another layer by hand-over, needs |
| `examples/basic/main.tf` | A root module that calls `source = "../.."` with literal placeholder inputs - the fixture CI plans |

A large module may split `main.tf` by concern - `gateway` has `settings.tf` and
`certificate.tf` - but the division of labour stays the same.

Two optional additions, used only by `zerotrust` so far:

| Path | Holds |
|---|---|
| `modules/schema/` | A child module that creates nothing and exists to hold a type written once instead of several times, since Terraform has no type aliases. The parent variable is `type = any`; the child types, defaults and validates it. See [CONTRIBUTING.md](https://github.com/CloudflareLandingZone/cflz-management/blob/main/CONTRIBUTING.md#module-conventions) for when to use it. |
| `tests/*.tftest.hcl` | `terraform test` files, run offline against `mock_provider`. CI does not run them yet. |

`zerotrust` declares `access_groups` and `access_policies` as `any` for this
reason: their type is in its `modules/schema/variables.tf`, and every entry is
still converted, defaulted and validated before anything reads it.

### The life of an input

1. The layer builds the module's arguments: real IDs from its lookups, the
   account tree's values, and platform defaults from its `defaults.auto.tfvars`
   filling whatever the account left unset.
2. `variables.tf` rejects anything malformed on its own - a bad enum, an
   out-of-range number, a missing required field - before Terraform builds a
   graph.
3. `locals.tf` normalises what is left and derives the maps the resources
   iterate over, keyed by something stable such as `TYPE/fqdn/content` for a DNS
   record.
4. The resources in `main.tf` check the cross-field rules in their
   `lifecycle.precondition` blocks, then declare what Cloudflare should hold.
5. `outputs.tf` returns the IDs. The layer re-exports what an operator or
   another layer needs, such as `name_servers` or `origin_trust_bundles`.

### Guardrails

A module's guardrails live in two places, chosen by what the check needs to see:

| Check | Where | Why there |
|---|---|---|
| Decidable from one variable: types, enums, ranges, required fields | `validation` in `variables.tf` | Fails before a graph is built, and the message names exactly one input |
| Needs another variable, a local, or a comparison across items: duplicates, one field against another | `lifecycle.precondition` in `main.tf` | Every cross-field rule in one file |

A module with a `modules/schema` child, such as `zerotrust`, keeps the checks that
read a typed value there rather than in its own `variables.tf`. A failure is then
reported against the `module "schema"` block in `main.tf`, naming the entry at
fault, instead of against the caller's input.

The calling layer adds a third place, `preflight.tf`, for checks that span
variables the module never sees - a `zone_key` naming no zone, a guardrail
switch in `defaults.auto.tfvars`. A module does not know those switches exist.

Two Terraform behaviours shape how guards are written:

- **`||` and `&&` short-circuit only from Terraform 1.12.** A guard such as
  `x == null || contains(list, x)` evaluates both sides on anything older, and
  fails on the very null it was meant to skip. That is why every module requires
  `>= 1.12.0`. Where a guard must hold on an older version, write it as a
  conditional: `x == null ? true : contains(list, x)`.
- **A `for` expression that builds a map aborts on a duplicate key** with a
  generic `Duplicate object key` pointing into `locals.tf`. Group with `...`,
  take `[0]`, and report the duplicate through a precondition that names it -
  see `locals.tf` in
  [terraform-cloudflare-lz-zone-base](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-zone-base/blob/main/locals.tf).

### Ordering between resources

Terraform orders resources by their references, so a module never needs
`depends_on` when one resource reads another's ID. The one thing references
cannot express is ordering *across* a `for_each` module call: Terraform treats
`module.x[key]` as depending on everything inside that module. That is why
`queue_consumer` is its own module rather than part of `queue` - a consumer
inside `queue` that names a Worker, where the same layer deploys that Worker and
binds it to the queue, would leave the Worker waiting on itself.

### Testing a module

Every module ships `examples/basic/main.tf`: a root module with a
`provider "cloudflare" {}` block, a `module` block calling `source = "../.."`,
and every input a literal placeholder. Because it only ever creates, a plan of
it makes no API call, so it runs with a dummy token and no state:

```bash
# In a scratch copy of the module repository, never in the working tree
cd <scratch>/<module-repo>/examples/basic
terraform init
CLOUDFLARE_API_TOKEN=offline-plan-no-api-calls terraform plan -refresh=false -lock=false
```

Keep it offline-plannable: no data sources, no variables without a value, and
at least one of each resource the module manages. Make a guardrail fire by
editing the example's inputs in the scratch copy. To test a module through the
layer that calls it, see "The pipeline runs Terraform, not you" in
[CONTRIBUTING.md](https://github.com/CloudflareLandingZone/cflz-management/blob/main/CONTRIBUTING.md#the-pipeline-runs-terraform-not-you).

## CI and versioning

Every module repository carries the same CI. New modules get it from this
repository:

| Job | What it does |
|---|---|
| `terraform fmt` | Formatting, recursive |
| `tflint` | The `recommended` preset plus documented and typed variables and outputs, naming, and pinned versions (`.tflint.hcl`), recursive |
| `terraform init / validate` | The module and every example, with no backend |
| `terraform plan (offline)` | Every `examples/*` directory, with a dummy token. Skipped, with a notice, for a module that declares a data source |
| `secret scan` | betterleaks, plus a strict Cloudflare token-prefix guard |
| `publish version tag` | On a green push to `main`, tags the next SemVer version |

A change to the CI made here reaches new modules only. Copy it to the existing
module repositories as well, or they drift apart.

The version bump is read from the full message of every commit since the last
tag: `#major`, `#minor` or `#patch`, highest wins, and patch when there is none.
A merge commit's body carries its pull request's title, so the keyword can go
there. The first release is always `v1.0.0`. Commit messages carry the keyword
alongside their Conventional Commits type:

| Change | Commit | Tag |
|---|---|---|
| A fix, or an additive change existing inputs keep working across | `fix: ... #patch` | `vX.Y.Z+1` |
| A new input or a new module, still backwards compatible | `feat: ... #minor` | `vX.Y+1.0` |
| An input made invalid, an output removed, or a resource address changed | `feat!: ... #major` | `vX+1.0.0` |

Once a module is published on the Registry, the Registry picks up each new tag
by itself.

## Adding a module

1. **Use this template** to create `CloudflareLandingZone/terraform-cloudflare-lz-<name>`,
   public, with `<name>` in kebab-case (`zone_base` becomes `zone-base`). The
   Registry address follows it: `CloudflareLandingZone/lz-<name>/cloudflare`.
2. Fill in `variables.tf`, `locals.tf`, `main.tf` and `outputs.tf`, and the
   module block in `examples/basic/main.tf`. Change `versions.tf` only if the
   module needs a newer provider than `~> 5.7`, and say why in a comment.
3. Replace this README with the module's own, in the same shape as the other
   module repositories' READMEs: what it manages, a usage block taken from
   `examples/basic`, requirements, examples and versioning. Set the repository
   description to the same one-line summary.
4. Plan the example offline, and prove each new guardrail fails when it should.
5. Merge to `main`. CI tags `v1.0.0`.
6. Publish it on the Terraform Registry: **Publish > Module**, then pick the
   repository. This is needed once per new repository.
7. Add a row to [the table above](#the-modules), in a pull request here.
8. In cflz-management, call it from a layer by its Registry address at that
   version, with `for_each` over the layer's map and real IDs, and add sample
   values to an account tree.

[CONTRIBUTING.md](https://github.com/CloudflareLandingZone/cflz-management/blob/main/CONTRIBUTING.md)
covers the rest of the change: the layer side, the pipeline, and what a pull
request needs to say.

## Licence

Apache License 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE).
