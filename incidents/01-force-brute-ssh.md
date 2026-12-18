# Incident 01 — Force brute SSH simulée

- Date : 18 décembre 2026
- Type : SOC
- Gravité : élevée
- Statut : simulé, serveur fictif `srv-maya23`

## Ce qui s'est passé

Entre 02:11 et 02:19, l'adresse IP `185.220.101.47` a effectué 312 tentatives de connexion SSH échouées sur plusieurs comptes classiques : `admin`, `root`, `ubuntu` et `test`.

Pendant l'attaque, à 02:12, une connexion réussie du compte `maimouna` depuis `41.82.12.9` a été observée. Cette connexion est inhabituelle à cette heure et doit être vérifiée : elle peut être légitime ou indiquer un mot de passe compromis utilisé depuis une autre adresse.

## Preuves dans les logs

```text
Dec 18 02:11:03 srv-maya23 sshd[2411]: Failed password for admin from 185.220.101.47 port 51234 ssh2
Dec 18 02:11:07 srv-maya23 sshd[2412]: Failed password for root from 185.220.101.47 port 51240 ssh2
Dec 18 02:11:11 srv-maya23 sshd[2413]: Failed password for ubuntu from 185.220.101.47 port 51244 ssh2
Dec 18 02:12:41 srv-maya23 sshd[2430]: Accepted password for maimouna from 41.82.12.9 port 49812 ssh2
... (312 échecs similaires entre 02:11 et 02:19, même IP source)
Dec 18 02:19:55 srv-maya23 sshd[2602]: Failed password for test from 185.220.101.47 port 51987 ssh2
```

Aucune ligne `Accepted password` ne vient de l'adresse suspecte : l'attaquant n'est pas entré par cette adresse dans les logs fournis.

## Règle de détection

Alerter si une même adresse IP produit plus de 10 échecs d'authentification SSH en 5 minutes, ou si une connexion réussie survient à une heure inhabituelle pour le compte concerné.

## Triage par IA

- Gravité proposée : élevée
- Confiance : forte pour la force brute, moyenne pour la connexion `maimouna` à vérifier
- Résumé : force brute automatisée sans succès depuis l'IP suspecte, plus une connexion réussie inhabituelle pendant l'attaque

## Réponse et actions

1. Bloquer temporairement les connexions SSH suspectes, notamment l'adresse `185.220.101.47`.
2. Révoquer toutes les sessions actives.
3. Préserver les logs avant toute modification.
4. Vérifier auprès de l'utilisatrice si la connexion de 02:12 était légitime.
5. Forcer le changement du mot de passe concerné et activer l'authentification à deux facteurs ou les clés SSH.
6. Vérifier les comptes, processus et fichiers modifiés pendant la fenêtre d'attaque.

## Ce qu'on améliore

- Installer une protection anti-force-brute, par exemple Fail2ban.
- Désactiver la connexion SSH par mot de passe au profit de clés.
- Interdire la connexion directe du compte `root`.
- Alerter en temps réel sur les échecs répétés et les connexions à heure inhabituelle.

## Leçon apprise

Une connexion réussie n'est pas forcément légitime : l'heure, le contexte et le comportement comptent autant que le mot de passe. On ne conclut pas trop vite, on contient, on préserve les preuves, puis on vérifie.
