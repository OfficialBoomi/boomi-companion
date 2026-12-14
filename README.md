# Boomi Companion

A [Claude Code plugin](https://www.anthropic.com/news/claude-code-plugins) marketplace for discovering and installing Boomi development tools. This repository serves as the official registry of plugins built for the Boomi platform.

> **Important:** Boomi Companion is an open source offering, provided as-is and outside the scope of Boomi Support agreements and SLAs. Boomi maintains it on a best-effort basis, and Boomi may update or discontinue it at any time.

This project is licensed under the BSD-2-Clause License. If you fork or modify this code, you should not use the name "Boomi" for your version.

## Feedback & Issues

Found a bug or have a feature idea? Email developer-offerings@boomi.com with a clear description, steps to reproduce, and any relevant error messages.

## Available Plugins

| Plugin | Description |
|--------|-------------|
| [bc-integration](https://github.com/OfficialBoomi/bc-integration) | Skills, commands, and agents for building Boomi integrations |
| [bc-marketplace](https://github.com/OfficialBoomi/bc-marketplace) | Skills for searching and installing Boomi Marketplace recipes |
| [bc-datahub](https://github.com/OfficialBoomi/bc-datahub) | Skills to operate Boomi Data Hub |
| [bc-bdi](https://github.com/OfficialBoomi/bc-bdi) | Skills to operate Boomi Data Integration (formerly Rivery) |
| [bc-agentstudio](https://github.com/OfficialBoomi/bc-agentstudio) | Skills to operate Boomi Agentstudio |
| [bc-connectordev](https://github.com/OfficialBoomi/bc-connectordev) | Create and manage your Boomi custom connectors |
| [bc-apim](https://github.com/OfficialBoomi/bc-apim) | Skills for Boomi API management |
| [bc-knowledgehub](https://github.com/OfficialBoomi/bc-knowledgehub) | Skills to operate Boomi Knowledge Hub |

## Installation

### Add the Marketplace

In Claude Code, use the `/plugin` command to add this marketplace:

```
/plugin marketplace add OfficialBoomi/boomi-companion
```

This registers the marketplace so Claude Code can discover all available Boomi plugins. The marketplace can also be managed through the VS Code extension by typing `/plugins` in the prompt box and selecting the **Marketplaces** tab.  After registering the markplace, you will be able to browse available plugins and install them.


The following underlying skills are also available as standalone packages for use with other AI agents, or to fork and modify for your own needs.

## Available Skills

| Skill | Description |
|--------|-------------|
| [boomi-integration](https://github.com/OfficialBoomi/boomi-integration) | Skill for building Boomi integrations |
| [boomi-marketplace](https://github.com/OfficialBoomi/boomi-marketplace) | Skill for searching and installing Boomi Marketplace recipes |
| [boomi-datahub](https://github.com/OfficialBoomi/boomi-datahub) | Skill for operating Boomi Data Hub |
| [boomi-bdi](https://github.com/OfficialBoomi/boomi-bdi) | Skill for operating Boomi Data Integration (formerly Rivery)|
| [boomi-agentstudio](https://github.com/OfficialBoomi/boomi-agentstudio) | Skill for operating Boomi Agentstudio |
| [boomi-connectordev](https://github.com/OfficialBoomi/boomi-connectordev) | Create and manage your Boomi custom connectors |
| [boomi-api-gateway](https://github.com/OfficialBoomi/boomi-api-gateway) | Skill for managing Boomi API Gateway |
| [boomi-api-control-plane](https://github.com/OfficialBoomi/boomi-api-control-plane) | Skill for managing Boomi API Control Plane |
| [boomi-cloud-api-management](https://github.com/OfficialBoomi/boomi-cloud-api-management) | Skill for managing Boomi Cloud API Management |
| [boomi-knowledgehub](https://github.com/OfficialBoomi/boomi-knowledgehub) | Skill for operating Boomi Knowledge Hub |


## Documentation

For a full overview of Boomi Companion, including concepts, usage guidance, and additional resources, see the [Boomi Companion overview](https://developer.boomi.com/docs/BoomiCompanion/Boomi_companion_overview) on the Boomi Developer Portal.
