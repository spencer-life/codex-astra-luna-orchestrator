# Routine coding

Handle a known, single-file edit directly when the root can implement and verify
it in one pass. If a separate component or check has a clear owner, assign that
work while continuing the primary change. For example, a tester can investigate
an existing failing regression while the root updates a separate caller.

Give each assignment a concrete result to return, such as a changed path and the
command that verifies it. Reuse that evidence during integration when the inputs
are still current. A change to a shared contract can justify a fresh check or an
independent review even when the original edit looked small.

Keep the active root model and effort for the session. The saved default and
specialist settings are listed in [personal routing defaults](../PERSONAL.md).
