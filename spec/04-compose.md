# 4. Composition of fragments

Status: normative.

## Scope

The document that governs a subject can be written as several fragments: a base written with the software, an admission fragment added where it is deployed, overlays added later. This chapter defines how fragments are ordered, how their sections are combined, how a container's section is taken from a grouped document, how the combined document is projected into the match sets a rule engine evaluates, the residual of an observed document against a governing one, the runtime stage that runtime fragments govern, and the lifecycle condition that limits a fragment to one state of its container.

Clause numbers have the form `4.<section>.<n>`.

## 4.1 Fragments

A fragment is a document (chapter 1). Its class is the value of the label `sbob/fragment-class`; its bundle is the value of the label `sbob/bundle`; its version is the value of the label `sbob/version`.

| class | role |
|---|---|
| `base` | the behaviour the software needs wherever it runs |
| `admission` | what the place of deployment adds |
| `overlay` | later additions and withdrawals |
| `runtime` | the behaviour of the container runtime while it sets up a container or enters it, before the program it starts runs |

**4.1.1** A fragment MUST carry one class from the table above when it is part of a bundle.

**4.1.2** A fragment of class `runtime` governs only the runtime stage of a container (4.7). It MUST NOT be combined with fragments of the other classes. Fragments of class `runtime` MUST be combined among themselves by 4.2 and 4.3, and the result is the runtime document of the subject.

## 4.2 Stack order

**4.2.1** Fragments MUST be stacked by class in the order `base`, `admission`, `overlay`. A fragment whose class is not one of these and is not `runtime` (4.1.2) stacks after all of them. Fragments of the same class keep their relative order.

**4.2.2** A composer MUST produce the same combined document whatever order the fragments arrive in. Where two fragments of the same class carry conflicting values for a keyed entry (4.3.6, 4.3.7, 4.3.8), the composer MUST break the tie by a rule that depends only on the content of the fragments.

The reference composer breaks ties by the lower-case hexadecimal SHA-256 of each fragment's JSON encoding, smaller first, and applies the class order of 4.2.1 on top of that order.

## 4.3 Combining sections

Combining takes the fragments in stack order and produces one document. "Later" means later in stack order.

**4.3.1** The combined document MUST have `kind` `RuntimeProfile` and `apiVersion` `profiles.sbob/v1beta1`. It carries no metadata; the metadata of each fragment stays with the fragment.

**4.3.2** The `subject` of the combined document MUST be the `subject` of the last fragment that states one.

**4.3.3** `architectures` MUST be the sorted union of the fragments' architectures.

**4.3.4** `capabilities` and `syscalls` MUST each be the sorted union of the fragments' entries, without duplicates.

**4.3.5** `execs`, `opens` and `endpoints` MUST each be the union of the fragments' entries in order of first appearance, an entry equal to an earlier one being dropped. Two exec entries are equal when `path`, `args`, `envs`, `argsRequired` and unknown fields are equal, an absent and an empty `args` or `envs` counting as equal. Two open entries are equal when `path`, `flags` and unknown fields are equal, an absent and a null `flags` counting as equal and an empty `flags` not. Two endpoint entries are equal when `endpoint`, `methods`, `internal`, `direction`, `headers` and unknown fields are equal, an absent and an empty `methods` counting as equal.

**4.3.6** `ingress` and `egress` entries MUST each be combined by `identifier`: a later entry replaces the whole earlier entry with the same identifier and takes its position; an entry with a new identifier is appended. Entries without an identifier share the empty key, so a later one replaces an earlier one, also within one fragment.

**4.3.7** `rulePolicies` MUST be combined by rule name: a later policy replaces the whole earlier policy for the same rule.

**4.3.8** `imageID` and `imageTag` MUST each be the last non-empty value.

**4.3.9** `seccompProfile` MUST be the last value that is not empty. A value is empty when it is absent, null, or an object whose members are all empty strings, zero, false, null or empty objects. A list, even an empty one, is not empty.

**4.3.10** `identifiedCallStacks` MUST be the union of the fragments' elements in order of first appearance, an element equal as a JSON value to an earlier one being dropped. A value that is not a list MUST be refused.

**4.3.11** The `subtract` section of the combined document MUST be combined from the fragments' `subtract` sections by 4.3.4 to 4.3.6. It MUST be present when at least one fragment carries a `subtract` object, and absent otherwise.

**4.3.12** `matchLabels` MUST be combined per key, a later value replacing an earlier one. `matchExpressions` MUST be the concatenation of the fragments' lists.

**4.3.13** A field unknown to the composer MUST be combined per key, a later value replacing an earlier one.

**4.3.14** Per-container sections MUST be combined per list (`containers`, `initContainers`, `ephemeralContainers`) and per name, each pair of sections by 4.3.4 to 4.3.13 and 4.3.19, in order of first appearance of the name.

**4.3.15** Combining MUST be associative: combining the fragments in steps gives the same document as combining them at once.

**4.3.16** Combining a document with itself MUST give the same document as combining it alone, except for `matchExpressions`, which 4.3.12 concatenates.

**4.3.17** An observation MUST be admitted by the combined document exactly when the union of the fragments' allow sections admits it and the union of their subtract sections does not deny it (2.9), whatever the order of the fragments. A subtract entry in any fragment withdraws a matching allow entry of any other fragment.

**4.3.18** When two endpoint entries are equal except for `extensions` (4.3.5), or a network entry replaces an earlier one with the same identifier (4.3.6), their `extensions` MUST be combined key by key: a key present on one side is kept; a key present on both with values equal as compact JSON is kept once; a key present on both with different values MUST make the composition fail, naming the entry and the key. A composition MUST NOT drop such a key or keep only one of the values.

**4.3.19** `until` MUST be the last value that is present (4.8.8).

```yaml example:merge
fragments:
- class: overlay
  spec:
    capabilities: [CHOWN]
    execs: [{path: /bin/backup, args: [backup]}]
    egress:
    - {identifier: db, ipAddresses: [10.0.0.5], ports: [{name: TCP-5433, protocol: TCP, port: 5433}]}
- class: base
  spec:
    architectures: [amd64]
    capabilities: [NET_BIND_SERVICE]
    execs: [{path: /bin/server, args: [server]}]
    egress:
    - {identifier: db, ipAddresses: [10.0.0.5], ports: [{name: TCP-5432, protocol: TCP, port: 5432}]}
    - {identifier: cache, ipAddresses: [10.0.0.6]}
    rulePolicies:
      namespace-change: {processAllowed: [runc]}
spec:
  architectures: [amd64]
  capabilities: [CHOWN, NET_BIND_SERVICE]
  execs:
  - {path: /bin/server, args: [server]}
  - {path: /bin/backup, args: [backup]}
  egress:
  - {identifier: db, ipAddresses: [10.0.0.5], ports: [{name: TCP-5433, protocol: TCP, port: 5433}]}
  - {identifier: cache, ipAddresses: [10.0.0.6]}
  rulePolicies:
    namespace-change: {processAllowed: [runc]}
```

```yaml example:merge
fragments:
- class: base
  spec:
    execs: [{path: /usr/bin/curl, args: [curl, ⋯⋯]}]
    subtract:
      execs: [{path: /usr/bin/curl, args: [curl, --insecure, ⋯⋯]}]
- class: overlay
  spec:
    subtract:
      execs: [{path: /usr/bin/curl, args: [curl, -k, ⋯⋯]}]
      syscalls: [ptrace]
spec:
  execs: [{path: /usr/bin/curl, args: [curl, ⋯⋯]}]
  subtract:
    execs:
    - {path: /usr/bin/curl, args: [curl, --insecure, ⋯⋯]}
    - {path: /usr/bin/curl, args: [curl, -k, ⋯⋯]}
    syscalls: [ptrace]
```

```yaml example:merge
fragments:
- class: base
  spec:
    egress:
    - {ipAddresses: [192.0.2.1]}
    - {ipAddresses: [192.0.2.2]}
spec:
  egress:
  - {ipAddresses: [192.0.2.2]}
```

## 4.4 Section of a container

**4.4.1** For a document that is not grouped (1.5.1), the section of every container MUST be the whole `spec`, whatever the container's name and kind.

**4.4.2** For a grouped document, the section of a container MUST be the per-container section with the container's name in the list of the container's kind (`containers` for a regular container, `initContainers` for an init container, `ephemeralContainers` for an ephemeral container). It MUST carry `architectures`, `matchLabels` and `matchExpressions` of `spec`, and nothing else of `spec`: neither its behaviour sections nor its `subtract`.

**4.4.3** When the kind of the container is not known, the lists MUST be searched in the order `containers`, `initContainers`, `ephemeralContainers`, and the first section with the name is the section.

**4.4.4** When a grouped document has no section for a container, the container MUST have no section in that document. A verifier MUST NOT take the section of another container in its place.

```yaml example:section
spec:
  architectures: [amd64]
  egress: [{identifier: api, ipAddresses: [10.0.0.5]}]
  subtract: {syscalls: [ptrace]}
  containers:
  - {name: app, execs: [{path: /bin/app}], subtract: {execs: [{path: /bin/app}]}}
  - {name: shared, execs: [{path: /bin/shared-regular}]}
  initContainers:
  - {name: shared, execs: [{path: /bin/shared-init}]}
cases:
- container: app
  kind: container
  section:
    architectures: [amd64]
    execs: [{path: /bin/app}]
    subtract: {execs: [{path: /bin/app}]}
- container: shared
  kind: initContainer
  section:
    architectures: [amd64]
    execs: [{path: /bin/shared-init}]
- container: shared
  kind: ""
  section:
    architectures: [amd64]
    execs: [{path: /bin/shared-regular}]
- container: sidecar
  kind: ""
  section: null
```

## 4.5 Projection

A rule engine evaluates a section through its projection: one match set per field, and the same for the subtract section.

**4.5.1** For `opens[].path`, `execs[].path` and `endpoints[].endpoint`, an entry that contains the one-token or the star MUST be projected as a pattern and every other entry as an exact value. Patterns MUST be deduplicated.

**4.5.2** `capabilities`, `syscalls`, DNS names and addresses MUST be projected as values, whatever characters they contain; their sentinels and patterns are interpreted when matching (2.5, 2.6, 2.8).

**4.5.3** The projection MUST keep, for every exec path, the list of argument vectors of the entries with that path, and for every open path, the sorted union of the flags of the entries with that path (an empty set for entries without flags).

**4.5.4** For each direction, the projection MUST derive from the entries that do not carry a reserved identifier (1.4.9): the DNS names (`dns`, then `dnsNames`), the addresses (`ipAddress`, then `ipAddresses`), for every entry with addresses its addresses with its port keys, and for every entry with names its names, addresses and port keys.

**4.5.5** For each direction, the projection MUST keep, for every entry with a `podSelector`, its pod selector, its namespace selector and its port keys.

**4.5.6** For each direction, the entries with the identifier `host-entity` or `host-entity-resolved` MUST form the host-peer set of that direction (addresses with port keys). The egress entries with the identifier `host-entity-claimed` MUST form the claimed host set, taken from the allow section only.

**4.5.7** Port keys MUST be computed by 2.7. An entry without `ports` or with an empty `ports` list has no port constraint; its port-key set is absent, not empty.

**4.5.8** `rulePolicies` MUST be carried into the projection unchanged.

**4.5.9** The subtract section MUST be projected by 4.5.1 to 4.5.7 into a separate projection, which is absent when the section has no `subtract`.

**4.5.10** A projection MUST NOT share mutable state with the document it was taken from: changing one never changes the other.

**4.5.11** For every open path, the projection MUST keep the union of the processes of the entries with that path, or any process when one of them has no `processes` (1.4.17).

```yaml example:project
spec:
  opens:
  - {path: /etc/passwd, flags: [O_RDONLY]}
  - {path: /etc/passwd, flags: [O_CLOEXEC, O_RDONLY]}
  - {path: /var/log/*}
  egress:
  - {identifier: api, dnsNames: [api.example.com.], ipAddresses: [192.0.2.7], ports: [{protocol: TCP, port: 443}]}
  - {identifier: host-entity, ipAddresses: [192.0.2.1], ports: [{protocol: TCP, port: 10250}]}
opens:
  values: [/etc/passwd]
  patterns: [/var/log/*]
openFlags:
  /etc/passwd: [O_CLOEXEC, O_RDONLY]
  /var/log/*: []
egressDomains: [api.example.com.]
egressAddresses: [192.0.2.7]
egressHost: [{addresses: [192.0.2.1], ports: [TCP-10250]}]
```

## 4.6 Residual

The residual of an observed section against a governing section is what the observed section holds that the governing one does not admit. Tooling uses it to propose additions.

**4.6.1** The residual MUST contain every exec entry of the observed section that no allow entry of the governing section covers and no subtract entry denies. An allow entry covers it when its path matches the observed entry's path (2.2) and its vector matches the observed entry's vector (2.3), the observed strings read as observations. A subtract entry denies it when its path matches and its vector is empty or matches.

**4.6.2** The residual MUST contain every open entry of the observed section whose path no allow open entry matches and no subtract open entry matches. Flags are not compared.

**4.6.3** The residual MUST contain every syscall and every capability of the observed section that is neither listed in the governing section nor in its subtract section.

**4.6.4** The residual MUST NOT share mutable state with either input.

**4.6.5** For 4.6.2, an allow open entry with `processes` matches an observed open entry only for the executables it admits (1.4.16). An observed open entry MUST be in the residual with the processes that no matching allow entry admits; an observed entry without `processes` matches only an allow entry without `processes`.

## 4.7 Runtime stage

A container runtime sets up a container in processes it starts for that purpose. They run with the container's identity (its control group and mount namespace) until the program the container is to run replaces them. Entering a running container repeats this. This section defines which processes of a container belong to that stage and which document governs them.

**4.7.1** A process attributed to a container belongs to the runtime stage of that container when it descends from a container runtime process that runs outside the container's mount namespace and no program replacement has completed on its line of descent from that runtime process down to itself. The checks the kernel makes while carrying out the program replacement that ends the stage belong to the stage.

**4.7.2** Every other process attributed to the container is workload of the container: the process produced by a completed program replacement and every descendant of it. A container runtime run as a program inside the container is workload of that container.

**4.7.3** A process whose line of descent is not known MUST be treated as workload. A verifier SHOULD count such processes.

**4.7.4** Membership in the runtime stage MUST be decided from the line of descent and the program replacement alone. The process name, the path of the runtime's executable, the status of any document and the kind of the container MUST NOT decide it.

**4.7.5** Observations of the runtime stage MUST NOT be recorded into a document of a class other than `runtime`, and MUST NOT be judged against one. A learner SHOULD record them into the runtime document of the container. A verifier MUST judge them against the runtime document when one governs the container; when none does, it MAY exempt them from the rules that depend on a document.

**4.7.6** The runtime stage of each container is its own: the stage of an init container, a sidecar or a regular container, and the stage of every entry into a running container, belongs to the container it sets up or enters.

## 4.8 Lifecycle condition

A container does other things while it starts than once it serves: an entrypoint script runs tools, reads and writes configuration and fetches data, then replaces itself by the program it starts. A fragment can be limited to one state of its container, so that what only the start needs is admitted only while the container starts. This section defines the states of a container, how they are decided, and how the state selects the fragments that are combined.

<!-- fields: LifecycleCondition -->

| field | type | description |
|---|---|---|
| `scope` | string | what the state belongs to: `container` |
| `state` | string | the state in which the fragment applies |

<!-- fields: LifecycleUntil -->

| field | type | description |
|---|---|---|
| `exec` | string | path of the program whose start ends starting, 4.8.7 |
| `serve` | list of ports | ports (1.4) whose first inbound packet ends starting, 4.8.7 |
| `capSeconds` | integer | seconds after the start of the container at which starting ends at the latest, 4.8.7 |

States of the scope `container`:

| state | the container |
|---|---|
| `init` | is an init container that runs to completion |
| `starting` | has started and has not reached the end of starting |
| `running` | has reached the end of starting |

**4.8.1** `when` is a list of conditions. A fragment without `when`, or with an empty `when`, applies in every state. A fragment with conditions applies to a container when every condition holds for it. A condition holds when its `scope` is `container` and its `state` is the state of the container. A condition with another scope, or with a state this version does not define, does not hold.

**4.8.2** The document that governs a container MUST be combined by 4.2 and 4.3 from the fragments of its bundle that apply to it in its current state. A fragment that does not apply MUST be left out of the combination. It is still a fragment of the bundle and is verified and admitted as one (chapter 5).

**4.8.3** `when` MUST NOT appear in a per-container section. A fragment of class `runtime` MUST NOT carry `when`: the runtime document governs the runtime stage (4.7) in every state.

**4.8.4** The combined document MUST NOT carry `when`.

**4.8.5** The state of an init container that runs to completion is `init`. Every other container, including an init container that keeps running beside the others and an ephemeral container, is `starting` from its start and `running` from the end of starting. A container's state MUST NOT return from `running` to `starting`. A restarted container is a new container and starts again in `starting`; a verifier SHOULD report each restart with the number of restarts of that container.

**4.8.6** The start of a container MUST be the start time, as the kernel records it, of the container's first process.

**4.8.7** Starting MUST end at the earliest of:
1. the container's first process, or a process whose parent is the container's first process, completes a program replacement to an executable whose path matches `until.exec` (2.2);
2. the container receives its first inbound packet to a port of `until.serve`;
3. `until.capSeconds` seconds after the start of the container.

**4.8.8** The `until` that applies to a container MUST be taken from the document combined from the fragments of its bundle that carry no `when`, from the container's section where that document is grouped (4.4). A container without an `until` is `running` from its start. An `until` MUST carry `capSeconds`, a whole number greater than zero; an `until` without it MUST be refused.

**4.8.9** The state MUST be decided on the node, from what the verifier observes of the container itself. It MUST NOT depend on information that has to be fetched at the time of the observation, such as the readiness the kubelet reports. Times MUST be measured on a clock that does not jump, such as the kernel's boot-time clock, not on wall-clock time.

**4.8.10** The state MUST be a function of the start of the container, the observations of 4.8.7 with their times, `until` and the current time, and of nothing else. A learner and a verifier MUST decide the state by the same function, so that an observation is learned in the state it is later judged in. Replaying the same input MUST give the same states.

**4.8.11** The state MUST be kept per container instance, identified by the runtime's container identifier, never by namespace, pod or container name.

**4.8.12** A verifier that starts while a container already runs MUST decide its state from what the kernel shows: the start time of the first process (4.8.6), the current executable of the first process and of its children for 4.8.7 item 1, and a listening socket on a port of `until.serve` in the container's network namespace for 4.8.7 item 2. These facts are the observations of 4.8.10 for the time of the restart. Where the verifier cannot read one of them that `until` names, the container MUST be treated as `running`, and the verifier SHOULD count it.

**4.8.13** An alert raised for an observation of a container MUST carry the state the container was in when the observation was judged.

**4.8.14** A learner SHOULD record the observations a container makes while `starting` in a learned document of their own, with the label `sbob/lifecycle-state` set to `starting`, apart from the container's learned document, which holds the observations made while `running`. Where no `until` governs the container, the learner SHOULD end starting at a cap of its own, and SHOULD record what a producer needs to choose `until`: the path of every program the first process and its children replaced themselves with, with its time after the start; the time of the first inbound packet to each port; and, where it is known, the time at which the kubelet reported the container ready.

**4.8.15** A producer SHOULD write a starting fragment as the residual (4.6) of the learned starting document against the learned document of the container, with `when: [{scope: container, state: starting}]`.

```yaml example:lifecycle
fragments:
- class: base
  spec:
    execs: [{path: /usr/sbin/nginx, args: [nginx, -g, daemon off;]}]
    until: {exec: /usr/sbin/nginx, serve: [{protocol: TCP, port: 8080}], capSeconds: 60}
- class: overlay
  spec:
    when: [{scope: container, state: starting}]
    execs: [{path: /docker-entrypoint.sh}, {path: /usr/bin/envsubst}]
governs:
  starting: [/usr/sbin/nginx, /docker-entrypoint.sh, /usr/bin/envsubst]
  running: [/usr/sbin/nginx]
until: {exec: /usr/sbin/nginx, serve: [{protocol: TCP, port: 8080}], capSeconds: 60}
```

## Conformance

A composer conforms to this chapter when it reproduces the examples marked `example:` in this chapter, meets the laws 4.3.15 to 4.3.17 on any input, and agrees with the reference composer on the conformance vectors for combining, section resolution, projection and the lifecycle state (4.8.10).

## Open points

- 4.3.6 replaces an entry without an identifier by the next one without an identifier, also within one fragment, so a fragment with two such entries keeps only the last. Producers SHOULD give every network entry an identifier until this is decided.
- The replacement of a fragment by a newer version of itself (same bundle, class and name, higher `sbob/version`) is carried out by the verifier and is not specified in this version; see chapter 5.
- The residual covers execs, opens, syscalls and capabilities. Network sections and endpoints are not part of it in this version.
- The runtime stage (4.7) is defined for runtimes that start a container's program by a program replacement in a process they started. A runtime that starts it in another way is not covered in this version.
- The tie-breaking rule of the reference composer (4.2.2) depends on the exact JSON encoding of a fragment. A second implementation that wants identical results under conflicting same-class fragments needs that encoding; it is not specified here.
- The lifecycle condition (4.8) defines the scope `container` only. Host states (a host that boots, a host in maintenance) are left to a later version; a condition with the scope `host` does not hold in this version.
- The readiness the kubelet reports is not a source of the state (4.8.9): it needs the API server, and many containers report ready within a second of their start, before their start-up work is done. A learner may record it to help choose `until`.
- The first inbound packet (4.8.7 item 2) is observed per network namespace. In a pod whose containers share one, the packet ends starting for the container whose process receives it.

## Changes from v0.0.4

v0.0.4 had no composition. Everything in this chapter is new.
