# Frequently asked questions

[FAQ languages](../README.md) | [Français](../fr/README.md)

## Where should I get Ori Studio and check my version?

Use the [official releases](https://github.com/hartou/Ori-Studio/releases) and
read the notes for the build you intend to install. Pre-release builds are
listed there too; do not assume that a link labelled "latest" selects the
particular pre-release you need. The [download guide](../../README.md#download)
explains the Windows requirements and installer verification.

Include the full installed Ori Studio version when reporting a problem. If an
MCP client is involved, include its name and version as well. If a detail is
unavailable, write "unknown". Documentation on the main branch can describe
newer work, so it is not proof that a feature is in your installed build.

## What belongs in an example: prompt, outcome, or output?

The **prompt** records the reviewed task and its starting conditions. The
**outcome** explains the expected result, actual result, checks, and remaining
limitations. The **output** contains the real files produced, such as an editable
document and any separately generated previews or exports.

Keep all three in one example folder. A request is not a verified outcome, and
a screenshot is not an editable source. Record manual steps separately from
agent or MCP steps so readers can understand what the example demonstrates.
Follow the [examples guide](../../examples/README.md) and its language-specific
templates. The initial collection contains templates only, not completed cases.

## How do I tell whether an example really worked?

Read the actual-outcome and verification sections, not just the prompt or a
preview. A useful record names the versions used, describes the checks performed,
links the included output, and identifies anything still unverified. A template
marked "Not run" does not demonstrate a working feature.

Different checks answer different questions. A visual check can reveal clipped
text, but cannot prove that the editable document reopens correctly. A successful
save does not prove that a separate export succeeded. Print readiness requires
its own checks; do not infer it from a good-looking mockup.

## Why can an agent not find or use a tool?

Possible causes include a different installed version, an unclear tool
description, a capability that has not been implemented, or a permission that
the user has not enabled. These are different problems and should not all be
reported as missing tools.

Start with the tool definitions advertised by the connected server and record
the exact tool name and safe error code. Do not broaden file access or bypass a
restriction to make a task work. If the feature exists but its arguments or
limits are unclear, use the documentation-gap template. If the capability
appears absent, use the missing-tool template and explain what you searched for.
The [reporting guide](../../CONTRIBUTING.md) explains the categories.

## What if an operation times out but the document later changes?

A timeout can mean that the caller stopped waiting while the application
continued executing. It is not proof that the operation was rolled back or
that nothing changed. Repeating the operation immediately can create duplicate
objects or apply a transformation twice.

Check the current document before deciding on another action. Record whether
the intended objects or changes appeared and what remains uncertain. If you
report the problem, include the tool name, version, safe error code, and later
outcome using a synthetic reproduction where possible. Do not publish a full
document or session log to explain the timeout.

## Can an agent publish feedback or artwork automatically?

No automatic reporting is enabled by these documentation folders or issue
templates. An agent may prepare a draft, but before submitting an issue or
comment on your behalf it must show you the exact public content, destination,
and any attachments and obtain your explicit approval.

Approval to create a design is not approval to publish its prompt, artwork,
photos, or conversation. Review visible content and file metadata, remove
private information, and use synthetic examples where possible. Without an
authorized GitHub connection, the agent should leave a draft for you to submit.
Use the [privacy checklist](../../CONTRIBUTING.md#public-report-privacy-checklist)
before publishing an issue or contributing an example.

## Are these pages available through MCP, and where is the GPL source?

These pages are hosted in the public GitHub repository. Hosting documentation
does not itself expose it as MCP resources: documentation discovery and
consented automated reporting are separate follow-up work. An agent can use a
link you provide when its client supports reading it, but should not claim an
MCP documentation resource exists merely because a web page is available.

GPL-covered source publication is also a separate step. Consult the
[source-publication status](../../README.md#gpl-covered-source) and the notes
for the relevant release. Documentation, example prompts, and output files are
not a substitute for the corresponding source of a distributed application.
