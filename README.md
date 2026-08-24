# Agentenkonfiguration für OpenCode

Dieses Repository enthält die Konfiguration eines Observability-Agenten (OpenCode), der über
das Model Context Protocol (MCP) lesenden Zugriff auf ein Amazon-EKS-Cluster und dessen
OpenTelemetry-Daten erhält. Die zugehörige Infrastruktur (EKS-Cluster, Lambda-MCP-Server) wird
im Repository `ba-infrastructure-tofu` verwaltet.

Hinweis: Je nach verwendeter Software kann der Konfigurationsordner `.agents` auch `.claude`
oder `.opencode` heißen. `.agents` ist hier als allgemein nutzbare Bezeichnung gewählt.

## Struktur

- [`AGENTS.md`](AGENTS.md) — Systemprompt/Rollenbeschreibung des Agenten
- [`.agents/SKILLS/`](.agents/SKILLS/) — Skill-Definitionen des Agenten, z. B. der
  24h-Gesundheitsbericht für das EKS-Cluster
- [`opencode.json`](opencode.json) — MCP-Server-Konfiguration von OpenCode
- [`docs/`](docs/) — Dokumentation zur Systemumgebung, auf die der Agent Zugriff hat; die
  Informationen können zur besseren Analyse genutzt werden
- [`reports/`](reports/) — regelmäßig erstellte Berichte des Agenten

## Konfiguration

`opencode.json` bindet die beiden MCP-Server `ba-k8s-mcp-server` und `ba-otel-mcp-server` ein,
deren Lambda-Function-URLs aus `ba-infrastructure-tofu` stammen.

Vor der ersten Nutzung:

1. Lambda-Function-URLs aus den Terraform-Outputs (`k8s_mcp_server_url`,
   `otel_mcp_server_url`) übernehmen.
2. Ein AWS-Profil mit minimalen Rechten verwenden
3. Das Profil lokal setzen, z. B. `export AWS_PROFILE=<profilname>` — `opencode.json`
   referenziert es über `{env:AWS_PROFILE}`, sodass keine Konto-IDs oder Zugangsdaten im
   Repository gespeichert werden
