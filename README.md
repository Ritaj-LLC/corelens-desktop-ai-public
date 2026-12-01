# Corelens Desktop AI

A desktop tool for network engineers, with AI features you turn on yourself.
Draw the network you are working on, give each device and link the addresses
that matter, and watch them while you work: during maintenance windows,
cutovers, upgrades and troubleshooting.

No account, no subscription, no telemetry. The AI features are off until you
turn them on.

## What it does

**Draw.** A diagram editor made for networks: routers, switches, firewalls,
wireless, servers and services, with ports, link types, bundles and labels.
Pages, layers, saved views, racks and an address register. Export to PNG,
SVG, PDF, Visio, draw.io, an offline HTML page or a spreadsheet.

**Discover.** Start from one switch or router and let Corelens map the
network over SSH, CDP, LLDP and SNMP, inside the limits you set. Review what
was found before anything is drawn.

**Watch.** Ping, TCP, DNS, HTTP(S) and SNMP checks on the devices and links
you choose. Healthy links move, failing ones stop and turn red. An event
timeline and an availability report record what happened.

**Work.** A built-in SSH terminal and serial console, configuration backups
with before-and-after comparisons, pass/fail checks, path tracing, and a PDF
report for the change record.

**Ask.** A chat about the open project, on the provider you choose:
Anthropic, OpenAI or a compatible server, Snowflake Cortex in your own
account, or Ollama on your own machine. It reads the project, your own
documents and, with read-only commands, the devices. Passwords, keys and
community strings that Corelens recognises are removed before anything is
sent.

**Connect an assistant.** An AI assistant running on the same computer can
use the same tools on the open project through MCP, over a local connection.
Nothing listens on the network.

**Diagnose.** A read-only sweep of the network with rules built into the
application, the likely causes, and a fix plan.

**Changes wait for you.** A model can only propose a configuration change.
Corelens shows the exact commands and what they would change, and no
configuration command is sent until you approve it in the Corelens window.

## Getting it

Corelens Desktop AI is not offered for public download at present. Copies
are given out by the publisher.

## Privacy

Corelens collects nothing. Projects, collected data and saved logins stay on
your computer; logins are encrypted with a key kept in the system's
keychain. It contacts only the devices and services you point it at, and,
if you turn an AI feature on, the AI provider or assistant you chose. What
that provider is sent, and what is removed first, is set out in the
[privacy policy](PRIVACY.md).

## Support

Questions, problems and suggestions: [open an issue](https://github.com/Ritaj-LLC/corelens-desktop-ai-public/issues).
Please leave out real addresses, hostnames and passwords from your network;
an invented example shows the problem just as well.

## Licence and notices

The terms of use are in [LICENSE](LICENSE). Corelens is built on open-source
components that keep their own licences; they are listed with their licence
texts in full in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). What
changed in each release is in the [release notes](RELEASE-NOTES.md).

Corelens Desktop AI is published by Ritaj LLC.
