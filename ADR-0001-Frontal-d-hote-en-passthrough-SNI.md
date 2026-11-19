# Un frontal d'hôte en passthrough SNI, séparé de la plateforme

Quand l'hôte d'une instance sert aussi des services voisins (applications web sans lien avec la plateforme,
sur d'autres domaines), les ports 80/443 appartiennent à un **frontal** propre à l'hôte, avec son propre
repo et son propre cycle de vie. La plateforme ne mutualise pas son Traefik. En mode
`EXPOSITION=frontal`, elle ne publie plus de port web. Le frontal lui passe le trafic 443 tel quel, par
SNI, avec le PROXY protocol v2. La plateforme garde ainsi son `TLS_MODE` et ses certificats : un
déploiement de la plateforme ne coupe plus les voisins, et les routes des voisins ne vivent plus dans la
configuration d'une instance.

## Contexte

Un premier choix ([#243](https://github.com/Maskime/devops-platform/issues/243)) publiait les applications co-localisées par le Traefik de la plateforme, avec des
routes déclarées dans la configuration de l'instance. Ce choix supposait une seule application
(pocket-money). L'arrivée d'un second site, sur un autre domaine (`celine-carle.fr`) et sans aucun lien avec
la plateforme, a fait basculer la décision : la plateforme serait devenue l'infrastructure commune de
l'hôte.

## Options écartées

- **Mutualiser le Traefik de la plateforme** ([#243](https://github.com/Maskime/devops-platform/issues/243)). Chaque déploiement par tag peut couper les voisins.
  Leurs routes et leurs domaines entrent dans l'env de l'instance, dans `check-env` et dans les secrets
  GitHub. Les voisins rejoignent aussi le réseau des consommateurs, qui leur donne accès au proxy de la
  plateforme.
- **Terminer le TLS au frontal.** La plateforme devrait gérer un « TLS terminé en amont » : URLs `https`
  servies en HTTP, chaîne de confiance `X-Forwarded-*`, cookies du SSO, MCP inactif sans TLS. C'est un
  nouveau mode transverse, alors que le passthrough laisse tous les `TLS_MODE` intacts.
- **Caddy, HAProxy ou nginx comme frontal.** Le passthrough SNI demande un build sur mesure (Caddy) ou
  l'ACME devient laborieux (HAProxy, nginx). Traefik v3 fait le passthrough, le routage HTTP et l'ACME
  nativement.

L'évaluation de [#243](https://github.com/Maskime/devops-platform/issues/243) chiffrait une stack séparée à 3 à 4 fois le coût. Elle visait un Traefik séparé qui
*remplaçait* le routage de la plateforme. En passthrough, les dépendances inversées (alias, IP de confiance
de Grafana, sous-réseau de confiance de GitLab) et la bascule des certificats ACME ne se posent pas. Seul
l'ordre de démarrage subsiste : le frontal rejoint un réseau créé par la plateforme.

## Conséquences

- La plateforme crée le réseau `devops-platform_frontal` (sous-réseau et IP du frontal fixés dans l'env).
  Elle n'accepte le PROXY protocol que de cette IP. Une connexion directe sans PROXY protocol est refusée.
- Derrière un frontal, seuls `TLS_MODE=letsencrypt` (avec `ACME_CHALLENGE=tls`) et `custom` sont admis.
  Le port 80, avec la redirection vers HTTPS, est entièrement à la charge du frontal.
- Chaque backend a son propre réseau, partagé avec le frontal seul. Un voisin n'atteint jamais le proxy de
  la plateforme, ni donc son entrypoint `interne`.
- Le frontal découvre les voisins par un fichier de configuration, sans accès à l'API Docker. Il reconnaît
  le trafic de la plateforme par une regexp sur son domaine parent et refuse les SNI inconnus.
- Le runner, les jobs CI et les projets co-localisés joignent toujours la plateforme par ses alias réseau,
  sans passer par le frontal.
