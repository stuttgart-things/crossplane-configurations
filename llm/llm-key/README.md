# llm-key

One virtual key of a [LiteLLM](https://docs.litellm.ai/docs/proxy/virtual_keys)
gateway, from a namespaced `LLMKey` XR: with a budget, a rate limit and a list of
models. The owner reads it in Vault.

```yaml
apiVersion: llm.stuttgart-things.com/v1alpha1
kind: LLMKey
metadata:
  name: snack-voting
  namespace: default
spec:
  owner: user:default/jdoe
  gateway:
    url: https://llm.example.com
  models: [chat-quality, embed-default]
  maxBudget: 5          # US dollars per budgetDuration (30d)
```

`status.vaultPath` is then `llm-keys/users/jdoe/snack-voting`, with
`OPENAI_API_KEY`, `OPENAI_BASE_URL`, `MODELS` and `KEY_ALIAS`.

## How it works

```mermaid
flowchart LR
    S["Secret &lt;xr&gt;-llm-key<br/>generated once"]
    V["Vault<br/>users/&lt;name&gt;/&lt;xr&gt; or groups/&lt;team&gt;/&lt;xr&gt;"]
    L["LiteLLM"]
    O["Owner, Vault login"]
    S -->|1 VaultSecretSet| V
    S -->|2 provider-http, once Vault is Ready| L
    V --> O
```

LiteLLM shows a key only when it creates it. So the key is made here and LiteLLM
gets it last:

- Vault cannot be written: no key exists in LiteLLM. `status.message` says so, and
  the XR goes on by itself once Vault answers.
- LiteLLM cannot be reached: the key is in Vault but does not work yet. The XR is
  not Ready, and the Request is retried.
- Somebody deletes the key in LiteLLM: the same key is registered again.

`type` (`app`, `sandbox`) is only recorded on the key. Limits per type belong to
whoever renders the XR.

### Change and rotate

| Field | Effect |
|---|---|
| `models`, `rpmLimit` | changed on the existing key |
| `maxBudget`, `budgetDuration` | with the next rotation: LiteLLM lets only admins change a budget |
| `rotation` | any other number: a new key in Vault, the old one stops working at once, the spend starts at 0 |

Deleting the Secret `<xr>-llm-key` has the effect of a rotation.

### Deletion

Deleting the XR deletes the key in LiteLLM and every version of the Vault entry.
If LiteLLM is down, the XR is gone first and the `Request` stays until LiteLLM
confirms. Until then the key exists there.

## Where the key is in plain text

- in Vault
- in three Secrets in the namespace of the XR: `<xr>-llm-key`, the data Secret of
  the `VaultSecretSet`, and `<xr>-<id>-response`

Whoever may read Secrets there can read the keys. It is not in the XR, in the
`Request` (which holds `{{name:namespace:key}}` placeholders), in events or in the
provider's log. LiteLLM repeats the key in its answer to the creation; provider-http
replaces it by a placeholder only because `secretInjectionConfigs` may store it, in
`<xr>-<id>-response`. If that Secret could not be written, the answer would be
stored unmasked in `status.response`.

`status.keyAlias` contains 8 digits of the key's SHA-256, which is what LiteLLM
itself uses to identify a key.

## Cluster preconditions

- provider-http 1.0.16 or later with `ENABLE_SECRET_CACHE=false`. With the cache it
  can send an older value of a Secret.
- a KV v2 mount (default `llm-keys`) that the provider-vault `ClusterProviderConfig`
  (default `vault-cluster-secrets`) may write below `users/` and `groups/`
- a provider-http `ClusterProviderConfig` (default `litellm`), see
  [examples/cluster-provider-config.yaml](examples/cluster-provider-config.yaml)

### The login of provider-http

Not the master key. A LiteLLM user with the role `internal_user` may manage only
the keys it created, and its own key can be limited to the routes for that. Both
work without an Enterprise license. Created once, with the master key:

```bash
curl -sS "$LITELLM_URL/user/new" -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H 'Content-Type: application/json' -d '{
    "user_id": "llm-key-orders", "user_role": "internal_user", "auto_create_key": false,
    "models": ["chat-quality", "chat-default", "embed-default"],
    "max_budget": 50, "budget_duration": "30d"}'

curl -sS "$LITELLM_URL/key/generate" -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H 'Content-Type: application/json' -d '{
    "user_id": "llm-key-orders", "key_alias": "llm-key-orders",
    "allowed_routes": ["/key/generate", "/key/update", "/key/delete", "/key/list"]}'
```

The Secret holds `Bearer <that key>`.

- `max_budget` of the user is the ceiling for all ordered keys together. Once it is
  spent, all of them are refused until the period ends.
- `models` of the user is the most an ordered key can get.
- Every ordered key is created with `key_type: llm_api`. Without it, a key of an
  internal user could create further keys.

Checked with LiteLLM v1.115.1.

## Limits

- Two XRs with the same owner and name in different namespaces would write the same
  Vault entry.
- `owner` cannot be changed. Order a new key instead.

## Examples

| File | Purpose |
|---|---|
| `xr-min.yaml` | required fields only |
| `xr.yaml` | key for an app |
| `xr-max.yaml` | every field: key for a Docker Sandbox, owned by a team, rotated once |
