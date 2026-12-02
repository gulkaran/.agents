---
name: product-ui
description: Build and inspect application interfaces such as forms, dashboards, settings, and multi-step tasks. Use when a change affects how someone completes a task in an app.
---

# Product UI

Build the journey in the approved spec, from the user's entry point to the result they can see. For a public marketing or landing page, use the installed `design-taste-frontend` skill. For a mixed change, use each skill on the screens it covers.

## 1. Trace the journey

Find the real entry point, the action the user takes, and where they go next. Read adjacent screens and reuse the app's components, tokens, interaction patterns, and copy. Include the return path where the task calls for one.

## 2. Build the states

Cover the states the journey can reach. Show what is loading, what the user can do with an empty result, how to recover from an error, and what confirms success. On a recoverable failure, retain entered values and offer a retry that avoids duplicate submissions. Use labeled controls, visible focus, and a logical keyboard order. After a dialog closes or validation fails, place focus where the user can continue.

## 3. Run, inspect, and fix

Start the app at the normal entry point. For web UI, use the [browser skill](../browser/SKILL.md). Complete the task with realistic inputs, exercise the failure and retry path when applicable, and check keyboard operation. Inspect rendered screens at narrow and wide sizes for clipped content, unreadable text, and inaccessible controls.

Fix what you find, render again, and repeat the affected steps until the journey works. Return the tested revision, states and sizes inspected, and relevant captures to execute. Report any state you could not run. The independent verifier repeats the acceptance checks on the delivered revision.
