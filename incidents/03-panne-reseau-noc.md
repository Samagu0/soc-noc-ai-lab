# Incident 03 — Panne réseau : DNS, passerelle, saturation

- Date : 19 décembre 2026
- Type : NOC
- Gravité : moyenne
- Statut : simulé

## Ce qui s'est passé

Lundi 09 h 02, plusieurs employés d'un bureau fictif signalent : « Internet ne marche plus. » Les sites web et l'e-mail web sont inaccessibles, mais les applications locales fonctionnent.

Le diagnostic a séparé deux problèmes simultanés :
- **Cause principale** : le serveur DNS interne (192.168.1.10) ne répond plus aux requêtes externes. Les noms de domaine externes ne se traduisent plus en adresses IP, donc les sites semblent morts.
- **Cause aggravante** : le lien WAN est saturé à 96 % par une sauvegarde cloud lancée à 09 h 00 depuis un poste, ce qui augmente la latence pour tout le monde.

## Preuves dans les logs

```text
09:02  tickets utilisateurs : sites web inaccessibles, e-mail web inaccessible
09:03  ping passerelle 192.168.1.1      : 2 ms, 0 % de perte
09:03  ping 8.8.8.8 (IP publique)       : 18 ms, 0 % de perte
09:04  résolution DNS bureau.local      : OK
09:04  résolution DNS site-externe.com  : timeout après 5 s
09:04  serveur DNS interne 192.168.1.10 : ne répond plus aux requêtes externes
09:05  lien WAN : 96 % d'utilisation, latence en hausse
09:05  plus gros flux : sauvegarde cloud lancée à 09 h 00 depuis un poste
```

Lecture des preuves :
- Passerelle locale saine : 2 ms, 0 % de perte → le réseau local fonctionne.
- Connectivité IP externe saine : ping 8.8.8.8 en 18 ms, 0 % de perte → Internet n'est pas coupé.
- DNS externe en timeout alors que le DNS local répond → panne du service de résolution externe, pas du lien.
- WAN à 96 % → saturation, lenteurs même après réparation du DNS.

## Règle de détection

Procédure de diagnostic NOC en quatre tests, dans l'ordre :
1. Ping passerelle locale → réseau local ?
2. Ping IP publique (8.8.8.8) → connectivité externe ?
3. Résolution DNS d'un nom externe → service DNS ?
4. Utilisation du lien WAN → saturation ?

Alertes à mettre en place : DNS externe sans réponse, utilisation WAN au-delà de 80 % (avertissement) puis 90 % (critique), latence en hausse durable.

## Triage par IA

L'IA a présenté le scénario et posé les questions une par une ; l'analyste a identifié la passerelle saine, la connectivité IP intacte, la panne DNS externe et la saturation WAN, avec les lignes de preuve. Décision finale humaine, comme toujours dans ce lab.

## Réponse et actions

Dans les 10 premières minutes :
- Basculer temporairement sur un DNS secondaire fiable pour rétablir la résolution des noms.
- Mettre en pause ou limiter la sauvegarde cloud qui sature le lien.
- Informer les utilisateurs : cause identifiée, rétablissement en cours, délai estimé.
- Surveiller la résolution DNS et la latence jusqu'au retour à la normale.

## Ce qu'on améliore

- DNS secondaire redondant, avec alerte si le DNS principal ne répond plus.
- Sauvegardes cloud hors heures de pointe, ou QoS avec limite de bande passante pour les flux non critiques.
- Seuils d'alerte WAN à 80 % et 90 % pour une alerte précoce avant saturation.
- Procédure de diagnostic affichée : passerelle → IP publique → DNS → saturation.
- Rapport de clôture NOC systématique : cause principale, cause aggravante, actions correctives et préventives.

## Leçon apprise

« Internet en panne » est un symptôme, pas un diagnostic. Tester par adresse IP puis par nom isole le DNS en quelques secondes. Principe NOC retenu : rétablir d'abord le service essentiel, traiter ensuite la cause aggravante, puis mettre en place les protections pour éviter une récidive.
