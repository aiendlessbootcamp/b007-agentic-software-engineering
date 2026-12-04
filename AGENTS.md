# b007-agentic-software-engineering — Guide des agents

> **Premier fichier à lire** pour tout agent ou toute personne qui travaille dans ce dépôt.
> Règles communes à toute l'organisation : [`aieb-copilot/AGENTS.md`](../aieb-copilot/AGENTS.md) (ligne directrice). Processus : [`.agents/WORKFLOW.md`](.agents/WORKFLOW.md).

## 1. Rôle du dépôt
Contenu du module phare **B007 Agentic Software Engineering**.

- **Équipe responsable** : `trainers` (Nathan Bangwa).
- **Accès** : voir `aieb-copilot/.agents/config/aieb-teams-and-access.md`.

## 2. Invariants
Invariants de l'organisation (I1 à I10) : [`aieb-copilot/.agents/context/aieb-organization-invariants.md`](../aieb-copilot/.agents/context/aieb-organization-invariants.md). Propres à ce dépôt : [`.agents/context/aieb-invariants.md`](.agents/context/aieb-invariants.md).

## 3. Où trouver quoi
| Besoin | Où |
|---|---|
| Fiche du module | `aieb-catalogs/modules/ai-for-enterprises/b007-agentic-software-engineering/` |
| Modèle de cours | `aieb-copilot/.agents/aieb-templates/aieb-module-template/` |

## 4. Rôle de l'agent
[`.agents/roles/aieb-course-agent.md`](.agents/roles/aieb-course-agent.md) : Assistant pédagogique : construit le module selon le modèle de cours d'`aieb-copilot`.

## 5. Fin de cycle (obligatoire)
Avant de passer à autre chose : [`.agents/workflows/aieb-end-of-cycle.md`](.agents/workflows/aieb-end-of-cycle.md).

## 6. Résilience active
Un agent ne se contente jamais de signaler un problème : **cause**, **correctif**, **prévention**.

## Données confidentielles (DEC-004)
Les données personnelles d'apprenants, de paiements et du personnel vont uniquement dans des dossiers dont le nom finit par -confidential. Ces dossiers sont ignorés par Git et bloqués par le hook .githooks/pre-commit ; la référence est le miroir Drive « AI ENDLESS BOOTCAMP ». Après un clone : git config core.hooksPath .githooks
