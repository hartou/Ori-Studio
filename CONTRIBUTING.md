# Reporting issues and suggesting improvements

Use this repository for public Ori Studio bug reports, missing-tool reports,
documentation gaps, and suggestions. A GitHub issue requests investigation;
it does not guarantee a feature or a release date.

## Before opening an issue

1. Read the notes for your installed build in
   [Releases](https://github.com/hartou/Ori-Studio/releases).
2. Search [existing issues](https://github.com/hartou/Ori-Studio/issues).
   If one already covers the problem, add only relevant, reviewed information
   instead of opening a duplicate.
3. Choose a [report template](https://github.com/hartou/Ori-Studio/issues/new/choose).
4. Reproduce the problem with a simple synthetic document or invented data
   where possible. Do not change permissions or retry an uncertain mutation
   merely to obtain a reproduction.

## Choose the right template

- **Bug report:** an existing operation fails or gives an unexpected result.
- **Missing tool:** the task appears to require an unavailable capability.
- **Documentation or discoverability gap:** the capability may exist, but the
  agent or user cannot find it or understand its requirements or errors.
- **Suggestion:** a proposed product or workflow improvement.

If unsure, say so. Include what you searched for, what you tried, and whether
there was a workaround. Expected permission restrictions are not automatically
bugs.

## Useful report details

- Ori Studio version; MCP client name and version when applicable.
- Operating system, without usernames or machine identifiers.
- Tool or panel name and a short description of the task.
- Minimal reproduction steps, expected result, and actual result.
- A stable error code or a short, redacted error excerpt.
- Whether a timed-out operation later completed. Do not assume a timeout means
  that nothing changed or blindly repeat it.

Use "unknown" for unavailable version details. Do not paste an entire session
or diagnostic log.

## Public-report privacy checklist

Everything posted here, including comments and attachments, is public. Before
submission, remove:

- Passwords, tokens, subscription keys, provider keys, and authentication data.
- Customer or personal information, local usernames, full file paths, and
  machine or document identifiers.
- Private artwork, photographs, screenshots, document text, and private code.
- Raw tool arguments, session transcripts, or logs containing any of the above.

Prefer synthetic examples and short redacted excerpts. Do not upload artwork or
screenshots unless you have permission to publish their entire visible content.
For account matters or sensitive reports, use the contact options on
[the website](https://oristud.io), not a public issue.

## When an agent prepares the report

1. Prepare a minimal, redacted draft and check for duplicates.
2. Show the user the exact public title, body, destination issue or repository,
   and any proposed attachments.
3. Obtain explicit approval for that submission or comment. Approval to perform
   the original design task is not approval to publish a report.
4. Submit only the approved content using an available, user-authorized GitHub
   connection. Never ask the user to paste a credential into the report.
5. Return the resulting issue or comment link.

If there is no authorized GitHub connection, leave a draft for the user to
review and submit themselves. These instructions do not implement automatic
reporting, telemetry, or any MCP documentation-discovery feature.

## Contributing examples and FAQs

Follow the [examples guide](examples/README.md) to keep each public prompt,
outcome record, and output together. Start with the English or French template;
do not present an unrun template or an expected result as a verified example.
Use synthetic inputs and review every file before publication.

Use the [long-form FAQ](faq/README.md) for explanatory answers rather than
example deliverables. Keep translated answers aligned, identify version-specific
behavior, and distinguish existing features from planned work.
