# Claude Code ToolBox — MCP & Skills awareness

_Generated: 2026-12-17T04:58:14.376Z_

## How to use this report

- **Saved copy:** This file is **`.claude/cloude-code-toolbox-mcp-skills-awareness.md`** — refreshed whenever the toolbox runs an MCP & Skills scan (including on workspace open when auto-scan is enabled). It is meant for **Claude Code workspace context** together with `CLAUDE.md` (which gets a shorter replaceable summary when auto-merge is on).
- **MCP:** Lists **configured** servers from Claude Code config (`~/.claude.json` for user scope, `.mcp.json` for project scope). Use `/mcp` in the Claude Code panel to connect servers for your session.
- **Skills:** **On-disk** folders with `SKILL.md`. Claude Code does not auto-load them; attach `SKILL.md` or paths in chat when useful.
- **Task routing:** When the user’s request matches a server’s purpose (e.g. Confluence → Confluence/Atlassian MCP), prefer that **server id** from the tables below.

---

## MCP — workspace

Workspace `mcp.json` _(folder: For Loop If-Else)_

- **c:\Users\afraj\OneDrive\Desktop\For Loop If-Else\.mcp.json** — _File missing_

_No active workspace servers in mcp.json._

## MCP — user profile

- **C:\Users\afraj\.claude.json** — _File exists — no servers defined_

_No active user-scoped servers in mcp.json._

## Skills (local `SKILL.md` folders)

### Project-scoped

_None found (or no workspace open)._

### User-scoped

- **accidental-data-loss-prevention** — `C:\Users\afraj\.copilot\skills\accidental-data-loss-prevention`
  - |

- **bigquery-data-transfer-service** — `C:\Users\afraj\.copilot\skills\bigquery-data-transfer-service`
  - Discovers and inspects BigQuery Data Transfer Service (DTS) configurations.

- **building-data-apps** — `C:\Users\afraj\.copilot\skills\building-data-apps`
  - |

- **cloud-databases-onboarding** — `C:\Users\afraj\.copilot\skills\cloud-databases-onboarding`
  - Guides users through discovering their database requirements, recommends

- **data-autocleaning** — `C:\Users\afraj\.copilot\skills\data-autocleaning`
  - Automated data quality and transformation capabilities for Dataform/dbt/BigQuery

- **dataform-bigquery** — `C:\Users\afraj\.copilot\skills\dataform-bigquery`
  - Expertise in generating clean, correct, and efficient Dataform pipeline

- **dbt-bigquery** — `C:\Users\afraj\.copilot\skills\dbt-bigquery`
  - Expert guidance for creating, modifying, and optimizing dbt pipelines

- **discover-assets** — `C:\Users\afraj\.copilot\skills\discover-assets`
  - Finds and inspects data assets across Google Cloud (BigQuery, Spanner,

- **enforcing-resource-attribution** — `C:\Users\afraj\.copilot\skills\enforcing-resource-attribution`
  - Enforces resource attribution for CLI commands. Use this skill whenever

- **gcp-data-pipelines** — `C:\Users\afraj\.copilot\skills\gcp-data-pipelines`
  - Primary entry point for building, managing, and orchestrating data pipelines

- **gcp-dataflow** — `C:\Users\afraj\.copilot\skills\gcp-dataflow`
  - |-

- **gcp-pipeline-orchestration** — `C:\Users\afraj\.copilot\skills\gcp-pipeline-orchestration`
  - This skill helps the agent generate or update orchestration pipeline

- **gcp-pipeline-provisioning** — `C:\Users\afraj\.copilot\skills\gcp-pipeline-provisioning`
  - |

- **gcp-spark** — `C:\Users\afraj\.copilot\skills\gcp-spark`
  - |

- **gcp-spark-observability** — `C:\Users\afraj\.copilot\skills\gcp-spark-observability`
  - Monitors, inventories, and assesses Google Cloud Managed Service for

- **gcp-spark-troubleshooting** — `C:\Users\afraj\.copilot\skills\gcp-spark-troubleshooting`
  - Provides expert guidance for troubleshooting Google Cloud Spark and Dataproc

- **managed-mlflow-cli** — `C:\Users\afraj\.copilot\skills\managed-mlflow-cli`
  - CLI workflow for Google Cloud Managed Service for MLflow REST APIs (since

- **managed-mlflow-notebook** — `C:\Users\afraj\.copilot\skills\managed-mlflow-notebook`
  - Sets up a local Python virtual environment (.venv) and Jupyter kernel

- **managing-python-dependencies** — `C:\Users\afraj\.copilot\skills\managing-python-dependencies`
  - |

- **ml-best-practices** — `C:\Users\afraj\.copilot\skills\ml-best-practices`
  - |

- **notebook-guidance** — `C:\Users\afraj\.copilot\skills\notebook-guidance`
  - |-

- **schema-mapping** — `C:\Users\afraj\.copilot\skills\schema-mapping`
  - Guides the process of analyzing, mapping, and documenting transformations

---

## Suggested next steps

- **MCP:** Use this extension’s hub **MCP** tab, or `claude mcp list` in the terminal. In Claude Code, use `/mcp` to connect servers for the session.
- **Edit config:** Open `~/.claude.json` (user MCP) or `<workspace>/.mcp.json` (project MCP) via the extension commands.
- **Refresh this report:** run **Intelligence — scan MCP & Skills awareness** again after changing MCP config or adding skills.

_Report from Claude Code ToolBox extension._
