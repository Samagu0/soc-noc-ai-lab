# Lab SOC/NOC piloté par IA — départ avec un téléphone

Préparé le 17 décembre 2026 pour Maimouna.
Objectif : apprendre en construisant un lab, puis vendre un service SOC/NOC aux PME.
Contraintes : téléphone seulement pour l'instant, options gratuites d'abord, aucune carte.

## Le principe

Pas de PC ne veut pas dire pas de lab. On sépare trois choses :

1. **Apprendre** depuis le téléphone : réseaux, Linux, logs, incidents.
2. **Pratiquer** dans un lab simulé et hébergé avec Muse : jeux de logs, alertes, règles de détection, tableaux de bord et triage par IA, que tu pilotes depuis cette conversation.
3. **Prouver** avec un portfolio d'incidents documentés, avant de vendre quoi que ce soit.

Quand un PC ou un serveur gratuit sans carte deviendra disponible, on déploiera les vrais outils open source : Wazuh (SIEM), Zabbix ou LibreNMS (supervision réseau), Grafana (tableaux de bord), Suricata (détection réseau), TheHive (gestion d'incidents).

## Phase 0 — Sécuriser et poser les bases (semaine 1)

- Changer le mot de passe X, activer l'authentification à deux facteurs sur X, Gmail et Meta.
- Vocabulaire essentiel : adresse IP, DNS, DHCP, ports, TCP/UDP, HTTP/HTTPS, logs, alerte, incident, faux positif.
- Ressources gratuites depuis le téléphone : Cisco NetAcad, Microsoft Learn, salles gratuites TryHackMe et LetsDefend.
- Premier exercice avec Muse : analyser un journal d'authentification simulé et repérer une attaque par force brute.

**Livrable semaine 1** : comptes sécurisés + premier rapport d'incident simulé, écrit proprement.

## Phase 1 — Lab simulé SOC/NOC (semaines 2 à 4)

Cinq incidents à simuler, détecter, expliquer et documenter :

1. Force brute sur un compte.
2. Phishing et pièce jointe malveillante.
3. Panne réseau : DNS, passerelle, saturation de bande passante.
4. Comportement suspect : connexions inhabituelles, DNS anormal.
5. Site web ou service indisponible, avec alertes de disponibilité.

Pour chaque incident : ce qui s'est passé, les preuves dans les logs, la règle de détection, le triage par IA, la réponse, et ce qu'on améliore. C'est ce portfolio qui prouvera tes compétences, pas un certificat acheté.

L'IA sert à trier et résumer les alertes, proposer une gravité et préparer le rapport. La décision finale reste humaine : la tienne.

## Phase 2 — Vrais outils open source (quand le matériel suit)

- **Wazuh** : collecte de logs, détection, alertes sécurité.
- **Zabbix ou LibreNMS** : supervision réseau et disponibilité (le côté NOC).
- **Grafana** : tableaux de bord lisibles pour un client.
- **Suricata** : détection d'intrusion réseau.
- **TheHive** : suivi des incidents.

Ordre d'installation : un outil à la fois, sur un réseau de test, jamais directement chez un client.

## Phase 3 — Première offre à vendre aux PME

Ne pas vendre « un SOC » abstrait. Vendre des résultats simples, compréhensibles par une PME, un hôtel ou un commerce :

- Audit de sécurité de base : comptes, mots de passe, double authentification, sauvegardes, mises à jour.
- Supervision de disponibilité : site web, connexion, services critiques, alertes en cas de panne.
- Rapport mensuel clair : incidents, risques, actions faites, recommandations.
- Sensibilisation du personnel : phishing et bonnes pratiques.

Règles non négociables : autorisation écrite du client, périmètre précis, aucune intrusion, aucune surveillance de personnes, données clients protégées et jamais partagées.

Le premier client peut être un pilote limité et encadré, pour obtenir un témoignage et des preuves, avant de fixer des prix après avoir parlé à de vrais prospects.

## Et le côté politique ?

Chantier séparé, à définir avec Maimouna : communication, veille, mobilisation, contenus, sécurité numérique des comptes et des échanges. Les compétences SOC/NOC y servent directement : protéger les comptes, repérer la désinformation et les attaques, garder des canaux fiables.

## Prochaine étape immédiate

1. Sécuriser les comptes.
2. Première leçon réseau + premier incident simulé avec Muse.
3. Noter chaque résultat dans le portfolio.
