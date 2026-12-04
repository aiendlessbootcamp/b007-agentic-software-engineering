# Processus de travail dans b007-agentic-software-engineering

> Même boucle que le copilote (`aieb-copilot/.agents/WORKFLOW.md`) : **agent = modèle + harnais**.

```mermaid
graph LR
    A[Demande] --> B[Lire AGENTS.md et la mémoire du projet]
    B --> C[Plan court]
    C -->|accord| D[Petites étapes vérifiées]
    D --> E[Résultat montré : lien, fichier, commit]
    E --> F[Fin de cycle : harnais mis à jour]
```

1. **Contexte** : `AGENTS.md`, invariants, `backlog/README.md`.
2. **Plan** : quelques lignes ; signaler ce qui touche l'extérieur ; attendre l'accord.
3. **Exécution** : petites étapes, chacune vérifiée.
4. **Restitution** : résultat d'abord, avec le lien ; ce qui est vérifié et ce qui ne l'est pas.
5. **Fin de cycle** : `workflows/aieb-end-of-cycle.md`.
