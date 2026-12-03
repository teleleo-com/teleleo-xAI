# Changelog

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [semver](https://semver.org/).

## [Unreleased]

### Added

- Plugin manifests for Grok Build (`.cursor-plugin/plugin.json` with `mcp.json`) and for the layout of xAI's plugin catalog (`.grok-plugin/plugin.json` with `.mcp.json`). Both connect to the hosted Teleleo MCP server at `https://mcp.teleleo.com/mcp`.
- The `get-started` and `messaging` skills from the Teleleo plugin for ChatGPT, without ChatGPT-specific wording. Every outgoing SMS is shown as a preview first and sent only after a separate confirmation.
- Review cases in `REVIEW.md`, a security policy, the MIT license and a weekly check of the links and of the server's OAuth metadata.
