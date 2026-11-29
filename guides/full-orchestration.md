# Coordinating a multi-stage change

Start with the requested outcome, the next action that determines progress, and
the independent work that can begin now. The root owns architectural decisions,
integration, and visual judgment, including browser checks. Give each worker a
bounded question or file scope, an acceptance condition, and the evidence to
return. Assign each mutable file to one writer at a time.

Reassess assignments when a worker returns, a dependency clears, or the work
moves into implementation, testing, or review. A new independent check can start
as soon as its inputs are ready. Reuse a worker when its existing context helps.
If the next action depends on an outstanding result and there is no independent
work ready, wait for that result. The four spawned-thread slots are a ceiling.

Before delivery, integrate the results and inspect the relevant evidence. For a
substantial review, launch the unpinned reviewer directly from the root, inherit
its active model, and request Extra High (`xhigh`) effort. If that model does not
support Extra High, choose a supported effort and disclose the choice. Verify the
resolved pair. If you cannot obtain or verify
the active root model for the reviewer, report the gap in independent review. See
[personal routing defaults](../PERSONAL.md).
