---
name: diagnose-and-fix
description: Investigate a reported error, regression, or unexpected behavior and fix its cause when requested. Start from a concrete symptom. Skip general code reviews and speculative audits.
---

# Diagnose and Fix

Read the applicable repository instructions. Diagnosis is read-only by default.
A request to diagnose and fix authorizes in-scope repairs. Respect limits on
external side effects.

## Find the cause

- Establish the trigger, expected result, actual behavior, and impact. Reproduce
  safely when practical. For intermittent failures, compare a failing case with
  a working one using available logs, inputs, and state.
- Trace the affected path across components to the first point where behavior
  diverges. Code and logs can establish a cause even without a local reproduction.
- Run the smallest safe check that distinguishes plausible causes. If the
  cause remains uncertain, explain what evidence is missing and avoid guessing.

## Fix and verify

- Once authorized, apply the simplest fix that addresses the confirmed cause.
  Leave unresolved product decisions to the user. Avoid masking failures with
  retries, fallbacks, or swallowed errors.
- Recheck the original scenario and affected callers with existing tests or a
  focused manual check. For wording changes, inspect the resulting text or prompt.
- Fill genuine regression gaps at the layer that exposes the failure. Prefer
  extending existing tests. Assert observable behavior and check exact wording
  or internal steps only when the contract requires them. Simplify redundant
  checks touched by the fix while preserving meaningful coverage.

Briefly report the symptom, evidence for the cause, proposed or applied fix,
actual verification results, and remaining uncertainty.
