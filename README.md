# Orin

Orin is an experimental language for describing **what software should do**, separately from the code used to build it.

The goal is to keep a project's important meaning—its purpose, rules, and observable behaviour—clear even when its implementation changes. People define that meaning; AI may help explore implementations, but it should not silently decide important behaviour.

## A small example

Orin describes a password-reset feature like this:

```orin
module: account.password-reset

purpose:
  Let a person recover an account without revealing whether it exists.

rule: reset-token-expiry
  claims:
    - Reset tokens expire after 15 minutes.

rule: reset-token-single-use
  claims:
    - Reset tokens are single-use.
```

The full [password-reset example](examples/password-reset.orin) also makes an important open question visible: what rate limit should apply? That choice affects behaviour, so Orin flags it instead of guessing.

## What Orin is—and isn't

Orin is for durable project meaning: rules, guarantees, domain concepts, constraints, and behaviour people expect to remain true.

It is not a task planner, workflow system, AI prompt framework, or replacement for tools such as Spec Kit or OpenSpec. Those tools can describe how work is organised; Orin describes what the software means.

## Explore the project

- **Read the language:** [Password-reset program](examples/password-reset.orin) and [language reference](docs/LANGUAGE-REFERENCE.md).
- **See the idea in practice:** [Password-reset walkthrough](examples/docs/password-reset.md).
- **Learn the terms:** [Glossary](docs/GLOSSARY.md).
- **Browse the documentation:** [Documentation index](docs/README.md).

You can read `.orin` programs and inspect the conformance examples without installing a programming-language runtime. If you want to run the optional checks, the tools currently require Python 3.12; see the [walkthrough](examples/docs/password-reset.md) for commands.

## Project status

Orin is an early experiment, not a finished or general-purpose programming language. The password-reset example is its main end-to-end demonstration. The language and tools may change as the project tests whether software meaning can be described clearly and preserved across implementations.
