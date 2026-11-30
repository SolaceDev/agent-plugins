# Implement Mode

Generate a complete, runnable Maven project for the Solace Java API from a confirmed design summary. The canonical output is TWO classes (a Publisher and a Subscriber, or a Requestor and a Replier) plus the shared `SolaceConnectionConfig` helper in ONE Maven project (one project, multiple mains). Each class is a near-verbatim adaptation of its reference sample. Near-verbatim adaptation of two samples is more reliable than merging them into one program, and a real deployment lifts each class into its own service or project.

Implement mode is NOT only for the canonical shape. A web app, a dashboard, a service, or any embedded shape where the Java API layer lives inside a larger application follows the SAME steps: the same door question, the same leaf wiring for the messaging layer, the same generation outputs, and the same verification. Building an off-catalog shape never waives a step in this file.

Work through the steps in order. Read this file's grounding links only as each step needs them. Link the canonical doc and state the decision in one line, never paraphrase doc content. Resolve every dependency version at generation time; pin nothing in skill content (SKILL.md Invariant 3).

**Coverage.** Implement mode generates all five Java API leaves on all three doors. The base shape is non-blocking on the pub/sub leaves (the non-blocking `publish()`, and `receiveAsync()`), with the blocking requestor on Request-Reply (Direct); the Custom door offers the blocking publish and receive shapes. Every run ends in a `verify.sh` run (Step 5), or in its compile-only fallback when no real broker values are present.

## Generation outputs: the file contract

Every Implement run writes ALL of these as generation output, on every app shape. None of them is gated on consent, and none of them waits for the end of the session:

1. The generated classes for the chosen leaf, plus the shared `SolaceConnectionConfig` helper. Every source file starts with the AI-assisted disclaimer header (Step 4).
2. `pom.xml` with versions resolved per Step 3.
3. The logging config resource (Step 3).
4. `config.example.json` (placeholders) and a `.gitignore` that ignores `config.json` (Step 4).
5. A tailored `solace-verification-checklist.md` at the project root (tailoring rules in Step 6; the WRITE happens here at generation time, like the pom and the classes).
6. A copy of the bundled `maven/scripts/verify.sh` at the project root, plus a generated `verify-hooks.sh` beside it (Step 5), so the verification commands resolve from inside the project.

`maven/scripts/verify.sh` is the one script that JCSMP and the Java API share. It finds the API from the pom dependency, so the copy is the same file for both and takes no API flag.

## Step 0: Ask Quickstart, Solace Suggested, or Custom, before any broker details

This is the FIRST question, and you ask it before you request or accept ANY broker connection details. Ask the developer plainly which of three doors they want: Quickstart, Solace Suggested, or Custom. Ask it as a direct question and wait for the answer. Frame the three doors honestly: Quickstart is a learning and try-it path to see a round-trip work, NOT a deployment target; Solace Suggested is the hardened baseline Solace suggests as a starting point (TLS, dead message queue eligibility, HA failover, separate projects), and Solace suggests it without guaranteeing it is ready for deployment; Custom lets the developer tick exactly which knobs to include (the hardening settings and the blocking shapes) and generates that ticked subset and nothing more. The answer decides WHERE broker connection details belong, and it drives behavior for the rest of Implement mode. Every door generates the same classes for the chosen leaf plus the shared `SolaceConnectionConfig` helper; they differ in where the credential VALUES live: Solace Suggested puts them ONLY in a gitignored `config.json`, while Quickstart reads `config.json` when present and otherwise falls back to command-line arguments; Custom follows the Quickstart convention by default, and `custom-mode.md` says when it drops the command-line fallback.

Three things do NOT answer this question, and none of them waives it:

- **An existing `config.json`**, even one that already holds real credentials. Ask anyway.
- **A running local broker discovered in the environment.** Report what you found, then ask both this question and which broker to target.
- **An app shape larger than the generated two-class project** (a web app, a dashboard, a service). The doors still govern the messaging layer and the credential placement. Ask anyway.

The doors:

- **Quickstart.** Each class builds its connection through the shared `SolaceConnectionConfig` helper, which reads the connection properties from a `config.json` in the working directory when present and otherwise falls back to the command-line arguments (`<host:port> <message-vpn> <client-username> [password]`). Quickstart adds no TLS hardening and has no TLS requirement: it connects with whatever scheme the developer's host carries, and a plaintext `tcp://` dev broker is a normal Quickstart target. Generate the classes without per-stage preview gates. Quickstart output fails fast (the fail-fast rule in Step 4).
- **Solace Suggested.** On the Solace Suggested path, read `solace-suggested-mode.md` and follow the Solace Suggested overlay (the explicit TLS strategy, DMQ eligibility on persistent publishes, HA failover, bounded publisher back pressure, two separate Maven projects, and the `config.json` convention); the leaf and sample mechanics, the Step 4 dispatch, and the fixed `VERIFY:` contract stay here in implement-mode.md and its leaf files. Solace Suggested is TLS-secure by definition: the session is `tcps://` with server-certificate validation, and it REQUIRES a broker that already has TLS configured (Solace Cloud has it out of the box). There is no non-secure variant of this door and no sub-question to ask; the door question stays a clean three-way choice. When the developer's target broker has no TLS configured (for example, a local dev container), say plainly that Solace Suggested requires a TLS-capable broker and offer the two honest alternatives: Custom with the equivalent knobs ticked minus the secure session, or Quickstart for a learning run. Never generate a plaintext session under the Solace Suggested name. The overlay is leaf-agnostic: it rides on whatever `Pattern` leaf the design summary chose and only adds the Solace Suggested deltas. It is what Solace suggests as a hardened baseline, not a guarantee that the output is ready for deployment.
- **Custom.** On the Custom path, read `custom-mode.md` and follow it. Custom opens a SINGLE up-front multi-select checklist of the applicable knobs, captured once, not a sequence of per-knob questions; generation then applies exactly the ticked subset and nothing more. Nothing ticked lands a Quickstart-shaped base app, and each ticked knob layers one delta on top of that floor: a Solace Suggested hardening delta, the admin-provisioned queue, or a blocking shape. `custom-mode.md` owns the leaf-aware checklist content and the knob application; the leaf and sample mechanics, the Step 4 dispatch, and the fixed `VERIFY:` contract stay here in implement-mode.md and its leaf files, exactly as they do on the Solace Suggested path.

State plainly that a real deployment lifts each class into its own service or project. Every door generates the classes in one project, unless the developer is on Solace Suggested or ticks the decoupled-projects knob on Custom. Basic username/password is the only auth this journey generates; ground it in the authentication section of [Messaging Service](https://docs.solace.com/API/API-Developer-Guide-Java/Java-Messaging-Service.md).

## Step 1: Confirm broker access and grounding

With the door chosen, confirm the developer has access to a reachable broker, and confirm WHICH broker they want to target. Confirm that they HAVE one; do NOT ask them to paste connection details into the chat. When Design mode already confirmed broker access in this session (its Step 0), do not re-ask whether a broker exists; ask only WHICH broker to target. A broker discovered in the environment is a fact to report while asking, never an answer. Where the credential VALUES live depends on the Step 0 door: for Solace Suggested they go ONLY into the gitignored `config.json`; for Quickstart they reach the app through a `config.json` when present, otherwise as command-line arguments at run time; for Custom, `custom-mode.md` decides from the ticked knobs whether the command-line fallback stays. The skill itself never needs the values typed into the chat.

If the developer has no reachable broker, route through `prerequisites.md` first, then return here.

Grounding catch-up: if the design summary names a page in its Grounding docs field that this session has not WebFetched, fetch it now before generating against it (SKILL.md Invariant 2).

## Step 2: Establish the design as the input contract

Implement mode works from the unified design summary of eight fields that `design-mode.md` defines: Pattern, Delivery, Access type, Topic, Consumption endpoint, Auth, Broker, Grounding docs. The `Pattern` field is one of the five Java API leaf strings.

The summary is a HARD precondition (the design-contract gate in `java-messaging.md`): Implement mode never proceeds past this step without one, and never invents design values. Exactly three sources satisfy it:

- A summary Design mode confirmed in this session: use it as-is, with no re-confirm.
- An explicit summary the developer supplied in chat (the eight fields or an equivalent statement of them): use it directly. If it omits a derivable field, derive it rather than asking (the topic via the solace-topic-best-practices skill, the queue name via the `q.`-prefixed convention), the same way Design mode does.
- A saved `solace-design.md` in the developer's project: read it, restate it in one line, and proceed on their confirm. A saved summary titled `Solace JCSMP Design Summary` belongs to the JCSMP API: say so and ask whether the developer wants a Java API project from it, then re-confirm it through Design mode, because a JCSMP leaf such as `Request-Reply (Guaranteed)` has no Java API leaf in this skill.

If none of the three exists, route through Design mode (`design-mode.md`) and return with its confirmed summary. The only carve-out is the topology rule in `java-messaging.md`: a mechanical edit to an existing app proceeds without a summary.

## Step 3: Resolve the versions, then write the pom and Maven layout

### Resolve the latest solace-messaging-client version at generation time

Never hardcode a `solace-messaging-client` version in this skill or carry one in your memory. Resolve the latest release from the AUTHORITATIVE Maven Central metadata at generation time:

```bash
curl -s https://repo1.maven.org/maven2/com/solace/solace-messaging-client/maven-metadata.xml \
  | grep -oE '<release>[^<]+</release>'
```

The `<release>` element is the authoritative latest release. Do NOT read the version from the legacy solrsearch index (`search.maven.org/solrsearch`), from a doc page's dependency snippet, or from the upstream samples repository.

If the network query fails (offline, blocked, or the metadata is unreachable), do not guess a version. Ask the developer for the version they want, and tell them that Maven Central was unreachable, so the version is their choice and not a resolved release.

### Write pom.xml and the standard Maven layout by hand

Write `pom.xml` and the standard `src/main/java/<package>/` layout yourself. There is no bundled pom template and no archetype.

- **Single Solace dependency: `com.solace:solace-messaging-client`.** Use the groupId `com.solace` exactly. Do NOT declare `com.solacesystems:sol-jcsmp`: the Java API brings the JCSMP version it needs as its own transitive dependency.
- **Logging: log4j2, resolved like every other dependency; never pinned; never silenced.** The reference samples log through log4j2 (`LogManager`, `Logger`), and the API itself logs through Jakarta Commons Logging. WebFetch [Configuring Logging in the Solace Java API](https://docs.solace.com/API/API-Developer-Guide-Java/Java-API-Logging.md) and follow its log4j2 dependency list: `org.apache.logging.log4j:log4j-api`, `log4j-core`, and `log4j-jcl`, all three at one version. Without `log4j-jcl` the API's own log lines do not reach log4j2. Four rules:
  1. **Resolve, do not pin.** The log4j metadata's `<release>` element can report a pre-release of the next major. Resolve the HIGHEST STABLE 2.x from the metadata's `<versions>` list instead: `curl -s https://repo1.maven.org/maven2/org/apache/logging/log4j/log4j-core/maven-metadata.xml | grep -oE '<version>2[^<]*</version>' | grep -viE 'alpha|beta|rc' | tail -1`. Never copy the version on the doc page.
  2. **Security floor, enforced as a check.** Any `log4j-core` on the classpath MUST be at or above `2.17.1`: versions below it carry the critical Log4Shell vulnerabilities (CVE-2021-44228 family). The `verify.sh` preflight and the verification checklist test this floor; it is a check on the resolved result, never a pin.
  3. **A framework's own backend wins.** When the app is built on a framework that ships its own logging backend, use that backend instead of adding log4j2, and adapt the samples' `LogManager`/`Logger` usage to it. NEVER put two logging backends on one classpath.
  4. **Config file, visible Solace loggers.** Generate `src/main/resources/log4j2.xml` with a console appender, so diagnostics reach stdout. NEVER silence the API's own logging: the `com.solace` and `com.solacesystems` loggers stay at INFO or a lower threshold, because they carry the connect and reconnect diagnostics the developer needs most when something breaks.
- **Java target.** Set `maven.compiler.release` to 11 by default; the samples compile on 11 and up. Check `java -version` first. Solace supports the JDK versions that are in active support (`prerequisites.md`): when the developer's JDK is out of support, tell them and link that file's Supported environments section; do not choose a JDK for them. groupId, artifactId, and package naming are your discretion.
- **Named exec executions.** The pom declares the `exec-maven-plugin` executions the leaf file defines, with the plugin version resolved from its own Maven metadata `<release>`.

Keep this skill version-free. In any illustrative pom snippet, write every dependency version as a placeholder, never a concrete number:

```xml
<dependency>
  <groupId>com.solace</groupId>
  <artifactId>solace-messaging-client</artifactId>
  <version>RESOLVED_AT_GENERATION_TIME</version>
</dependency>
```

## Step 4: Dispatch on the Pattern leaf, then generate the classes

Generation is keyed on the `Pattern` leaf read in Step 2. Read ONLY the leaf file the design chose, and do not read samples for a leaf the design did not choose.

| `Pattern` leaf (verbatim) | Leaf wiring file | Sample pair it reads (base shape) |
|---------------------------|------------------|----------------------|
| `Guaranteed Pub/Sub (single service, exclusive)` | `implement-guaranteed-pubsub.md` | `java-messaging-guaranteed-publisher-sample.java` + `java-messaging-guaranteed-subscriber-sample.java` |
| `Guaranteed Pub/Sub (single service, non-exclusive)` | `implement-guaranteed-pubsub.md` | `java-messaging-guaranteed-publisher-sample.java` + `java-messaging-guaranteed-subscriber-sample.java` |
| `Guaranteed Pub/Sub (fan-out)` | `implement-guaranteed-pubsub.md` | `java-messaging-guaranteed-publisher-sample.java` + `java-messaging-guaranteed-subscriber-sample.java` |
| `Direct Pub/Sub` | `implement-direct-pubsub.md` | `java-messaging-direct-publisher-sample.java` + `java-messaging-direct-subscriber-sample.java` |
| `Request-Reply (Direct)` | `implement-request-reply.md` | `java-messaging-direct-requestor-blocking-sample.java` (or `java-messaging-direct-requestor-sample.java` on the non-blocking variant) + `java-messaging-direct-replier-sample.java` |

**The base shape, and who selects a blocking sample.** The table lists the base shape of each leaf: non-blocking on the pub/sub leaves, and the blocking requestor with the `receiveAsync()` replier on Request-Reply (Direct). The folder also holds a blocking twin for the persistent publisher, both subscribers, and the replier (`*-blocking-sample.java`). Read one ONLY when the developer ticked the matching knob on the Custom door (`custom-mode.md`); the leaf file then carries the blocking wiring. Quickstart and Solace Suggested always generate the base shape. When the developer asks for a blocking shape on one of those two doors, say in one line that the Custom door offers it, and let the developer choose the door again.

**Every leaf also generates the shared connection helper.** Read `java-messaging-solace-connection-config.java` and generate it as a `SolaceConnectionConfig` class in the project. Each class builds its service `Properties` by calling `SolaceConnectionConfig.load(args, APP_NAME).toServiceProperties()` and passes it to `MessagingService.builder(ConfigurationProfile.V1).fromProperties(...)`, rather than setting the host, VPN, username, or password inline. The helper carries its own minimal `config.json` reader, so it adds NO JSON-library dependency.

**Disclaimer header on EVERY generated source file.** Stamp the top of each generated source file (every class, in every shape; the pom is exempt as it is not source) with this exact line: `AI-assisted code. Review before production use.` Directly below it: `See the verification checklist: solace-verification-checklist.md`. Write the two lines as a comment that is the first content of the file, before the `package` statement. Stamp the header AT WRITE TIME, not as a later pass. The reference samples themselves carry NO disclaimer; that rule is the inverse. This rule is SKILL.md Invariant 4.

**Embedded and web-app shapes.** When the Java API layer sits inside a larger application, the chosen leaf's wiring still governs the messaging layer: the same connection helper, the same service, receiver, and publisher listeners, the same `VERIFY:` markers emitted through a stdout-reaching `trace(...)`, and the disclaimer header on every generated file, messaging or not. The `VERIFY:` markers are NOT demo harness.

**Write the verification artifacts in this same step.** Alongside the classes and the pom, write the tailored `solace-verification-checklist.md` at each project root (Step 6), `config.example.json`, `.gitignore`, a copy of the bundled `maven/scripts/verify.sh` at each project root, and the generated `verify-hooks.sh` (Step 5 defines its contract). A session that ends early still leaves the checklist and the verify entry points in the project. Make the `verify.sh` copy with a read-and-redirect, `cat "<skill directory>/references/maven/scripts/verify.sh" > verify.sh && chmod +x verify.sh`, where the skill directory is the one announced when this skill loaded. Do not use `cp` on the bundled file: Claude Code protects the plugin directory and blocks a `cp` that names a file inside it, and a blocked copy pushes the script through a retype that must stay byte-identical. Never edit the bundled script itself.

### Adapting a sample to a variant of its leaf

The samples are grounded REFERENCE for the API idioms, not templates that must be reproduced line for line. Near-verbatim adaptation is the default WHEN the design summary matches the leaf's base shape. When the summary describes a variant, ADAPT the sample's idioms to honor the approved design; do NOT snap the variant back to the sample's default shape, and do NOT frame the deviation as a "conflict" with the skill.

Hold every invariant while adapting: keep the shared connection helper, the service event listeners registered before `connect()`, the publish receipt, receiver state, and termination listeners, explicit single-class imports, the disclaimer header, and the leaf's `VERIFY:` markers. Any NEW named entity the variant introduces must be traceable to a canonical Solace source per Invariant 1: WebFetch the grounding page for it.

**Guardrail: variant versus off-catalog.** Adapt freely WITHIN the chosen pattern family when the change is a topology or reliability knob that the canonical docs ground and that still compiles and emits the leaf's `VERIFY:` markers. If a requirement leaves the Solace topic and queue publish and subscribe model, or needs behavior the canonical docs cannot ground, STOP and tell the developer it is off-catalog rather than inventing it.

**Preserve the marker contract.** A variant adapts the SHAPE, never the marker strings. It MUST still emit its leaf's `VERIFY:` markers, character for character, so the fixed `verify.sh` stages drive it unchanged. Never rename or drop a marker to fit a variant.

**Demo harness is not application logic.** The samples carry demo-harness elements that exist only to make a standalone run observable: the once-per-second stats thread or stats line, the continuous publish loop, and the rotating example payload. When the developer's request describes a real application domain, do NOT carry these into the generated classes: replace the example payload and the publish loop with the application's real messages and triggers, never add a delay or rate limit between sends that the application does not ask for, and keep only the lifecycle pieces the leaf's steps call for (the shutdown hook on both roles, the self-exit on the Publisher). When the request IS a demo or a try-it run, keeping the harness is fine. Two things are NOT demo harness: the `trace(...)` narration method (keep it; applications replace its single body to route narration to their logging or reporting system) and the `VERIFY:` markers, which are emitted through `trace(...)`. The generated `trace(...)` body MUST stay `System.out.println`, so the markers reach stdout; rerouting it is the developer's step after verification. Never treat the logging backend (Step 3) as demo harness.

**Comments follow their code.** The samples' comments carry the documented best practices into the code a developer reads long after this session. A generated class that carries a construct from a sample carries that construct's comment too, with only the names adapted. A dropped construct takes its comment with it. Fresh messaging code with no sample twin that applies a documented practice gets a SHORT comment naming the practice, in the samples' comment style. The one-line comment this skill mandates below (the Quickstart fail-fast posture) always applies on its path.

### Quickstart fail-fast reconnect defaults

On the Quickstart door, do not carry the samples' reconnect-tuning block into the generated classes. The samples raise the reconnect budget with two `properties.putIfAbsent(...)` lines (`TransportLayerProperties.RECONNECTION_ATTEMPTS` and `CONNECTION_RETRIES_PER_HOST`) and carry an HA failover comment block. Quickstart generation OMITS the two lines, their reconnect-budget comment, the HA failover comment lines, and the then-unused `TransportLayerProperties` import, leaving connect and reconnect behavior at the `ConfigurationProfile.V1` defaults, so a wrong host, port, or credential in this learning setup surfaces without a long retry budget. Keep the acknowledgement-window comment that follows the block. Drop ONE short comment at the `MessagingService.builder(...)` site in each generated class stating that posture: connect and reconnect settings are at the API defaults so failures surface quickly; see the [JCSMP Best Practices](https://docs.solace.com/API/API-Developer-Guide-JCSMP/JCSMP-API-Best-Practices.md) page for reconnect tuning beyond Quickstart (the Java API is built on JCSMP).

### Scaffold the config files

Generate two small project files at the project root:

- A committed `config.example.json` that carries placeholder values for the four keys the shared helper reads, spelled as the Java API property names the helper documents. The placeholder values must be obviously fake:

  ```json
  {
    "solace.messaging.transport.host": "tcp://HOST:55555",
    "solace.messaging.service.vpn-name": "YOUR_VPN",
    "solace.messaging.authentication.basic.username": "YOUR_USERNAME",
    "solace.messaging.authentication.basic.password": "YOUR_PASSWORD"
  }
  ```

- A `.gitignore` at the project root that ignores `config.json` and `target/`, so the real credential-bearing file and the build output are never committed.

Tell the developer they opt in to the config file by copying `config.example.json` to `config.json` and filling in their real broker values. Both classes then read it from the working directory, so they run from the project root. On two separate projects, each project carries its own `config.example.json` and `config.json`, and each class runs from its own project root. On Solace Suggested, and on Custom with the secure-session knob ticked, the placeholder host is the `tcps://` form that `solace-suggested-mode.md` Step 0 shows, and `config.json` is the only source of the connection details.

## Step 5: Verify with verify.sh, on every shape

Verification is a `verify.sh` run, on every door and every app shape. Step 4 copied `maven/scripts/verify.sh` into the project root and generated `verify-hooks.sh` beside it, so every command below resolves from inside the project. An improvised check (curl against the app's own HTTP API, a manual browser click, or the two classes started by hand) may TRIGGER traffic, but it NEVER renders the verdict: the verdict is the `VERIFY:` markers plus the script's exit code, which is what separates "your code is broken" (exit 1) from "your broker is unreachable" (exit 2). Never fabricate a run result (SKILL.md Invariant 5).

**Live-broker heads-up (every run, every launcher).** Immediately before starting ANY process that will connect to a live broker (a `verify.sh` stage, `java -jar`, a `mvn` run, a run script), print ONE line that names the broker host and states the actual broker-side effects of this run: every durable queue the Subscribers provision (none on a direct leaf or with the admin-provisioned queue knob), one connection per class, and the messages the Publisher or the Requestor sends, scaled to the generated classes (SKILL.md Invariant 6).

### The canonical two-class shape: the fixed stages

The script compiles the project, starts the long-running role first through its named exec execution (`mvn exec:java@subscriber` or `mvn exec:java@replier`), runs the foreground role (`mvn exec:java@publisher` or `mvn exec:java@requestor`, which exits on its own), watches each process's captured output for the stage's `VERIFY:` markers, sends SIGINT to the long-running role to exercise its graceful-shutdown hook, and returns an exit code that classifies the outcome. Pass the connection details as positional arguments, the same `<host:port> <message-vpn> <client-username> [password]` contract the classes use.

| `Pattern` leaf | Stages, in order | What each stage waits for |
|----------------|------------------|---------------------------|
| The three Guaranteed Pub/Sub leaves | `./verify.sh consumer <host:port> <vpn> <user> <pass>`, then `publisher`, then `roundtrip` | `consumer`: `VERIFY: QUEUE_BOUND` in the Subscriber output. `publisher`: `VERIFY: PUBLISH_ACKED` in the Publisher output (it starts the Subscriber first, so it needs BOTH classes). `roundtrip`: `VERIFY: PUBLISH_ACKED`, then a new `VERIFY: MESSAGE_RECEIVED` in the Subscriber output (a message an earlier run left on the durable queue does not count). |
| `Direct Pub/Sub` | `./verify.sh direct <host:port> <vpn> <user> <pass>` | `VERIFY: SUBSCRIBED` in the Subscriber output, then at least one `VERIFY: MESSAGE_RECEIVED`. |
| `Request-Reply (Direct)` | `./verify.sh direct-request-reply <host:port> <vpn> <user> <pass>` | `VERIFY: SUBSCRIBED` in the Replier output, then `VERIFY: REPLY_RECEIVED` in the Requestor output and `VERIFY: REQUEST_RECEIVED` in the Replier output. |

The script also has a `guaranteed-request-reply` stage for JCSMP. It refuses a Java API project with exit 2 and a message, because the Java API has no guaranteed request-reply leaf; never run it here. A persisted request (`design-mode.md`) is a Guaranteed Pub/Sub project, verified with the three guaranteed stages.

**Fan-out.** The fixed stages drive the `subscriber` execution, which is the first service's Subscriber. After the `roundtrip` stage passes, hand back one run command for each further Subscriber (`mvn -q exec:java@subscriber-<service>`), and record in the checklist that those Subscribers are a developer-run check.

**Two separate projects** (Solace Suggested, or the Custom decoupled-projects knob). Run the same stage in the script's two-project mode, from either project's copy, with the role-directory flags instead of the positional arguments: `./verify.sh roundtrip --subscriber-dir <subscriber-project> --publisher-dir <publisher-project>`, or `./verify.sh direct-request-reply --replier-dir <replier-project> --requestor-dir <requestor-project>`. In this mode the script passes NO connection details on the command line: each class reads its own project's gitignored `config.json`, so the broker credentials never appear in a process listing.

**One project without the command-line fallback** (Custom with the secure-session knob ticked and the decoupled-projects knob unticked). The classes read only `config.json`, so do not pass credentials as positional arguments. Use the two-project mode with the one project root given for both roles as an absolute path: `./verify.sh roundtrip --subscriber-dir "$PWD" --publisher-dir "$PWD"`.

### Every other shape: the `app` stage and `verify-hooks.sh`

A web app, an embedded service, or any single-process shape that the fixed stages cannot drive is verified with the `app` stage: `./verify.sh app`. The stage sources the generated `verify-hooks.sh`, which carries the ONLY app-specific facts (how to start the app and how to cause one publish), while the script keeps the universal logic: marker watching, timeouts, environment-signature classification, and the 0/1/2 exit contract. Generation writes `verify-hooks.sh` because the generator just wrote the app and knows both commands:

```bash
# verify-hooks.sh: generated with the project; verify.sh's app stage sources it.
START_CMD='java -jar target/the-app.jar'                                   # starts the app (long-running)
TRIGGER_CMD='curl -s --max-time 10 -X POST localhost:8081/api/orders -d "{\"demo\":1}"'  # causes exactly one publish
READY_MARKER='VERIFY: QUEUE_BOUND'          # marker proving the consuming side is live
PASS_MARKER='VERIFY: MESSAGE_RECEIVED'      # marker proving the round trip
```

Generate `verify-hooks.sh` with ONLY these four assignments. The app stage imports exactly these four names from a child shell and ignores everything else in the file. Give a network trigger its own timeout (the `--max-time` above). Set `READY_MARKER` and `PASS_MARKER` to the chosen leaf's own markers. A curl inside `TRIGGER_CMD` is exactly the right use of curl: it triggers, and the markers judge. On the canonical two-class shape, generate `verify-hooks.sh` too, carrying the classic commands (`START_CMD='mvn -q exec:java@subscriber'`, `TRIGGER_CMD='mvn -q exec:java@publisher'`, or the Replier and the Requestor), so the file documents the same contract everywhere; the fixed stages do not read it.

### Interpret the exit code

- **Exit 0 (stage passes).** The stage milestone appeared in this run and the run tore down cleanly (for the fixed stages that includes a foreground role that exited with status 0 on its own, the `Shutdown signal received` line, and a clean JVM exit, 0 or 130). Advance to the next stage.
- **Exit 1 (code failure).** Compile failed, a marker never appeared, a process died before its milestone, the foreground role exited non-zero, or a run hung and had to be force-killed. Enter the bounded fix loop below. An exit 1 before any process starts is a missing precondition instead (a usage error, or a missing `pom.xml` or `verify-hooks.sh`), and stderr names it: fix that and re-run, without counting it as a fix-loop attempt.
- **Exit 2 (environment failure).** A doc-traceable Solace API connection or authentication signature appeared (the broker is unreachable, or the credentials or the VPN are wrong), or the long-running role was still connecting when the readiness deadline passed and never printed `VERIFY: CONNECTED`. STOP. Do NOT enter the fix loop. The code is not the problem.

**Preflight warnings.** Before any stage, the script prints a `PREFLIGHT WARN:` line for each conformance miss it finds: a missing checklist, a source file without the disclaimer header, a `log4j-core` version below `2.17.1`, a `solace-messaging-client` version that differs from the release Maven Central reports now, and a pom that declares `sol-jcsmp`. The warnings never change the exit code. A missing header, a missing checklist, or a `sol-jcsmp` declaration is a code failure: fix it. A version difference is reported to the developer, not fixed silently.

**Bounded fix loop (exit 1 only).** Diagnose the captured output, fix the code, and re-run the same stage, up to 3 automatic attempts per stage. After the third failure, stop fixing: summarize exactly what you tried across the attempts and what the captured output shows, then hand the decision to the developer. Apply each fix without a confirmation gate, on every door.

**Environment-failure path (exit 2).** Report the environment problem with the matched line from the captured output as evidence, and do NOT modify the code (a working app against a bad broker or wrong credentials must not be "fixed"). The fix is the developer's broker, credentials, or client permissions. Treat the same way an output that shows the broker's certificate is not trusted, a trust store that does not load (a TLS session), or the Subscriber's `Could not bind to queue` error when the client may not create the queue: these are the developer's environment even when the script reports exit 1, so report the line and do not change the code.

**Autonomous run from config.json.** Run `verify.sh` for real instead of handing the commands back ONLY when BOTH conditions hold: a `config.json` is present at each generated project root, AND its values are real, meaning they are NOT the `config.example.json` placeholders (`HOST`, `YOUR_VPN`, `YOUR_USERNAME`, `YOUR_PASSWORD`). The opt-in is filling in real values, not merely copying the example. A `config.json` with real values is the consent: print the heads-up line, then run immediately with NO confirmation prompt.

- **Quickstart, and Custom with the command-line fallback.** Read the four values from `config.json` (`solace.messaging.transport.host`, `solace.messaging.service.vpn-name`, `solace.messaging.authentication.basic.username`, `solace.messaging.authentication.basic.password`) and pass them to `verify.sh` as POSITIONAL arguments. Run the leaf's stages in the order of the table above.
- **Two separate projects, or one project without the command-line fallback.** Use the two-project mode above. Do not extract the `config.json` values into positional arguments. A Solace Suggested run needs a TLS-capable broker.

**Honesty rule (no fabricated runs).** When `config.json` is absent or still holds a placeholder, do NOT fabricate a successful run and do not run a stage. Take the compile-only fallback:

1. From each project root, run `mvn -q compile`. A failure is a code failure: fix it and re-run, up to 3 attempts, then report the evidence and hand the decision to the developer. A dependency that does not resolve because Maven Central is unreachable is an environment failure: report it and do not change the code.
2. The preflight did not run, so run its conformance checks by hand from each project root and record each result in the checklist:

   ```bash
   # every generated .java file carries the disclaimer header
   grep -rL 'AI-assisted code. Review before production use.' src --include='*.java' | sed 's/^/MISSING HEADER: /'
   # the tailored checklist exists
   test -f solace-verification-checklist.md || echo "MISSING CHECKLIST"
   # the pom does not declare sol-jcsmp (the Java API brings it transitively)
   grep -q '<artifactId>sol-jcsmp</artifactId>' pom.xml && echo "SOL-JCSMP DECLARED"
   # the pom carries the release Maven Central reports now (skip and record it when Maven Central is unreachable)
   grep -qF "<version>$(curl -s https://repo1.maven.org/maven2/com/solace/solace-messaging-client/maven-metadata.xml | grep -oE '<release>[^<]+</release>' | sed -E 's/<\/?release>//g')</version>" pom.xml || echo "VERSION DRIFT"
   # every log4j-core on the classpath is at or above the 2.17.1 floor (read the versions this prints)
   mvn -q dependency:list -DincludeArtifactIds=log4j-core -DoutputFile=/dev/stdout
   ```

3. Report the compile and conformance results, then list the exact `verify.sh` commands for the leaf (from the table above, or the two-project form) for the developer to run against their own broker. For an `app`-stage shape, the handed-back command is `./verify.sh app`.

**Close every run with the next steps, stated plainly.** Tell the developer, in order: (1) copy `config.example.json` to `config.json` in each project and fill in their real broker values; (2) then just ask you to verify, and you will run `verify.sh` for them against their broker (naming the host and the side effects first). If they would rather run it themselves, point them at the stage commands above. Step 4 already wrote the tailored `solace-verification-checklist.md`; invite the developer to add their own items in its Your additional items section and to record any skill-undelivered concerns under Developer-owned items.

### Traps to avoid

- **Improvised verdicts.** A connect that does not throw, a `publish()` call that returns, or a curl against the app's own API proves nothing about the round trip, and it loses the exit-code triad. Trigger with whatever fits; judge ONLY by the markers and the `verify.sh` exit code.
- **JCSMP code in a Java API project.** Never import `com.solacesystems.jcsmp` types, never build a `JCSMPSession`, and never declare `sol-jcsmp`. The Java API classes live under `com.solace.messaging`.
- **A blocking sample outside the Custom door.** Quickstart and Solace Suggested generate the base shape. Read a `*-blocking-sample.java` file only for a ticked Custom knob (Step 4).
- **Publishing direct-to-queue instead of pub/sub.** Publish to a topic; let the durable queue carry a topic subscription. See [Publishing Persistent Messages](https://docs.solace.com/API/API-Developer-Guide-Java/Java-PM-Publish.md).
- **DIRECT delivery where Guaranteed is required.** Use the persistent publisher for the guaranteed pub/sub journey. See [Publishing Persistent Messages](https://docs.solace.com/API/API-Developer-Guide-Java/Java-PM-Publish.md).
- **`disconnect()` before `terminate()`.** Terminate the publisher or the receiver with its grace period first, as the samples do; the samples' comments state that `disconnect()` stops them at once and discards their buffers.
- **Hardcoded credentials.** Never inline the host, VPN, username, or password. Every class builds its properties through the shared helper.
- **Hardcoded versions.** Resolve every dependency version at generation time (Step 3); never carry a version from memory, from a doc page snippet, or from the upstream samples repository. The log4j2 `2.17.1` floor is a CHECK on the resolved result, not a pin.
- **Wildcard imports.** Keep every import explicit, as the samples do; never write `import com.solace.messaging.*;`.
- **Running the Publisher before the Subscriber has provisioned the queue.** A persistent message published before the queue subscribes to its topic is dropped and never received. By default the broker still ACKs it, so the Publisher can print `VERIFY: PUBLISH_ACKED` for a message no Subscriber gets; the Publisher sees a NACK only when the client profile rejects messages that match no subscription. Judge the round trip by `VERIFY: MESSAGE_RECEIVED` in the Subscriber output, never by `PUBLISH_ACKED` alone. Run the Subscriber first: `verify.sh` enforces that ordering.
- **Treating a sample as a spec that overrides the approved design.** See "Adapting a sample to a variant of its leaf" above.

## Step 6: Tailor the checklist (written at Step 4) and report

Step 4 writes the tailored `solace-verification-checklist.md` into the generated project as generation output. This step defines the tailoring and adds the end-of-run report in chat. At the end of EVERY Implement run, on every door and every app shape, report the checklist resolution in chat; the emitted file and the report say the same thing.

**1. Resolve each item to its state for this run.** Read `verification-checklist.md` (the master template) and resolve each item to its actual state for the leaf, the door, and the ticked knobs of this run, using the master template's branch notes. Drop an item whose branch note names a leaf that is not this run's leaf. Sort each remaining item into one of the four responsibility groups the master template defines:

- **Delivered by this generation**: this run generated it into the code. Name what was generated (for example the blocking shape of a ticked Custom knob, or the HA reconnect values).
- **Your responsibility (not delivered here)**: this run did not generate it, so it stays the developer's job. The broker-side parts always stay here: a dead message queue on the broker, HA redundancy on the broker, and a trust store of the developer's own when the broker's CA is not public.
- **Verified by the round-trip**: the markers the `verify.sh` stage for this leaf reads.
- **Generation conformance**: the mechanical checks the `verify.sh` preflight reports (the disclaimer header, the logging floor, the version freshness and the `sol-jcsmp` check, the checklist itself), the recorded verify stage and exit code, plus the comments-follow-their-code item, which is checked by reading the generated classes.

An item this run generated lands under Delivered by this generation; the same item on a run that did not generate it lands under Your responsibility. For example the TLS secure-session item is Delivered on Solace Suggested and on Custom with the secure-session knob ticked, and it is Your responsibility on Quickstart and on Custom with that knob unticked.

**2. The emitted file's tailored shape.** Write the emitted file as a Markdown task list (`- [ ]`), ticking only what this run actually checked. It carries the four groups with each item pre-resolved (not the master template's branch notes, which exist only for tailoring), then the two sections carried over from the master template: **Developer-owned items (not delivered by this skill)**, where a consented deviation is recorded, and **Your additional items**. On two separate projects write ONE copy into EACH project root; a single project gets one copy at the project root. The emitted checklist is an artifact, not source, so it carries NO disclaimer header.

**3. Report the same resolution in chat.** Tell the developer what landed under each group and that the tailored `solace-verification-checklist.md` was written into the project. Record the `verify.sh` stage that ran and its exit code in the checklist's Generation conformance group; on the compile-only fallback, record that the run was handed back instead.

## Grounding references

Live `docs.solace.com` `.md` pages (WebFetch on demand):

- [Messaging Service](https://docs.solace.com/API/API-Developer-Guide-Java/Java-Messaging-Service.md)
- [Publishing Persistent Messages](https://docs.solace.com/API/API-Developer-Guide-Java/Java-PM-Publish.md)
- [Consuming Persistent Messages](https://docs.solace.com/API/API-Developer-Guide-Java/Java-PM-Subscribe.md)
- [Creating Queues with the Solace Java API](https://docs.solace.com/API/API-Developer-Guide-Java/Java-API-Create-Queues.md)
- [Publishing Direct Messages](https://docs.solace.com/API/API-Developer-Guide-Java/Java-DM-Publish.md)
- [Consuming Direct Messages](https://docs.solace.com/API/API-Developer-Guide-Java/Java-DM-Subscribe.md)
- [Request-Reply Messaging in the Solace Java API](https://docs.solace.com/API/API-Developer-Guide-Java/Java-API-Request-Reply.md)
- [Configuring Logging in the Solace Java API](https://docs.solace.com/API/API-Developer-Guide-Java/Java-API-Logging.md)
- [Supported Environments for the Solace Java API](https://docs.solace.com/API/API-Developer-Guide-Java/Java-API-supported-environments.md)
- [Java API reference](https://docs.solace.com/API-Developer-Online-Ref-Documentation/pubsubplus-java/overview-summary.md)
- [JCSMP Best Practices](https://docs.solace.com/API/API-Developer-Guide-JCSMP/JCSMP-API-Best-Practices.md)

Public URLs (not docs.solace.com doc pages; use the live URL directly):

- [Java API Release Notes](https://products.solace.com/download/NG_JAVA_API_RN)
- [solace-messaging-client on Maven Central](https://central.sonatype.com/artifact/com.solace/solace-messaging-client)
