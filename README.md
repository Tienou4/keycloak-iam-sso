# SSO Keycloak sur AWS

Un serveur Keycloak 24 que j'ai déployé sur une instance AWS EC2 pour centraliser les comptes, les rôles et les connexions d'une entreprise fictive.
C'est mon projet structurant de 2ᵉ année de prépa intégrée à l'IUC Douala (25 avril – 17 mai 2026).

![Keycloak](https://img.shields.io/badge/Keycloak-24.0-4D4D4D?logo=keycloak) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white) ![ELK](https://img.shields.io/badge/ELK-8.12-005571?logo=elasticsearch)

## Architecture

```
Utilisateur ──> Nginx (HTTPS, Let's Encrypt)
                  ├── Keycloak 24 (realm entreprise-iam) ── PostgreSQL 16
                  ├── n8n        (client OIDC)
                  └── Portainer  (client OIDC)
Journaux Docker ── Filebeat ── Elasticsearch ── Kibana
```

## Le déploiement en images

L'instance EC2 :

![Instance EC2 du projet en cours d'exécution](captures/01-instance-ec2.png)

Le téléchargement des images avec Docker Compose :

![Sortie de docker compose up](captures/02-docker-compose-up.png)

Un utilisateur de test dans le realm `entreprise-iam` :

![Fiche de l'utilisateur bob.it dans Keycloak](captures/04-realm-utilisateur.png)

Les journaux envoyés par Filebeat, vus dans Kibana :

![Nombre de journaux par tranche de 30 minutes](captures/06-kibana-journaux.png)

## Rôles et groupes

| Rôle | Groupe | Accès prévu |
|---|---|---|
| `admin-iam` | GRP-Admins | Toutes les applications et l'administration de Keycloak |
| `responsable-it` | GRP-IT | Gestion des utilisateurs |
| `employe` | GRP-Employes | Accès standard limité |
| `stagiaire` | GRP-Stagiaires | Lecture seule |

Cinq utilisateurs de test sont répartis dans ces groupes.

## Réglages de sécurité

- Code TOTP demandé au compte administrateur de test
- Blocage progressif du compte après 5 échecs, jusqu'à 15 minutes
- Mots de passe de 12 caractères minimum, avec majuscules, chiffres et caractères spéciaux
- Jeton d'accès valable 15 minutes
- HTTPS avec Nginx et des certificats Let's Encrypt
- Pare-feu AWS : SSH, Keycloak, Kibana et Portainer ouverts à mon adresse IP seulement
- Sauvegarde quotidienne de PostgreSQL avec `pg_dump`, gardée 7 jours

## La connexion OpenID Connect

![Diagramme de séquence du flux Authorization Code](captures/07-sequence-oidc.png)

- **Portainer** : je me connectais à l'interface avec un compte Keycloak.
- **n8n** : l'édition Community ne propose pas la connexion SSO dans son interface. J'ai donc fait le test avec `curl`, en présentant à l'API un jeton émis par Keycloak.

## Limites

- Keycloak tournait en mode développement. En production, il faudrait le lancer avec `start` et une configuration TLS complète.
- L'instance n'avait que 1 Go de mémoire : j'ai dû limiter Elasticsearch à 512 Mo.
- Retirer un rôle n'annule pas un jeton déjà émis. Une application qui vérifie le jeton elle-même peut l'accepter jusqu'à son expiration, 15 minutes au plus.

## État du dépôt

L'instance AWS a été résiliée après le projet et je n'ai pas gardé les fichiers de configuration. Ce dépôt présente l'architecture, les réglages et les captures faites en mai 2026.

## Pour aller plus loin

Raccorder un annuaire LDAP ou Active Directory, et passer Keycloak et PostgreSQL en haute disponibilité.

---

[Brayanne Ulrich](https://github.com/Tienou4), élève-ingénieur en cybersécurité à l'INSA Centre Val de Loire (filière STI). Je cherche une alternance de 2 ans dès septembre 2027 : [LinkedIn](https://www.linkedin.com/in/ulrich-tienou).
