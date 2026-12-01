# Security policy

## Supported versions

Only the latest tagged release of each repository receives security fixes. Older tags
remain available as release artifacts but are not patched.

## Reporting a vulnerability

Do **not** open a public issue for a security problem.

Use GitHub's private vulnerability reporting on the affected repository:
**Security** tab → **Report a vulnerability**. This opens a private advisory visible only
to the maintainer.

Please include:

- the affected repository and release tag,
- the smallest reproduction you can build from self-authored inputs,
- what an attacker gains — wrong verification result, path escape, code execution,
  denial of service, or disclosure of local files,
- the Python version and operating system.

You will get an acknowledgement, an assessment of whether the report reproduces, and a
fix or a reasoned rejection. If a report does not reproduce, it will be closed with the
command that was used to test it.

## Scope notes

These tools read untrusted files by design — PDFs, manifests, NPY arrays, video, adapter
weights, schema documents. Input parsing is therefore the highest-risk surface. A crash
on malformed input is a bug; a crash that yields a *passing verification* on malformed
input is a vulnerability, and is treated as such.

Out of scope:

- results produced by deliberately editing a tool's own source or its test fixtures,
- denial of service from inputs far beyond the documented size limits,
- issues that require an attacker to already control the machine running the tool.

## Never included in reports

Do not paste tokens, cookies, API keys, or private datasets into an advisory. Redact
them. A report containing credentials will be edited before triage.
