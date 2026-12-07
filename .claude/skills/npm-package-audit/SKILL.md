---
name: npm-package-audit
description: Determine whether the project this skill is installed on has the apporiate requirements to be deemed a good package according to JSR standards.
user-invocable: true
---

# NPM Package Audit Skill

# Activation

Activate this skill whenever the users requests "check if my NPM package is compliant." or when the agent/user is about to publish the package to npm.

If this skill is called outside a JavaScript or TypeScript project, return "You must use this skill in a JavaScript or TypeScript project."

## Instructions

## Readme

1. Check to see if a README.md file exists.
2. Check that the Readme has a codeblock that demonstrates how to use the package.

## Source code

1. Check that the source code has symbol documentation. For example,

```ts
/**
 * Adds two numbers and returns the sum.
 * @param a First number
 * @param b Second number
 * @returns Sum of both numbers
 */
const add = (a: number, b: number) => {
  return a + b;
};
```

At least 80% of declarations in the package source code should have symbol documentation.

## Slow types

All declarations that are exported should have explicit parameter types and return types.

Declarations that are not exported do not have to follow this rule.

If the package is written primarily in TypeScript, inferred types are allowed if simple enough to be inferred. More complex data should be explicitly typed, however.

## Description

A description should be provided in the `description` field of the `package.json` or `deno.json` in the root project.

## Compatible runtimes

The author should explicitly state somewhere in the package (preferably the README.md) that the package is supported on a runtime (e.g. Node, Deno, Bun, Cloudflare Workers, Browser).

Give partial credit if at least one runtime is stated, and a full pass if at least two is.

## Provenance

The skill should check that a CI/CD workflow file exists (such as a GitHub Action) that publishes the NPM package with provenance.

## Output

The final output should be in a Markdown grid, with the test name in the first column, a pass/fail emoji (no text) in the second column, and why is passed/failed in the third column.

The grid headers should be "Test", "Pass/Fail", "Why"

If applicable, tell the user what they can do fix the issues after the Markdown grid.
