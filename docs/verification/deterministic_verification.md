# Deterministic Verification

A deterministic check gives the same answer every time for the same code. A linter, a formatter and an architecture test are deterministic. A human or LLM review is not: it depends on who reviews, and on what they notice that day.

[Coding Standards: Testing](https://github.com/Sejdii/Software-Testing-Handbook/blob/main/CODING_STANDARDS.md) lists the rules for review that needs judgment. However, a tool can check many rules. **If a tool can check a rule, let the tool do it**, and keep review for the rest.

!!! note "This is not the Test Pyramid"

    The [Test Pyramid](../pyramid/test_pyramid.md) is about tests: which types to write and how many of each. They verify how the application behaves. The layers on this page are about checks of the code itself: how it is formatted, written and structured. They don't replace tests, and tests don't replace them. You need both.

## Why It Matters

Every team benefits from these checks, with or without AI. A tool finds problems in seconds, and nobody has to argue about them in a review.

With AI it becomes very important. We produce much more code in much less time, and human review doesn't scale at the same pace. Many problems can be detected and fixed before a human ever sees the code. An AI agent can run the checks, read the errors and correct its own work.

## Layers of Checks

Each layer catches a different kind of problem. The tools below are examples for JVM and JavaScript / TypeScript projects.

| Layer | Question it answers | Example tools |
|-------|---------------------|---------------|
| Formatting | Is the code formatted the agreed way? | Spotless, Prettier |
| Static analysis | Does the code contain known mistakes or banned patterns? | Checkstyle, SonarQube, ESLint |
| Secrets | Is a password or token about to be committed? | Secretlint, Gitleaks |
| Architecture | Are the boundaries between modules and layers respected? | ArchUnit, dependency-cruiser |

### Formatting

Use [Spotless](https://github.com/diffplug/spotless) for JVM projects and [Prettier](https://prettier.io/) for JavaScript / TypeScript projects. For example, Spotless in Gradle:

```kotlin
spotless {
    java {
        googleJavaFormat()
    }
}
```

```bash
./gradlew spotlessApply
./gradlew spotlessCheck
```

### Static Analysis

Static analysis reads the code without running it. Start with the recommended rules of your tool, then add the rules your team cares about.

Limits on size and complexity keep the code readable. This is important for generated code, which tends to grow. An excerpt of a [Checkstyle](https://checkstyle.org/) configuration:

```xml
<module name="TreeWalker">
    <module name="MethodLength">
        <property name="max" value="30"/>
    </module>
    <module name="CyclomaticComplexity">
        <property name="max" value="10"/>
    </module>
    <module name="ParameterNumber">
        <property name="max" value="4"/>
    </module>
</module>
```

Testing rules can be checked too. SonarQube reports tests without assertions (`java:S2699`) and `Thread.sleep` in tests (`java:S2925`). In [ESLint](https://eslint.org/) you can ban a pattern and explain what to do instead:

```js
export default [
  {
    files: ['**/*.test.js'],
    rules: {
      'no-restricted-syntax': [
        'error',
        {
          selector: "CallExpression[callee.name='setTimeout']",
          message: 'Fixed delays are banned in tests. Wait for a condition with a timeout.',
        },
      ],
    },
  },
];
```

Other rules worth automating:

- no conditions or loops inside a test,
- no wildcard matchers for arguments of mocked calls,
- no skipped or focused tests in the main branch,
- no use of deprecated API.

When no ready rule exists, write your own one. A team convention that reviewers repeat again and again is a good candidate.

### Secrets

A committed secret stays in the Git history, even if the next commit removes it. Scan before the commit, not after the push.

```bash
secretlint "**/*"
```

[Secretlint](https://github.com/secretlint/secretlint) needs a configuration file, for example with its recommended rule preset. [Gitleaks](https://github.com/gitleaks/gitleaks) can also scan the whole history.

### Architecture

Architecture diagrams don't stop anybody from adding a wrong import. Architecture tests do. Use them to protect the boundaries you have chosen, for example:

- the domain doesn't depend on adapters (hexagonal architecture),
- an incoming adapter doesn't call an outgoing adapter directly,
- a module is used only through its public entry point,
- there are no dependency cycles.

With [ArchUnit](https://www.archunit.org/) the rules are ordinary tests:

```java
@AnalyzeClasses(packages = "pl.sejdii.example", importOptions = ImportOption.DoNotIncludeTests.class)
class ArchitectureTest {

    @ArchTest
    static final ArchRule applicationDoesNotDependOnAdapters = noClasses()
            .that().resideInAPackage("..application..")
            .should().dependOnClassesThat().resideInAPackage("..adapter..");

    @ArchTest
    static final ArchRule incomingAdaptersDoNotUseOutgoingAdapters = noClasses()
            .that().resideInAPackage("..adapter.in..")
            .should().dependOnClassesThat().resideInAPackage("..adapter.out..");
}
```

With [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) the rules are configuration:

```js
export default {
  forbidden: [
    {
      name: 'no-cycles',
      severity: 'error',
      from: {},
      to: { circular: true },
    },
    {
      name: 'domain-does-not-import-adapters',
      severity: 'error',
      from: { path: '^src/domain/' },
      to: { path: '^src/adapters/' },
    },
  ],
};
```

## Make the Checks Hard to Skip

A check that runs only when somebody remembers it gives little value.

- **One command** runs all checks. Developers, AI agents and CI use the same one.
- **Fast checks run first.** Formatting and static analysis give feedback before the slower tests start.
- **CI blocks the merge** when a check fails.
- **Error messages say how to fix the problem.** This helps people, and even more AI agents.
- **Exceptions are visible.** A disabled rule needs a reason, and the reviewer sees it. Changes to the check configuration are reviewed carefully, because it is easy to make a check pass by weakening it.

For AI agents, write the command in the instructions file of the repository (for example `AGENTS.md` or `CLAUDE.md`) and require it to pass before a commit. See [Agent Instructions](agent_instructions.md) for more rules to put there, such as handling flaky tests.

An instruction can be forgotten or ignored, so you can also run the checks in a hook. The agent's harness then runs them automatically, and a failed check sends the agent back to fix the problem. See [Run your checks in a hook](https://claude.dev/blog/rethinking-claude-code-best-practices/#run-your-checks-in-a-hook) for how to do it in Claude Code.

## Maintaining the Verification System

- A change must not be able to weaken the rules that decide whether that same change passes.
- Tests and rules may evolve, but changes to gating policy need independent approval and must not silently relax the gate for their own change.
- Prune redundant tests, obsolete rules, and low-value verification steps. Maintain the verification harness like production code.
