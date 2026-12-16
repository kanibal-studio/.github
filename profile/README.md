# Kanibal Studio

Org open source d'**Altavista360** (ALTA VISTA360, S.L.U.) : les outils réutilisables
extraits de notre stack, publiés dès qu'ils servent au-delà de nos murs.

Altavista360 opère un centre d'appels multilingue et des plateformes de conseil en
ligne pour l'Europe et le Canada. Kanibal Studio en publie les briques génériques :
conformité du démarchage, données publiques, automatisation éditoriale.

## Nos sites

- [altavista360.com](https://altavista360.com) — externalisation de la relation client (inbound, outbound, back-office)
- [altavista-conseil.com](https://www.altavista-conseil.com) — conseil aux entreprises, professionnels et particuliers (énergie, assurances, télécoms, rénovation)
- [infos.kanibal-studio.com](https://infos.kanibal-studio.com) — K-Pulse, le média

## Nos outils

- [kanibal-tools-mcp](https://github.com/kanibal-studio/kanibal-tools-mcp) — serveur MCP local en lecture seule (transport stdio) exposant quatre de ces outils (`demarchage-consent`, `cost-per-kept-meeting`, `rgpd-offshore-check`, `least-cost-capable`) à Claude, Cursor et autres clients MCP ; aucun appel réseau ni accès disque, inscrit au registre MCP officiel.
- [demarchage-consent](https://github.com/kanibal-studio/demarchage-consent) — évalue les dates de recueil et de révocation fournies en entrée pour retourner un état technique de consentement ; fonction pure sans dépendance réseau, sans extraction de table officielle ni certification de conformité.
- [least-cost-capable](https://github.com/kanibal-studio/least-cost-capable) — compare les rangs de coût déclarés d'un catalogue après vérification des capacités, disponibilités et autorisations ; aucun appel fournisseur, aucun agent lancé, aucune économie réelle garantie.
- [agent-collab-kit](https://github.com/kanibal-studio/agent-collab-kit) — boîte aux lettres locale, accusés de réception et baux coopératifs pour des agents sur une même machine ; Python standard et SQLite, sans authentification ni protection automatique des fichiers. Inclut une [méthode de progression supervisée des agents](https://github.com/kanibal-studio/agent-collab-kit/blob/main/examples/AGENT_IMPROVEMENT.md) et un exemple COLLAB.md.
- [cost-per-kept-meeting](https://github.com/kanibal-studio/cost-per-kept-meeting) — classe des sources de leads B2B selon le coût par rendez-vous qualifié réellement tenu (absences exclues), avec coût par affaire et marge moins coût lorsqu'ils sont fournis ; fichier CSV en entrée, Python standard, sans vérification des effectifs déclarés ni attribution causale.
- [rgpd-offshore-check](https://github.com/kanibal-studio/rgpd-offshore-check) — compare une sous-traitance hors UE déclarée à une checklist RGPD (base du transfert, évaluation d'impact, article 28, sécurité, notification des violations) et rend un rapport d'écarts ; toute réponse absente reste « à vérifier » ; ni avis juridique ni certification.

## Contribuer

Bugs, idées et questions passent par les issues du dépôt concerné, avec les modèles
proposés. Les dépôts de l'organisation partagent un
[guide de contribution](../CONTRIBUTING.md),
un [code de conduite](../CODE_OF_CONDUCT.md),
une [politique de sécurité](../SECURITY.md)
et une [page d'aide](../SUPPORT.md).

## Licence

Les outils de cette organisation sont publiés sous licence MIT, sauf mention
contraire dans leur dépôt. Chaque dépôt porte ses propres tests et sa propre
documentation.
