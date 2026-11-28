# FAQ — Kubernetes secrets and Keycloak client secrets

cooonfig does not talk to a cluster or to Keycloak. Inputs are plain YAML files. Fetch the live data with `kubectl`, `kcadm.sh`, or `curl`, save it as a YAML mapping, name that file under `inputs`, then copy the fields you need onto the model. Output templates only see the model.

Use one input per dump. A namespace dump and a realm dump are different files and need different input names. Do not name an input `model`.

Render and read the generated files. A missing key prints the literal `<no value>` and still writes the file. Guard a field the output cannot do without with `required`.

```bash
cooonfig --config cooonfig.yaml --input-dir . --output-dir target
```

---

## Kubernetes secrets

### Get the secrets

`kubectl get -o yaml` writes a List. `data` values are base64. That file is the input; do not decode it by hand before cooonfig runs.

```bash
kubectl -n <namespace> get secrets -o yaml > secrets.yaml
```

One namespace per file. A second namespace is a second input:

```bash
kubectl -n <other-namespace> get secrets -o yaml > secrets-other.yaml
```

The document cooonfig reads looks like this:

```yaml
apiVersion: v1
kind: List
items:
  - apiVersion: v1
    kind: Secret
    metadata:
      name: my-app-credentials
    data:
      username: YWRtaW4=
      password: czNjcjN0
      tls.crt: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCg==
```

`kubectl get secrets` with no `-n` uses the context's current namespace. Pass `-n`. Point kubectl at the right cluster first (`KUBECONFIG` or `kubectl config use-context`).

To check one key while you are writing the template:

```bash
kubectl -n <namespace> get secret my-app-credentials \
  -o jsonpath='{.data.password}' | base64 -d; echo
```

`tls.crt` is a multi-line PEM. Leave it in the dump. The template decodes it.

A single Secret (`kubectl get secret <name> -o yaml`) has no `items` array. Either dump the namespace list and match on `metadata.name`, or point the template at `.data` on that one document. The rest of this section uses the list.

### Register the input

```yaml
inputs:
  - name: secrets
    path: secrets.yaml
  - name: secretsOther
    path: secrets-other.yaml
```

`secrets.yaml` is not a template. `{{ }}` inside a secret value is data.

### Decode and place the values

Put this in a model template that runs after any model that computes the secret name you match on. Model templates see the input as `.secrets` and earlier models as `.model`. Inside `range` and `if`, `.` is the current Secret; `$` is the way back.

`b64dec` is the Sprig decoder. Quote every scalar. A key such as `tls.crt` is not an identifier; read it with `index`. A multi-line value is a literal block, indented with `nindent`, not `quote`.

```yaml
# models/secrets.yaml
app:
{{- range .secrets.items }}
{{- if eq .metadata.name "my-app-credentials" }}
  username: {{ .data.username | b64dec | quote }}
  password: {{ .data.password | b64dec | quote }}
  tls.crt: |
{{ index .data "tls.crt" | b64dec | nindent 4 }}
{{- end }}
{{- end }}
```

When the secret name comes from an earlier model, compare against `$.model`:

```yaml
{{- range .secrets.items }}
{{- if eq .metadata.name $.model.app.credentialsSecretName }}
  username: {{ .data.username | b64dec | quote }}
{{- end }}
{{- end }}
```

Guard a key that is absent on some Secrets. Indexing a missing key yields no value, and `b64dec` then fails the run:

```yaml
{{- if index .data "tls.crt" }}
  tls.crt: |
{{ index .data "tls.crt" | b64dec | nindent 4 }}
{{- end }}
```

A second namespace uses its own input name (`.secretsOther.items`) in the same way.

If several Secrets should land on different branches, keep the decoded fields on a flat staging map first, then copy that map into the shape the outputs need in a later model. The later model sees the staging map as `.model.temp.secrets`:

```yaml
# models/secrets-decode.yaml  — runs first
temp:
  secrets:
{{- range .secrets.items }}
{{- if eq .metadata.name "my-app-credentials" }}
    username: {{ .data.username | b64dec | quote }}
    password: {{ .data.password | b64dec | quote }}
{{- end }}
{{- end }}
```

```yaml
# models/secrets.yaml  — runs later
app:
  username: {{ .model.temp.secrets.username | quote }}
  password: {{ .model.temp.secrets.password | quote }}
```

An unmatched name leaves the key unset. The next template prints `<no value>`. Fix the `metadata.name` comparison, or stop the run:

```yaml
username: {{ required "my-app username is required" .model.temp.secrets.username | quote }}
```

`required` treats only nil and `""` as missing. `default` also replaces `0` and `false`.

### Print them from an output template

Output templates see the finished model at the root. They do not see `.secrets`.

```json
{
  "username": {{ .app.username | toJson }},
  "password": {{ .app.password | toJson }}
}
```

Use `toJson` for JSON strings so quotes and `$` stay intact. Use `quote` only when the output file is YAML. Dump the model while debugging with `{{ . | toYaml }}` in a scratch output template.

---

## Keycloak client secrets

### Get the clients

The Admin API returns JSON. cooonfig inputs must be a YAML mapping, so a bare JSON array is rejected. Save a mapping whose list items have `clientId` and `secret`. `secret` is the plaintext client secret. Do not base64-decode it. The client-secret endpoint returns `{"type":"secret","value":"..."}`; store `value` in the `secret` field, not the whole object.

```yaml
clients:
  - clientId: my-namespace.my-service
    secret: "the-plaintext-secret"
  - clientId: my-namespace.other-service
    secret: "the-plaintext-secret"
```

#### kcadm.sh

`--server` is the Keycloak base URL with no trailing slash. If the server is mounted under `/auth`, that prefix is part of the base URL. Log in against the realm that owns the admin user. Query the realm that owns the clients; those can differ (`master` for the login, the application realm for `get clients`).

```bash
kcadm.sh config credentials \
  --server "$KEYCLOAK_URL" \
  --realm "$LOGIN_REALM" \
  --user "$ADMIN_USER" \
  --client admin-cli \
  --password "$ADMIN_PASSWORD"

kcadm.sh get clients -r "$REALM" --fields clientId,secret > clients.json
```

Wrap the array so the file is a YAML mapping. `json.dumps` quotes each value, which keeps a secret that contains `:`, `#`, or quotes valid:

```bash
python3 -c '
import json, sys
print("clients:")
for c in json.load(sys.stdin):
    if not c.get("secret"):
        continue
    print("  - clientId: " + json.dumps(c["clientId"]))
    print("    secret: " + json.dumps(c["secret"]))
' < clients.json > keycloak-clients.yaml
```

When `secret` is missing from the client representation, read `value` from the client-secret endpoint and write that string as `secret`:

```bash
kcadm.sh get clients -r "$REALM" -q clientId="my-namespace.my-service" --fields id,clientId
kcadm.sh get clients/<id>/client-secret -r "$REALM"
```

#### curl

```bash
TOKEN=$(curl -sk -X POST \
  "$KEYCLOAK_URL/realms/$LOGIN_REALM/protocol/openid-connect/token" \
  -d grant_type=password \
  -d client_id=admin-cli \
  -d username="$ADMIN_USER" \
  -d password="$ADMIN_PASSWORD" \
  | python3 -c 'import json,sys; print(json.load(sys.stdin)["access_token"])')

curl -sk -H "Authorization: Bearer $TOKEN" \
  "$KEYCLOAK_URL/admin/realms/$REALM/clients?clientId=my-namespace.my-service"
```

A client with no `secret` field:

```bash
curl -sk -H "Authorization: Bearer $TOKEN" \
  "$KEYCLOAK_URL/admin/realms/$REALM/clients/<id>/client-secret"
```

Use `value` from that JSON as the YAML `secret`.

### Register the input

```yaml
inputs:
  - name: keycloakClients
    path: keycloak-clients.yaml
```

### Match a client and place the secret

Decide the client id in an earlier model, then match it. The id is often a namespace plus a fixed suffix. Quote it.

```yaml
# models/keycloak-clients.yaml  — runs first
keycloak:
  clients:
    myService:
      name: {{ printf "%s.my-service" .model.namespaces.shared | quote }}
```

```yaml
# models/keycloak-clients-secrets.yaml  — runs later
keycloak:
  clients:
{{- range .keycloakClients.clients }}
{{- if eq .clientId $.model.keycloak.clients.myService.name }}
    myService:
      secret: {{ .secret | quote }}
{{- end }}
{{- end }}
```

Deep-merge fills `keycloak.clients.myService.secret` in beside `name`. A later model does not have to repeat `name`.

Repeat the `if` for each client you need. A `clientId` that matches nothing is ignored. A model name that matches nothing stays empty and prints `<no value>` in the output. Compare the strings, including the namespace prefix.

### Print the secret from an output template

```json
{
  "clientSecret": {{ .keycloak.clients.myService.secret | toJson }}
}
```

```yaml
clientSecret: {{ .keycloak.clients.myService.secret | quote }}
```
