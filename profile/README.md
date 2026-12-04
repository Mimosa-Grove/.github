# Mimosa Grove

Verification instruments for formal specifications. The repositories here are deterministic tools that check Quint specifications and the traces of running systems. They share a trace format and a specification corpus.

| instrument | what | version |
|---|---|---|
| [quint-audit](https://github.com/Mimosa-Grove/quint-audit) | a deterministic linter for [Quint](https://github.com/quint-co/quint) specifications. It decodes quint's parse IR, reports structural findings with spans, severities, suggestions and exit codes; runs at parse cost in CI | 0.2.2 |
| [qocq](https://github.com/Mimosa-Grove/qocq) | turns a [Quint](https://github.com/quint-co/quint) specification into a Gallina file. The Rocq kernel checks every proof. A proved fact holds for every run the specification allows. A statement the tool cannot prove lands in an obligations file, never in an admitted lemma. It covers a documented subset of Quint and refuses the rest by name. | 0.1.0 |
| [quint-checktrace](https://github.com/Mimosa-Grove/quint-checktrace) | a deterministic checker for [Quint](https://github.com/quint-co/quint) specifications. It compares a recorded trace with the spec, evaluates your named invariants with quint's own evaluator at every recorded state, and reports pass, fail or error per invariant. It writes a human report and a JSON record for CI. | 0.2.5 |
| [itf-ocaml](https://github.com/Mimosa-Grove/itf-ocaml) | a library for reading and writing [ITF](https://apalache-mc.org/docs/adr/015adr-trace.html) traces in both directions. ITF is the JSON encoding of an execution trace that [Apalache](https://apalache-mc.org/) defines. The library carries its own JSON layer with byte offsets and duplicate-member detection, keeps every integer as decimal text and refuses every shape the format forbids. It depends only on the OCaml standard library. | 0.1.0 |
| [quint-corpus](https://github.com/Mimosa-Grove/quint-corpus) | the corpus of Quint specifications that the Quint instruments check against: 75 entries, 47 first-party, 18 third-party and 10 synthetic. Each entry carries a provenance row with its origin, licence, minimum Quint version and a SHA-256 digest of its bytes. The repository is data, not a tool, and it has no release scheme. | no release |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/mg-pipeline-dark-2.png">
  <img src="assets/mg-pipeline-light-2.png" alt="Deterministic assurance for Quint: audit a specification, prove facts from it, check a recorded trace, record a running system.">
</picture>

## Verification discipline

Every instrument states its contract and proves what it can.

quint-audit's check semantics are written as Quint specs and bounded-model-checked. A mutant counts as killed only when two independent instruments fail it.

Three JSON schemas pin quint-checktrace's checker contract. A regression suite of 134 synthetic specification files ships with quint-checktrace and checks that contract. The gate also replays the original 67 entries of the published [quint-corpus](https://github.com/Mimosa-Grove/quint-corpus) repository, each with a recorded verdict. The gate prints a marker on every exit. A missing marker is a crashed gate, never a pass.

itf-ocaml states a precision boundary and keeps a closed deviation ledger. The 0.1.0 reader refuses every shape that the trace format forbids and every shape it cannot classify. Each accepted deviation has a ledger entry that states the behaviour, the evidence and the reason. The tools read a running system's execution and record it as the ITF file that quint-checktrace checks.

Seven Quint specifications are normative and ship with itf-ocaml. itf-ocaml's continuous integration runs quint-audit and a bounded quint verify over all seven. The test suite prints one result line per cell. A runner that prints no cell output counts as failed.

quint-corpus makes a provenance table the authority for every entry: origin, licence, declared minimum Quint version and a SHA-256 digest of the bytes. A file whose digest does not match the table has changed. An entry with no row never received provenance. Its suite checks the group counts, the digest table and the parse gate of every entry at its declared minimum version. The 67 entries that declare Quint 0.33.1 parse and typecheck under 0.33.1. The eight entries written for 0.34.0 parse under 0.34.0, and 0.33.1 refuses them.

quint-audit and quint-checktrace separate a finding from a could-not-run by exit code. An instrument that cannot run never passes a gate.

## Related tools

[quint-connect](https://github.com/quint-co/quint-connect) and [ocaml-quint-connect](https://gitlab.com/nomadic-labs/ai-harness/ocaml-quint-connect) check your program against the model rather than recording what really happened. Their checks replay model traces through your code with a driver or handler. ocaml-quint-connect can also validate your application's logs against the model. This is conformance testing. The check runs in your process and needs harness code.

That is a different question with a different answer. The check finds where your program disagrees with the design. It does not capture real user sessions.

quint-checktrace works the other way around. It ingests a trace file that the system already produced. It checks that file against the spec. The verdict is one per invariant at every state. Nothing runs inside the checked system. Any program that can emit a trace file is checkable after the fact.

The approaches share the ITF format. Each checker's output is valid input to the other. Mimosa Grove's ITF tooling records the trace. Either checker can consume that file. ocaml-quint-connect can save a conformance failure as an ITF file. quint-checktrace then re-checks it as a regression.

## CI

The tool repositories run continuous integration on GitLab and GitHub Actions. quint-corpus is data. Its suite runs on demand.

## Licence

Each repository carries its own `LICENSE`, generally AGPL-3.0.
