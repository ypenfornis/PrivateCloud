# PrivateCloud

PrivateCloud is a community self-hosted private cloud project designed for **3 physical sites** and **6 users**, with strong priorities on:

- data sovereignty (no third-party storage dependency)
- security-first operations (mandatory MFA, strict access isolation)
- multi-site resilience (including complete loss of one site)
- practical day-to-day usability (web/desktop/mobile)

## Project status

This repository is currently in a **planning and architecture phase** using the BMAD method.

- Product Brief: drafted
- PRD: drafted/prefilled
- Architecture document: completed
- Implementation code: not scaffolded yet (architecture-first approach)

## Target architecture (high-level)

The selected baseline favors operational simplicity for a small team:

- **IaC/ops**: Ansible
- **Runtime**: Docker Compose on Debian 12
- **Identity**: Keycloak (SSO + mandatory MFA)
- **User cloud**: Nextcloud
- **Storage strategy**: ZFS + async replication as Phase 1 default, Ceph as optional migration path
- **Network**: WireGuard inter-site tunnels with segmentation
- **Observability**: Prometheus + Grafana + Loki

## Repository structure

```text
_bmad/                         # BMAD framework, agents, workflows, configs
_bmad-output/                  # Generated planning/implementation artifacts
  planning-artifacts/          # Product brief, PRD, architecture docs
  implementation-artifacts/    # Future implementation outputs
docs/                          # Project knowledge base
```

## Key artifacts

- `_bmad-output/planning-artifacts/product-brief-prefilled-privatecloud.md`
- `_bmad-output/planning-artifacts/prd-prefilled-privatecloud.md`
- `_bmad-output/planning-artifacts/architecture.md`
- `_bmad-output/privatecloud-presentation.md`

## Working with BMAD

The project uses BMAD module configuration and workflow conventions.

Important runtime references:

- BMM config: `_bmad/bmm/config.yaml`
- Core workflow engine: `_bmad/core/tasks/workflow.xml`
- Agent manifest: `_bmad/_config/agent-manifest.csv`
- Workflow manifest: `_bmad/_config/workflow-manifest.csv`

Recommended rule of thumb:

1. Load module config first (`_bmad/bmm/config.yaml`)
2. Execute workflow steps incrementally
3. Save artifacts after each step into `_bmad-output/`

## Useful commands

### Export the presentation to PowerPoint

```bash
npm install -g @marp-team/marp-cli
marp _bmad-output/privatecloud-presentation.md --pptx
```

## Roadmap snapshot

- **Phase 1 (0-3 months)**: IAM, core storage/sync, baseline backup/restore, remote ops foundation
- **Phase 2 (3-9 months)**: security hardening, stronger incident automation, recurring DR exercises
- **Phase 3 (9-18 months)**: local facial recognition and self-hosted map experience
- **Phase 4 (18-24 months)**: scale, governance, and industrialization

## Contributing

At this stage, contributions should prioritize:

- clarifying requirements and acceptance criteria
- reducing operational risk (single-admin constraints)
- preparing reproducible infrastructure scaffolding

When implementation starts, CI/linting and runbooks should be added alongside the first infrastructure stories.
